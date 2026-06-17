---
name: prompt-engineering
description: Use when writing, reviewing, or improving LLM prompts for production use — especially when consistency, structured output, or reliability matters. Triggers on "write a prompt", "improve this prompt", "make output more consistent", "prompt review", "prompt audit", "why is my prompt inconsistent", prompt debugging, model migration, or any task requiring structured LLM output.
---

# Prompt Engineering — Research-Backed Patterns

Techniques for consistent, reliable LLM outputs — each citing its source and quantitative evidence.

## The Paradigm Shift: Context Engineering (2026)

Prompt engineering is now a subset of **context engineering** — curating the optimal set of tokens across the entire context window: system prompts, tool results, retrieved documents, conversation history, and agent memory. Optimizing what goes INTO the context (retrieval, tool design, memory management) matters as much as how you phrase instructions.

**Core principles** (Anthropic):
- "Find the smallest set of high-signal tokens that maximize the desired outcome"
- **Context rot**: accuracy degrades as tokens increase (n-squared attention scaling). More context ≠ better results
- **Just-in-time retrieval**: maintain lightweight identifiers, load data dynamically via tools — don't pre-load everything
- **Tool design is prompt engineering**: tool descriptions, parameter names, and return formats are optimization surfaces. Make tools self-contained, avoid functional overlap, return token-efficient information
- **Compaction over truncation**: when approaching limits, summarize preserving key decisions rather than cutting. Both Anthropic and OpenAI now offer native compaction APIs. Trigger proactively at ~70% utilization
- **Sub-agent architecture**: specialized agents handle focused tasks with clean context, return condensed summaries (1-2k tokens) to a coordinator

**The over-specification paradox** (UCL, arXiv:2601.00880): Beyond a threshold of S* ≈ 0.509, additional specification **degrades performance quadratically**. Achieved 29.8% token reduction across 11 models. More detail is not always better — there is a measurable sweet spot.

## Prompt Structure

### Section ordering (converging evidence from Anthropic + OpenAI)

```
System / developer message (cached, shared across requests):
  1. Role (brief, task-focused — NOT "expert" claims)
  2. Output schema / format specification
  3. Instructions / constraints
  4. Examples (3-5 diverse; <example> tags for Claude, ### headers for GPT)
  5. Critical constraints REPEATED (recency bracket)

User message (variable, per-request):
  6. Long documents / context
  7. The actual query (at the END)
```

**Why this split:** Static content in system/developer messages gets cached (Anthropic: up to 90% cost savings; OpenAI: 50% cost, 80% latency reduction). Variable content goes last so the prefix stays identical across requests.

**Why queries at end:** Anthropic tested queries-at-end vs queries-at-top — **+30% quality improvement**. The "Lost in the Middle" problem (Liu et al., TACL 2024) shows a U-shaped attention curve with **30%+ accuracy drop** for information in the middle of long contexts.

**Bracket critical instructions:** State them at the beginning (primacy) AND near the end (recency). This only matters for long prompts (1k+ tokens) — for short prompts (<500 tokens) the effect is negligible.

### Format choice is model-specific

| Model family | Best format | Notes |
|---|---|---|
| Claude | XML tags | `<instructions>`, `<context>`, `<example>` |
| GPT-4.1 / GPT-5 | Markdown headers | H1-H4 ranked best by OpenAI |
| Gemini | XML or Markdown | Both work; use `<context>`, `<task>` tags |
| Llama / Mistral / Qwen | Test per model | No universal best; start with Markdown |

**Frontier models (Opus 4.6, GPT-5.4, Gemini 3 Pro):** Format deltas under 0.3% — content matters more than format. For smaller/cheaper models (GPT-5.4-nano, Flash-Lite, Llama 8B), format can cause 10-40% variance.

Source: arXiv:2411.10541 (statistically significant, p < 0.05)

### Positive framing (Anthropic research, broadly applicable)

Tell the model what TO DO, not what NOT to do:
- "Do not use markdown" → "Write in flowing prose paragraphs"
- "Never include file extensions" → "Omit file extensions"
- "Don't hallucinate" → "Ground every claim in a direct quote from the provided text"

## Techniques That Move Numbers

### Few-shot examples (#1 reliability mechanism)

3-5 diverse examples is the single most reliable way to steer output format and quality. Even 1 example dramatically improves format consistency.

- Wrap in `<example>` tags (Claude) or `### Example N` headers (GPT) to separate from instructions
- Cover edge cases, not just happy paths — include at least one tricky/ambiguous input
- Ensure consistent format across all examples — one inconsistent example degrades output
- **Order matters**: models show recency bias toward the last examples. Put your most representative example last
- **Diversity means**: different input types, different edge cases, different output lengths — not just different content
- **Contrastive examples** (showing correct AND incorrect output) improve quality. CD-CoT showed **+17.8%** by contrasting noisy vs clean rationales

**When to use zero-shot instead:** o-series reasoning models and GPT-5 with `reasoning_effort > none` perform WORSE with few-shot examples on reasoning tasks — examples constrain the model's internal reasoning. Use zero-shot with a clear problem statement + constraints + output format.

**Evidence:** "Choice of prompt format, training examples, and order can lead to performance from near random to near SoTA" (Brown et al.)

### Chain-of-Thought (Wei et al., 2022 — 27k+ citations)

PaLM 540B on GSM8K: **18% to 57%** (+39pp). Zero-shot variant ("Let's think step by step"): 13% to 41%.

**When to use:** Complex multi-step reasoning with non-reasoning models (GPT-4.1, Claude without thinking).

**When NOT to use:** Models with built-in reasoning (o-series, GPT-5 with `reasoning_effort > none`, Claude with adaptive thinking, Gemini with thinking enabled). Adding "think step by step" wastes tokens and can degrade performance by creating redundant reasoning loops.

**Variants:**
- **Chain of Draft** (Xu et al., 2025): Matches CoT accuracy at **7.6% of the tokens** — limit each step to ~5 words. Use when cost/latency constrained.
- **Least-to-Most** (Zhou et al., 2022): Decompose into subproblems, solve easiest first. **99.7% on SCAN** with just 14 examples. Best for compositional/generalization tasks.
- **Tree of Thoughts** (Yao et al., 2023): Explore multiple reasoning branches with backtracking. Game of 24: **4% → 74%**. Best for discrete solution spaces (puzzles, planning). Overkill for straightforward tasks.

### Self-Consistency (Wang et al., 2022)

Sample multiple reasoning paths at temperature > 0, take majority vote:
- GSM8K: **+17.9%**, AQuA: **+12.2%**
- 3-5 samples at temp 0.5-0.7 is the practical sweet spot
- Simple majority voting works as well as weighted aggregation
- **Cost: 3-5x API cost** — only worthwhile for high-value decisions

**When to use:** High-stakes decisions where accuracy > latency/cost. Classification, extraction, and reasoning with verifiable answers.

### Self-Refine (Madaan et al., 2023)

**~20% absolute improvement** across 7 tasks. Structure as **separate API calls**, not a single prompt:

1. **Generate**: Produce initial output
2. **Critique**: Separate call with explicit evaluation criteria (not "is this good?" but "does it meet X, Y, Z?")
3. **Refine**: Pass original + critique, request improvement

Single-prompt self-check ("verify your answer before responding") is weaker but still helps — a model rubber-stamps its own output less when given specific criteria to check against.

### The "Think" tool (universal pattern)

A lightweight tool with a `thought` string input that does nothing server-side — gives the model a scratchpad during multi-step tool-use workflows. **54% relative improvement** on tau-bench (Anthropic). Works with any model that supports tool use — not Claude-specific. OpenAI's equivalent: use `reasoning_effort` parameter or define a similar dummy tool.

## Structured Output

### Reliability hierarchy (from SchemaBench research)

1. **Best:** API-level structured outputs (OpenAI `json_schema`, Anthropic `output_config.format` or `strict: true` on tools, Gemini `response_schema`)
2. **Good:** Constrained decoding libraries (Guidance: 87-100% compliance, also 50% faster)
3. **Acceptable:** Schema-in-prompt + examples + validation/retry loop
4. **Avoid:** No schema enforcement at all

**Cross-provider gotcha:** Both OpenAI and Gemini require **all fields to be `required`** in strict mode. Use `anyOf: [{type: "string"}, {type: "null"}]` for optional fields.

**When to avoid structured output:** JSON-mode shows **10-15% performance degradation** on reasoning tasks. Use structured output for extraction/classification; use free-form output for reasoning, creative writing, and long-form generation.

**Draft-Conditioned Constrained Decoding (DCCD)** (March 2026, arXiv:2603.03305): Generate an unconstrained draft first (semantic planning), then apply constrained decoding conditioned on the draft (structural validation). Up to **+24pp accuracy** over standard constrained decoding. GSM8K with 1B model: 15.2% → 39.0%. Separates "what to say" from "how to format it" — solves the quality degradation problem of standard constrained decoding.

**Validation + retry (for open-source models or prompt-only scenarios):**
1. Include exact JSON schema with field names, types, and descriptions in prompt
2. Provide 1-2 complete output examples
3. End with: "Respond ONLY with valid JSON matching this schema"
4. Set temperature 0-0.1
5. Parse response; on failure, retry with error message appended

## Consistency & Reliability

### Temperature settings

| Task type | Temp | Exceptions |
|---|---|---|
| Classification / extraction | 0 | **Gemini 3: keep at 1.0** (lower causes loops) |
| Reasoning + self-consistency | 0.5-0.7 | o-series: fixed at 1 (o1) or prefer 1 (o3/o4-mini) |
| Code generation | 0-0.2 | — |
| Creative | 0.8-1.0 | — |

**Reproducibility:** Use `seed` parameter (OpenAI) or pin model snapshots (e.g., `gpt-4.1-2025-04-14` not `gpt-4.1`) to prevent drift across model updates.

**Min-P sampling** (ICLR 2025): Values 0.05-0.1 outperform Top-P at higher temperatures. Now default in llama.cpp, vLLM, HuggingFace. Relevant for open-source model deployments.

### Prompt sensitivity is real

Up to **76 accuracy points** difference from semantically irrelevant changes (Sclar et al., 2023) — adding a newline, changing bullet style, reordering synonymous sentences. Scaling model size does NOT reduce sensitivity.

**Mitigations:**
1. **Reduce underspecification** — much "sensitivity" is actually ambiguity. More precise prompts = less variance
2. **Eval-driven development** — treat prompts as code with regression tests
3. **Prompt ensembling** — run paraphrased variants, aggregate (for high-stakes)
4. **Mixture of Formats (MOF)** — diversify formatting in few-shot examples to make the model robust to format variations at inference
5. **Pin model snapshots** — use dated model IDs, not aliases

### Role/persona prompting: evidence is NEGATIVE for accuracy

USC study: expert personas **hurt** accuracy — **68.0% vs 71.6% base** on MMLU. Telling a model it's an "expert" shifts output toward persona-consistent style at the cost of precision.

- **Don't:** "You are an expert senior staff engineer specializing in distributed systems"
- **Do:** "You are a code review assistant" (what it does, not claimed expertise)
- **Do:** "You are a document naming engine" (task-focused, no expertise claim)
- **Do use** personas for writing style/tone/perspective tasks — that's where they help

## Model-Specific Patterns

### Claude

- **XML tags** are the recommended structural mechanism
- **Adaptive thinking** (`effort: low/medium/high/max`) outperforms manual `budget_tokens`
- **"Think thoroughly" beats prescriptive step-by-step plans** — Claude's reasoning frequently exceeds hand-written plans
- **Reduce aggressive language** for Claude 4.6 — "Use this tool when..." not "CRITICAL: You MUST..." (older models needed emphasis; 4.6 overtriggers on it)
- **Prefill deprecated in Claude 4.6** — use Structured Outputs (`output_config.format`), tool use with `strict: true`, or direct instructions instead of prefilling assistant turns
- **Prompt caching**: static content first (cache breakpoint), then growing content, then current query (never cached). Min cacheable: 2,048 tokens (Sonnet), 4,096 (Opus/Haiku). Saves up to 90% cost

### OpenAI

**GPT-4.1 family:**
- Follows instructions **more literally** than GPT-4o — spell out edge cases and fallbacks explicitly. 88.3% instruction-following vs GPT-4o's 84.3%
- **Markdown headers** (H1-H4) are the recommended format
- Use `developer` role instead of `system` — higher privilege, instruction priority: `developer` > `user`
- **Agentic prompts need 3 explicit reminders**: persistence ("keep going until done"), tool-calling guidance, planning instructions (+4% SWE-bench from planning alone, ~20% total)
- **Structured Outputs** (`json_schema` mode) guarantees 100% schema conformance. All fields `required`; `anyOf` with `null` for optional. Max 5 nesting levels, 100 properties
- Prompt caching is automatic — 50% cost, 80% latency reduction for 10k+ token prompts. Min prefix: 1,024 tokens

**GPT-5 family (5, 5.2, 5.3-codex, 5.4, 5.4-nano):**
- **Built-in reasoning** with tunable `reasoning_effort: none|low|medium|high|xhigh`. Migration from GPT-4.1: start with `none` (preserves latency), run evals, increase only if quality regresses. Prompt structure changes are minimal — but clean up contradictions/ambiguity first
- **Poorly-constructed prompts hurt GPT-5 MORE** than GPT-4.1 — contradictions trigger expensive reconciliation rather than graceful degradation
- **`temperature`, `top_p`, `logprobs` only work with `reasoning_effort: none`** — other levels will error
- **`verbosity` parameter** (new): `low|medium|high` — controls output length independently from reasoning depth
- **Treat reasoning effort as a last-mile knob**, not the primary quality lever. Before increasing effort, add: completeness contracts ("treat task as incomplete until all items covered"), verification loops, tool persistence rules
- **GPT-5.4-mini/nano**: more literal, makes fewer assumptions. Put critical rules FIRST, specify full execution order with numbered steps, define ambiguity behavior ("if X is unclear, do Y")
- **GPT-5.4-nano** ($0.20/1M input, 400K context): natural replacement for GPT-4.1-mini for classification/extraction. At `reasoning_effort: none` behaves most like GPT-4.1
- **Metaprompting**: ask GPT-5: "What specific phrases could be added to or deleted from this prompt to more consistently elicit desired behavior?" — more effective than with GPT-4.1
- **Markdown formatting degrades** over long conversations — re-inject formatting instructions every 3-5 messages
- **Responses API**: passing `previous_response_id` lets the model reference prior reasoning traces. Tau-Bench: 73.9% → 78.2%

**GPT-5.3-Codex (agentic coding):**
- **`phase` parameter is REQUIRED** on assistant items: `"commentary"` (progress) or `"final_answer"` (closing). Dropping it causes significant degradation
- Default `reasoning_effort: medium`. Use `high`/`xhigh` only for complex long-running tasks
- Maximize tool call parallelism. Truncate tool responses at 10K tokens (50% beginning, 50% end)

**o-series reasoning models (o1, o3, o4-mini):**
- Do **NOT** say "think step by step" — internal CoT makes this redundant and counterproductive
- Do **NOT** use few-shot examples for reasoning — use zero-shot with clear problem statement + constraints + output format
- Use `reasoning_effort: low|medium|high` to control quality/cost
- Use `max_completion_tokens` (not `max_tokens`) — includes reasoning tokens. Too low = truncated reasoning = garbage
- o1: temperature fixed at 1, no system messages (use `developer`). o3/o4-mini: temperature adjustable, prefer 1

### Gemini

- **Keep temperature at 1.0 for Gemini 3** — lowering causes "looping or degraded performance" (opposite of conventional wisdom). Gemini 2.5 doesn't have this restriction
- **Context-first, question-last** — same principle as Anthropic's +30% finding. Use XML-style delimiters or Markdown headers
- **Thinking budget** is a continuous dial: `thinkingBudget` (token count, 2.5 models) or `thinkingLevel` (`minimal`/`low`/`medium`/`high`, 3.x models). Flash can set to 0 to disable thinking entirely
- **Thought signatures**: multi-turn flows must pass back encrypted reasoning blobs unchanged. SDKs handle this; raw API must preserve them
- **Structured output**: `response_mime_type: "application/json"` + `response_schema`. Schema `description` fields directly guide the model — use them as inline instructions
- **Context caching is explicit** (you create/manage caches via API). Min tokens: 1,024 (Flash), 4,096 (Pro). Default TTL: 1 hour
- **Grounding with Google Search**: pass `tools=[google_search]` — model decides when to search. Returns `groundingMetadata` with source URIs and inline citation mappings
- **URL Context tool**: pass URLs directly — model fetches and analyzes. Max 20 URLs, 34MB each
- **Gemini 3 is less verbose by default** — explicitly request detail if you want it
- **Multimodal prompting**: native image/video/audio support. Place text prompts AFTER image parts. Use `media_resolution` to control quality vs token cost (images: 258 tokens at ≤384px, tiled at 768x768 for larger; audio: 32 tokens/sec)
- **Flash system instructions should include**: current date, knowledge cutoff date, explicit grounding constraints ("rely only on facts directly mentioned in context")

## Eval-Driven Prompt Development

Treat prompts as code:

1. **Define ground truth cases** — cover core use cases, edge cases, and known failure modes. Include inputs that previously produced bad output
2. **Choose evaluation method:**
   - Exact/fuzzy match for deterministic outputs (classification, extraction)
   - **LLM-as-judge** for subjective quality (writing, naming) — use a stronger model to evaluate a weaker model's output against a rubric
   - Custom scorers for domain-specific metrics
3. **Establish baseline** — run current prompt, record metrics
4. **Iterate** — change one thing at a time, re-evaluate
5. **Regression test** before deploying any prompt change
6. **A/B test in production** with traffic splitting for high-stakes changes
7. **Pin model snapshots** — use dated model IDs for reproducibility

**Tools:** Promptfoo (open-source CLI, CI/CD), Braintrust (traces-to-evals), Langfuse (A/B testing with prompt versioning).

### Automatic prompt optimization (2026)

When manual iteration plateaus, use automated approaches:
- **Modular Prompt Optimization (MPO)** (arXiv:2601.04055): Treats prompts as structured objects, applies section-local textual gradients from a critic LLM to refine each section independently. Outperforms TextGrad on ARC-Challenge and MMLU
- **DSPy 3.0**: Declarative signatures instead of prompt strings — compiler automatically bootstraps demonstrations and optimizes instructions. Improved GPT-3.5 from 33% to 82% on GSM8K
- **GPT-5 metaprompting**: Ask the model itself "What phrases could be added/removed from this prompt to more consistently elicit desired behavior?"
- Use MPO/DSPy for systematic optimization; use metaprompting for quick iteration

### Prompt caching (first-class engineering concern)

A Jan 2026 study (arXiv:2601.06007) found caching reduces API costs **41-80%** and TTFT **13-31%** in agentic workflows. But indiscriminate full-context caching can **worsen** latency.

| Provider | Mechanism | Min tokens | Cost savings |
|---|---|---|---|
| Anthropic | Explicit breakpoints (up to 4) | 2,048-4,096 | Up to 90% |
| OpenAI | Automatic prefix caching | 1,024 | 50% cost, 80% latency |
| Gemini | Explicit cache API (create/manage) | 1,024-4,096 | Variable + storage charge |

**Rules:** Static content first → variable content last. Don't cache tool results or dynamic data. Don't rearrange few-shot examples between requests. Batch similar requests within the cache TTL window.

## Quick Decision Reference

| Situation | Technique | Evidence |
|---|---|---|
| Need consistent format | 3-5 few-shot examples | Universal |
| Need reliable JSON | API structured outputs | Strong |
| Complex reasoning (non-reasoning model) | CoT + Self-Consistency | Very strong |
| Complex reasoning (reasoning model) | Increase `reasoning_effort`, zero-shot | Model-specific |
| High-stakes decisions | Self-consistency (3-5 samples, 3-5x cost) | +6-18% |
| Iterative quality | Self-Refine (3 separate API calls) | +20% avg |
| Sequential multi-step with tools | "Think" tool scratchpad | +54% |
| Cost-constrained reasoning | Chain of Draft | 7.6% tokens |
| Multi-document analysis | XML context + quote grounding | +30% |
| Reducing hallucination | Quote-then-answer, RAG | Strong |
| Migrating between models | Start with `reasoning_effort: none`, run evals, adjust | — |
| Agentic tool-use workflows | Persistence + planning + tool-calling reminders | +20% SWE-bench |
| Multimodal inputs | Images before text (Gemini), `media_resolution` control | Gemini-specific |
| Prompt too long / context limits | Compaction, sub-agent architecture, just-in-time loading | Anthropic context eng. |

## Common Mistakes

| Mistake | Fix |
|---|---|
| "You are an expert X" for extraction | Brief task description — personas hurt accuracy |
| Critical instructions only in middle | Bracket: beginning AND end |
| No examples, just rules | Add 3-5 diverse examples with edge cases |
| "Think step by step" on o-series/GPT-5 | Remove — built-in reasoning makes it counterproductive |
| Same prompt across models without testing | Test per model — format, temperature, and behavior vary significantly |
| Negative framing ("don't do X") | Positive framing ("do Y instead") |
| temperature: 0 always | 0 for extraction (except Gemini 3: keep 1.0), 0.5-0.7 for self-consistency |
| Variable content before static in prompt | Static first (cached), variable last — saves 50-90% cost |
| Over-prompting Claude 4.6 with aggressive language | Dial back "CRITICAL/MUST" — 4.6 overtriggers on emphasis |
| Testing prompts manually | Build eval suite with ground truth cases |
| Over-specifying prompts (walls of rules) | Keep below the S* ≈ 0.509 threshold — excessive detail degrades performance |
| Pre-loading all context upfront | Use just-in-time retrieval via tools — context rot degrades accuracy with token count |

## Key Sources

- [The Prompt Report — 58 techniques (arXiv:2406.06608)](https://arxiv.org/abs/2406.06608)
- [Systematic Survey of PE in LLMs (arXiv:2402.07927)](https://arxiv.org/abs/2402.07927)
- [Self-Consistency (arXiv:2203.11171)](https://arxiv.org/abs/2203.11171)
- [Anthropic Prompting Best Practices](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering)
- [Anthropic Context Engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [Anthropic "Think" Tool](https://www.anthropic.com/engineering/claude-think-tool)
- [OpenAI GPT-4.1 Prompting Guide](https://developers.openai.com/cookbook/examples/gpt4-1_prompting_guide)
- [GPT-5 Prompting Guide](https://developers.openai.com/cookbook/examples/gpt-5/gpt-5_prompting_guide)
- [GPT-5.4 Prompt Guidance](https://developers.openai.com/api/docs/guides/prompt-guidance)
- [DAIR.AI Prompt Engineering Guide](https://www.promptingguide.ai/)
- [Google Gemini Prompt Strategies](https://ai.google.dev/gemini-api/docs/prompting-strategies)
- [Gemini Thinking](https://ai.google.dev/gemini-api/docs/thinking)
- [Anthropic "Think" Tool](https://www.anthropic.com/engineering/claude-think-tool)
- [Over-specification paradox (arXiv:2601.00880)](https://arxiv.org/abs/2601.00880)
- [Modular Prompt Optimization (arXiv:2601.04055)](https://arxiv.org/abs/2601.04055)
- [DCCD — structured output (arXiv:2603.03305)](https://arxiv.org/abs/2603.03305)
- [Prompt Caching for Agents (arXiv:2601.06007)](https://arxiv.org/abs/2601.06007)
