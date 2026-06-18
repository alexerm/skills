---
name: llm-structured-output-python
description: Use when writing Python code that needs typed or validated data out of an LLM — extraction, classification, parsing free text into objects, JSON schema responses, function/tool arguments, or deciding between response_format and tool calling. Covers pydantic models, instructor, pydantic-ai, and native OpenAI/Anthropic structured outputs.
---

# LLM Structured Output (Python)

Get typed, validated data out of an LLM with pydantic instead of parsing free text. Every major provider now constrains decoding to a JSON schema natively — never regex or `json.loads()` raw model output.

## Tool use vs structured output — pick by what you want back

| You want… | Use | Why |
|-----------|-----|-----|
| **Typed data as the final answer** (extract, classify, parse) | **Structured output** — OpenAI `response_format`, Anthropic `output_config.format` / `messages.parse()` | The whole response *is* your schema. |
| **The model to call a function with validated args** (may also reply in prose or call other tools) | **Strict tool use** (`strict: true`) | You're validating *arguments to an action*, not the reply shape. |
| **Both** — real tool calls *and* a typed final answer | Combine them | e.g. an agent that searches, then returns structured results. |

Rule of thumb: **extraction → structured output. Actions → tools.** Don't reach for tool-calling just to get JSON back — native structured output is cleaner.

## Which library

```
Single provider, simple schema   → native SDK, no library
Provider-agnostic / want retries → instructor    ← best default for "extract typed data"
Building an agent (tools + loop)  → pydantic-ai
```

`instructor` is the sweet spot for most extraction: one wrapper over 15+ providers, and it **retries with the pydantic `ValidationError` fed back to the model** — blind retries rarely fix the same mistake.

## Canonical example (instructor — the default)

```python
import instructor
from pydantic import BaseModel, Field
from typing import Literal

class SupportTicket(BaseModel):
    summary: str = Field(description="One-line summary of the issue")
    priority: Literal["low", "medium", "high"]      # constrained, not a free string
    needs_human: bool

# Provider-agnostic: swap the string, nothing else changes
client = instructor.from_provider("anthropic/claude-opus-4-8")

ticket = client.create(
    response_model=SupportTicket,
    max_retries=3,        # re-asks with the ValidationError as feedback
    messages=[{"role": "user", "content": raw_email}],
)
# ticket is a validated SupportTicket instance — typed, no parsing
```

Native equivalents when you're locked to one provider:

```python
# OpenAI
resp = client.responses.parse(model="gpt-5.5", input=[...], text_format=SupportTicket)
ticket = resp.output_parsed

# Anthropic — note: prefill is gone on Claude 4.6+; refusals are HTTP 200
resp = client.messages.parse(model="claude-opus-4-8", max_tokens=1024,
                             messages=[...], output_format=SupportTicket)
if resp.stop_reason == "refusal":
    raise ValueError("refused")
ticket = resp.parsed_output
```

## Pydantic patterns that move reliability most

- **Describe every field** with `Field(description=...)` — the description is part of the prompt the model sees. Highest-leverage lever.
- **Constrain choices** with `Literal[...]` / `Enum`, never free strings.
- **Keep schemas small and flat.** Recovery rates drop past ~15 fields; smaller models silently drop nested optional fields under token pressure.
- **Cross-field rules** go in `@model_validator(mode="after")` — raising `ValidationError` triggers instructor's retry-with-feedback.
- **`Optional` ≠ "may be absent."** Under strict mode it's a nullable *required* field — design for `None`, not missing keys.
- **Separate the prompt from the schema** — instructions live in the system prompt; structure lives in the pydantic model. Don't encode field structure in prose.

## Reliability checklist

- [ ] **Retries feed the validation error back** to the model (instructor `max_retries`, pydantic-ai `ModelRetry`) — not blind retries.
- [ ] **Handle refusals** as a first-class branch (OpenAI `message.refusal`; Anthropic `stop_reason == "refusal"`, returns 200, still billed).
- [ ] **Handle truncation** (`finish_reason`/`stop_reason == "max_tokens"`) — truncated JSON is unrecoverable; raise or retry with higher `max_tokens` / a smaller schema.
- [ ] **Set explicit timeouts** and a sane `max_tokens` budget.
- [ ] **Prompt-cache** the static system prompt / large schema where supported (provider-native — pass cache directives through instructor to the underlying SDK).
- [ ] **Keep extraction calls pure** — same (prompt, input) → same result; retries side-effect-free.

**With instructor specifically:** `client.create()` returns only the pydantic instance, hiding the raw response — so to honor the refusal/truncation items, reach for the raw completion:

```python
from instructor.core.exceptions import IncompleteOutputException, InstructorRetryException

try:
    ticket, completion = client.create_with_completion(   # (model, raw response)
        response_model=SupportTicket, max_retries=3,
        messages=[{"role": "user", "content": raw_email}],
    )
    # refusal lives on the raw completion, not the pydantic model:
    if getattr(completion, "stop_reason", None) == "refusal":
        raise ValueError("refused")
except IncompleteOutputException as e:   # truncation (max_tokens) → unrecoverable JSON
    raise ValueError(f"truncated: {e.last_completion.usage}")
except InstructorRetryException:         # all retries exhausted on validation
    raise
```

## Anti-patterns

- **Parsing free text with regex / `json.loads()` on raw output** — use native structured output or instructor.
- **Giant flat schemas** (30+ fields) — accuracy collapses; split into focused extractions.
- **Deep nesting / recursion when flat works** — smaller models drop nested optionals.
- **Business logic in the prompt** — keep validation/branching in `model_validator`/code, not prose the model may ignore.
- **Trusting `finish_reason == "stop"` as "correct"** — it means valid *schema*, not *semantically correct*. Validate.
- **Hardcoding one provider everywhere** — pin the abstraction at one boundary (`instructor.from_provider`, or a thin wrapper returning a pydantic instance).
- **Relying on Anthropic prefill for JSON** — removed on Claude 4.6+ (400s). Use `output_config.format` / `messages.parse`.
