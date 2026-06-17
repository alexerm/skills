---
name: tool-schema-design
description: Use when an LLM tool/function call fills parameters the user never asked for (fabricated stars/budget/dates/defaults, empty strings, full ranges), or when designing a tool schema with optional fields. Triggers on "model invents tool parameters", "function call over-fills", "parameter hallucination", "model sets defaults I didn't ask for", "optional vs nullable tool field", "how do I stop the model populating optional params", debugging unwanted tool arguments.
---

# Tool Schema Design — Stopping Parameter Over-Fill

When a model calls a tool and populates optional parameters the user never mentioned (fabricated `minStars`, `maxPrice`, `mealPlan`, `people:2`, empty strings, full ranges, `null`/`0` placeholders), the cause is almost always the **schema shape**, not the prompt — and it is fixable. This skill is the playbook, proven empirically (clean-room isolation on gpt-5.1) and corroborated by OpenAI docs and community reports.

**Announce at start:** "I'm using the tool-schema-design skill to stop the over-fill at the schema layer."

## The one-paragraph version

`.optional()` gives the model only two moves for a field it has no value for: **omit** (which it won't, on a wide schema) or **fabricate** (which it does). It has no first-class way to say "nothing here." Switch fabrication-prone fields to **`.nullable()`** (required, may be null) and the model emits an explicit `null` for "not provided" instead of inventing a value. Then **strip nulls at the tool boundary** so downstream code is unchanged. `null` is deterministically droppable, so this also satisfies "we can't deterministically know intent" — the model declares absence, you honor it.

## What does NOT work (stop trying these)

- **"Only set parameters the user explicitly stated" / "Do not set X unless mentioned."** Ignored. The model fills anyway. Documented behavior ([OpenAI community](https://community.openai.com/t/openai-function-calling-make-up-parameters/271073), [9router#561](https://github.com/decolua/9router/issues/561)).
- **Schema field descriptions** ("set only when the user names it; otherwise omit"). Can make it *worse* (the model invents more specific values).
- **Guard blocks added to a large system prompt**, at the top OR bottom. Position does not rescue it. If the base prompt is large and internally contradictory, adding a counter-instruction just creates a contradiction the model reconciles toward filling.
- **Asking the model "why did you set X?"** It produces a confident, detailed, mostly-**confabulated** answer — it cites prompt rules that do not exist, and even when it cites a real rule, deleting that rule does not change the behavior. Treat self-explanations as narration, never as cause. **Verify every cited trigger against the actual prompt, then test by removing it.**

## The fix (in order of leverage)

1. **`.nullable()` instead of `.optional()`** on every field the model tends to fabricate. The model emits `null` for "not stated," a real value when stated. (OpenAI strict-mode equivalent: mark all fields `required` and type optionals as `["X","null"]`.) Verified: bare request → all filters `null`; rich request → exactly the stated filters set, rest `null`.
2. **Strip nulls at the tool boundary.** One `stripNullish(args)` at the top of `execute`, plus a mapped type `{ [K in keyof Raw]?: NonNullable<Raw[K]> }` so all downstream code keeps the original optional shape — zero ripple.
3. **Minimal schema.** Do not expose fields a given call does not need. The model cannot fabricate a field that is not there. If one tool serves both a broad and a refined call, consider splitting it.
4. **Delete prompt lines that instruct default-filling.** Search the prompt for "use default / fallback values for missing optional parameters" and the like. With `.nullable()` in place to give the model an escape, removing this is what finally clears the last fields.
5. **Deterministic layer for true invariants.** Hard business rules (max occupancy, currency) do not depend on interpretation — clamp them in code at the param boundary, every path, and let the assistant explain any caveat. Do not ask the model to enforce an invariant.

## How to debug it (clean-room isolation)

Do not theorize inside the giant production prompt. Build a throwaway agent:

1. **One tool, ~3-line system prompt, one simple user request.** Inspect the emitted args.
2. **Run a matrix:** fat schema + `.optional()` (reproduce the bug) vs lean schema vs fat schema + `.nullable()`. The contrast isolates schema-vs-prompt in one cheap run.
3. **`.nullable()` is also a diagnostic.** After switching, any field that is *still* non-null is one the prompt is *actively* pushing. That shrinks "search the whole prompt" to "find the source of these 2 fields."
4. **Verify both directions:** a no-filter request must come back all-null; a rich request must set exactly the stated filters. A fix that suppresses legitimate filters is not a fix.

## Why (the principles underneath)

- **Tool design is prompt engineering.** The schema (field presence, `optional` vs `nullable`, descriptions) is a stronger optimization surface than prose around it.
- **The over-specification paradox.** Past a threshold, more instruction degrades behavior. A wide optional schema + "use defaults" instruction + "don't fabricate" guard is three contradictory pressures; the model resolves toward filling.
- **Structured-output reliability hierarchy.** API-level / constrained / nullable enforcement > "schema-in-prompt + instructions" (rated merely *acceptable*) > nothing.
- **Verify, don't trust narration.** The same discipline that catches a buggy theory catches a model's confabulated self-report: identify the claimed cause, remove it, re-measure.

## Checklist

- [ ] Reproduced the over-fill in a clean room (one tool, minimal prompt)?
- [ ] Switched fabrication-prone fields to `.nullable()` (or strict + `["X","null"]`)?
- [ ] Stripped nulls at the boundary; downstream shape unchanged?
- [ ] Removed any "use default/fallback values for missing params" prompt text?
- [ ] Verified both a bare request (all null) and a rich request (stated filters set)?
- [ ] Put genuine invariants (occupancy caps, etc.) in deterministic code, not the prompt?

## Sources

- [OpenAI Function Calling — strict mode + nullable optionals](https://platform.openai.com/docs/guides/function-calling)
- [Community: function calling makes up parameters](https://community.openai.com/t/openai-function-calling-make-up-parameters/271073)
- [9router#561 — gpt-5.x eagerly auto-fills optional tool params](https://github.com/decolua/9router/issues/561)
- [vercel/ai#11869 — Responses API fills optional params with empty strings when strict omitted](https://github.com/vercel/ai/issues/11869)
