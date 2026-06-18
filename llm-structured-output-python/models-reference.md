# LLM Model Reference — capabilities & pricing

> ⚠️ **This data goes stale fast.** Prices and model lineups change monthly. Verified **June 2026** against each provider's official pricing page (linked per section). **Always confirm against the live source before quoting a price or picking a model in production** — most providers expose a Models API for live capability/pricing lookup. Treat anything here older than a few weeks as a starting point, not truth.

All prices are USD **per 1M tokens**, standard paid tier, unless noted. "Cached in" = discounted input price for prompt-cache reads.

---

## Anthropic (Claude)

**Verified:** 2026-06-04 · **Live:** Models API (`client.models.retrieve(id)` / `.list()`) · pricing at https://platform.claude.com/docs/en/pricing

| Model | Model ID | Context (in) | Max out | Input | Output | Notes |
|-------|----------|-------------|---------|-------|--------|-------|
| Claude Fable 5 | `claude-fable-5` | 1M | 128K | $10.00 | $50.00 | Most capable; thinking always on; no prefill; requires 30-day retention |
| Claude Mythos 5 | `claude-mythos-5` | 1M | 128K | $10.00 | $50.00 | Same as Fable 5; **Project Glasswing only** |
| Claude Opus 4.8 | `claude-opus-4-8` | 1M | 128K | $5.00 | $25.00 | Top Opus tier; adaptive thinking; no sampling params |
| Claude Opus 4.7 | `claude-opus-4-7` | 1M | 128K | $5.00 | $25.00 | Previous-gen Opus |
| Claude Opus 4.6 | `claude-opus-4-6` | 1M | 128K | $5.00 | $25.00 | Older Opus |
| Claude Sonnet 4.6 | `claude-sonnet-4-6` | 1M | 64K | $3.00 | $15.00 | Best speed/intelligence balance |
| Claude Haiku 4.5 | `claude-haiku-4-5` | 200K | 64K | $1.00 | $5.00 | Fastest / cheapest |

Caching: writes 1.25× (5-min TTL) / 2× (1-hr TTL), reads ~0.1×. Batches API = 50% off. All current models support vision, tool use, and structured outputs (`output_config.format`). **Prefill is removed on 4.6+** — use structured outputs instead.

---

## OpenAI

**Verified:** 2026-06-18 · **Live:** https://developers.openai.com/api/docs/pricing

| Model ID | Context (in) | Max out | Input | Cached in | Output | Notes |
|----------|-------------|---------|-------|-----------|--------|-------|
| `gpt-5.5` | 1.05M | 128K | $5.00 | $0.50 | $30.00 | Flagship; reasoning + vision + tools + structured |
| `gpt-5.5-pro` | 1.05M | 128K | $30.00 | — | $180.00 | Highest quality; no streaming |
| `gpt-5.4` | 1M | 128K | $2.50 | $0.25 | $15.00 | Cost/quality sweet spot |
| `gpt-5.4-mini` | 400K | 128K | $0.75 | $0.075 | $4.50 | Mini tier |
| `gpt-5.4-nano` | 400K | 128K | $0.20 | $0.02 | $1.25 | Cheapest 5.x |
| `gpt-5` | 400K | 128K | $1.25 | $0.125 | $10.00 | Prior-gen flagship, still GA |
| `o3` | 200K | 100K | $2.00 | $0.50 | $8.00 | o-series reasoning |
| `o4-mini` | 200K | 100K | $1.10 | $0.275 | $4.40 | Small reasoning; fine-tunable |

Long-context surcharge tiers apply above a threshold (e.g. `gpt-5.5` → $10/$1/$45). Batch/Flex ≈ 0.5×, Priority ≈ 2.5×. Structured output via `response_format`.

---

## Google (Gemini)

**Verified:** 2026-06-15 · **Live:** https://ai.google.dev/gemini-api/docs/pricing

Pro tiers price by prompt size (`≤200k / >200k`).

| Model ID | Context (in) | Max out | Input | Output | Cached in | Notes |
|----------|-------------|---------|-------|--------|-----------|-------|
| `gemini-3.5-flash` | 1.05M | 65K | $1.50 | $9.00 | $0.15 | Frontier Flash (thinking); multimodal |
| `gemini-3.1-flash-lite` | 1.05M | 65K | $0.25 | $1.50 | $0.025 | Thinking; audio-in $0.50 |
| `gemini-2.5-pro` | 1.05M | 65K | $1.25 / $2.50 | $10.00 / $15.00 | $0.125 / $0.25 | Most reliable deep-reasoning tier |
| `gemini-2.5-flash` | 1.05M | 65K | $0.30 | $2.50 | $0.03 | Hybrid thinking; audio-in $1.00 |
| `gemini-2.5-flash-lite` | 1.05M | 65K | $0.10 | $0.40 | $0.01 | Cheapest 2.5 |

Batch = 50% off; cache storage billed hourly. ⚠️ **No GA Gemini 3.x Pro yet** (3.1-pro / 3.5-pro are preview/unreleased) — production deep reasoning is still `gemini-2.5-pro`. Gemini 2.0 models shut down 2026-06-01.

---

## xAI (Grok)

**Verified:** 2026-06-18 · **Live:** https://docs.x.ai/docs/models

| Model ID | Context (in) | Input | Output | Notes |
|----------|-------------|-------|--------|-------|
| `grok-4.3` | 1M | $1.25 | $2.50 | Flagship; reasoning + vision + server-side Web/X search |
| `grok-4.20-0309-reasoning` | 1M | $1.25 | $2.50 | Reasoning variant |
| `grok-4.20-0309-non-reasoning` | 1M | $1.25 | $2.50 | Faster non-reasoning |
| `grok-build-0.1` | 256K | $1.00 | $2.00 | Coding/SWE specialist |

⚠️ Third-party blogs still cite stale $2/$6 Grok pricing and delisted `grok-4`/`grok-3` — official page shows $1.25/$2.50 across the 4.20/4.3 family. Max-output caps unpublished.

---

## DeepSeek

**Verified:** 2026-06-18 · **Live:** https://api-docs.deepseek.com/quick_start/pricing

| Model ID | Context (in) | Max out | Input (cache miss) | Input (cache hit) | Output | Notes |
|----------|-------------|---------|--------------------|--------------------|--------|-------|
| `deepseek-v4-flash` | 1M | 384K | $0.14 | $0.0028 | $0.28 | Hybrid thinking; tools, JSON, FIM. No vision |
| `deepseek-v4-pro` | 1M | 384K | $0.435 | $0.003625 | $0.87 | Stronger reasoning; same features. No vision |

Legacy aliases `deepseek-chat` / `deepseek-reasoner` retire 2026-07-24. (Ignore the `pricing-details-usd` sub-page — it serves stale V3 numbers.)

---

## Mistral

**Verified:** 2026-06-18 · **Live:** https://mistral.ai/pricing

| Model | Model ID | Context | Input | Output | Notes |
|-------|----------|---------|-------|--------|-------|
| Mistral Large 3 | `mistral-large-2512` | 256K | $0.50 | $1.50 | Flagship MoE; vision, tools, structured, open weights |
| Mistral Medium 3.5 | `mistral-medium-3-5` | 256K | $1.50 | $7.50 | Frontier; agentic, `reasoning_effort` |
| Mistral Small 4 | `mistral-small-2603` | 256K | $0.10 | $0.30 | Hybrid; vision, open weights |
| Magistral Medium 1.2 | `magistral-medium-2509` | 128K | $2.00 | $5.00 | Reasoning (CoT) |
| Codestral | `codestral-2508` | — | $0.30 | $0.90 | Code completion & FIM |
| Devstral 2 | `devstral-2512` | — | $0.40 | $2.00 | Agentic coding |

⚠️ Aggregators list Small 4 at $0.15/$0.60 — official page says $0.10/$0.30.

---

## Open-weight (host-dependent pricing)

> Open-weight model prices are **set by whoever hosts them** (Groq, Together, Fireworks, DeepInfra, self-host) — there's no canonical vendor price. The figures below are one host's snapshot; **check your actual host**.

**Verified:** 2026-06-18 · Meta: https://ai.meta.com/blog/llama-4-multimodal-intelligence/ · Qwen: https://huggingface.co/Qwen

| Model | Model ID | Context | Input | Output | Host shown | Notes |
|-------|----------|---------|-------|--------|-----------|-------|
| Llama 4 Scout | `meta-llama/llama-4-scout-17b-16e-instruct` | up to 10M | $0.11 | $0.34 | Groq | 17B active/109B MoE; vision, tools |
| Llama 4 Maverick | `meta-llama/Llama-4-Maverick-17B-128E-Instruct-FP8` | 1M | $0.27 | $0.85 | Together | 17B active/400B MoE; vision, coding |
| Qwen3.5 flagship | `Qwen/Qwen3.5-397B-A17B` | 262K (ext. ~1M) | $0.60 | $3.60 | Together | 397B/17B MoE; thinking, vision+video, tools; Apache 2.0 |
| Qwen3.5 small | `Qwen/Qwen3.5-9B` | 262K | $0.17 | $0.25 | Together | Dense; reasoning + tools; Apache 2.0 |

Note: Qwen's current *flagships* (3.7 Max/Plus) are closed-weight / API-only. Llama 4 Behemoth is preview-only (unreleased).

---

## Don't-trust-your-memory traps (June 2026)

- **No GA Gemini 3.x Pro** — preview only; use `gemini-2.5-pro` for production deep reasoning.
- **Qwen's top models went closed-weight** (3.7 Max/Plus) — the open line is Qwen3.5.
- **Grok delisted plain `grok-4`/`grok-3`**; blogs still publish stale $2/$6 pricing.
- **DeepSeek's `pricing-details-usd` page serves stale V3 numbers** — use the quick-start pricing page.
- **Max-output caps are frequently unpublished** (Grok, parts of Mistral/Qwen/Llama) — left blank here rather than guessed.

When the number matters, fetch it live from the provider's Models API or pricing page above — don't quote this file in production without re-checking.
