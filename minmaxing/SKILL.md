---
name: minmaxing
description: Use when optimizing any measurable outcome through iteration — conversion rates, backlink counts, prompt consistency, design scores, ad CTR, page speed, or any KPI. Use when gains are flattening and you need to find a structurally better approach.
---

# Minmaxing

**Pick one number. Decompose the system. Optimize each piece. When you plateau, restructure.**

Minmaxing treats any creative or technical output as an optimization problem: define what "better" means numerically, break the system into independently tunable parts, improve each part in a tight measure-change-measure loop, and when local gains dry up, search for a structurally different approach that resets the ceiling.

## When to Use

- Iterating on any artifact (page, post, prompt, design, ad, email) with a measurable goal
- "Make it better" isn't actionable without decomposition
- Gains are flattening (local maximum)

**Not for:** One-shot tasks, undefined metrics, pure brainstorming (brainstorm first, THEN minmax).

## Phase 0: Align — What Does "Better" Mean?

**Before optimizing anything, clarify what you're optimizing FOR.**

"Optimize this landing page" is not a task — it's a direction. Better for whom? Measured how? Over what timeframe? The same page optimized for conversion rate looks different than one optimized for SEO traffic, brand perception, or trial-to-paid rate.

**When the user says "optimize", "improve", or "make it better" — STOP and ask:**

1. **What matters most?** Surface 2-3 candidate KPIs and ask them to pick one.
   - "This landing page could be optimized for signup rate, time-on-page, or organic traffic. Which matters most right now?"
   - "This blog post — are we optimizing for backlinks, organic traffic, or social shares? They pull in different directions."
   - "This prompt — consistency across runs, output quality per-run, or latency?"

2. **What's the constraint, not the goal?** Everything that isn't the primary KPI becomes a floor.
   - "If we're maximizing signup rate, is there a minimum page load speed or mobile experience we can't break?"

3. **What does success look like?** Get a target number, or at least a direction + magnitude.
   - "We're at 2.3% conversion. Are we aiming for 4%? 6%? Or just 'noticeably better'?"

**Don't assume. Don't guess. Don't pick the "obvious" KPI.** The user optimizing a blog post for backlinks will make very different choices than one optimizing the same post for organic traffic. Get alignment first, then decompose.

**Skip Phase 0 only when:** the user explicitly names a metric ("maximize CTR") or context makes it unambiguous.

## Tooling Up — Don't Optimize From Your Head

**The skill is useless if you only think about optimization. You must DO optimization.**

Before entering the loop, ask: **what tools, data sources, and measurement capabilities do I need?** Then find them, use them, or build them.

### Find tools
Search for what's already available — MCP tools, scripts, APIs, CLI utilities, browser automation. Don't assume you have nothing. Check what's in the environment.
- Analytics: PostHog, Google Analytics, GSC, ad platform APIs
- Measurement: Lighthouse, PageSpeed, accessibility auditors
- Research: web search, competitor page fetching, SERP analysis
- Content: existing content indexes, databases, CRM data

### Use tools aggressively
Every phase of the loop should involve tool use, not just reasoning:
- **Baseline**: Don't accept "we think it's 2.3%" — query the actual data source
- **Research**: Fetch competitor landing pages. Read them. Extract patterns. Don't hypothesize what competitors do — go look.
- **Measure**: After each change, run the measurement tool. Screenshot it. Diff it.
- **Validate**: Use a different tool/model to score or critique your work

### Build tools when needed
If no tool exists for what you need, write one:
- A scoring script that evaluates headline variants against criteria
- A comparison harness that screenshots before/after
- A batch evaluator that tests prompt variants across N runs
- A data pipeline that pulls metrics into a format you can query

**The agent that builds a measurement tool on iteration 1 will outperform the agent that guesses for 10 iterations.** Invest in tooling early — it compounds across every iteration.

## The Loop

```dot
digraph minmax {
  rankdir=TB;
  node [shape=box];

  align [label="0. ALIGN\nWhat does 'better' mean?"];
  define [label="1. DEFINE\nPick KPI + baseline"];
  decompose [label="2. DECOMPOSE\nBreak into pieces"];
  optimize [label="3. OPTIMIZE PIECE\nChange one thing, measure"];
  recompose [label="4. RECOMPOSE\nWhole > sum of parts?"];
  plateau [label="Plateau?\nGains < effort" shape=diamond];
  restructure [label="5. RESTRUCTURE\nNew approach"];
  done [label="Target met" shape=doublecircle];

  align -> define;
  define -> decompose;
  decompose -> optimize;
  optimize -> optimize [label="improved → next piece"];
  optimize -> recompose [label="all pieces tuned"];
  recompose -> plateau;
  plateau -> optimize [label="headroom remains"];
  plateau -> restructure [label="stuck"];
  restructure -> decompose [label="new decomposition"];
  recompose -> done [label="target met"];
}
```

---

### 1. Define — Pick the Numbers

Decided in Phase 0. Three patterns depending on what the user needs:

**Single metric** — one KPI, everything else is a floor:
```
MAXIMIZE: Signup rate     BASELINE: 2.3% (14d, n=4200)    TARGET: 4.0%
FLOORS:   Load <2s, mobile-friendly
```

**Multi-metric** — 2-3 KPIs that all matter, with a priority order for when they conflict:
```
OPTIMIZE: Speed AND binary size         (priority: speed > size when they conflict)
BASELINE: 340ms exec, 12MB binary       TARGET: <200ms exec, <8MB binary
FLOOR:    Correctness (all tests pass)
```

**Composite metric** — when the user's real goal is a blend, define a scoring function:
```
SCORE = 0.6 × (conversion %) + 0.3 × (time on page / 5min) + 0.1 × (bounce rate inverted)
BASELINE: 0.42    TARGET: 0.65
```

| Pattern | When to use | Risk |
|---|---|---|
| Single | One thing clearly matters most | May ignore important secondary effects |
| Multi | 2-3 genuinely independent axes ("speed and size") | Harder to judge tradeoffs — set priority order |
| Composite | Blended goal ("overall page quality") | Weights are assumptions — revisit if results feel wrong |

**The anti-pattern is zero metrics, not multiple metrics.** Multiple is fine as long as each is baselined, measurable, and has a priority order for conflict resolution.

**Baseline everything before touching anything.** No baseline = no optimization.

### 2. Decompose — Break Into Tunable Pieces

**The most important and most skipped phase.**

Every artifact is a system of parts with different leverage. Decompose, rank, attack highest-leverage first. Different domains decompose along completely different axes — that's the insight.

**Landing page → Signup rate:**
```
1. Hero headline + subhead     [HIGH]  — frames everything
2. CTA copy + placement        [HIGH]  — the conversion moment
3. Social proof                [MED]   — trust, reduces friction
4. Feature/benefit list        [MED]   — justification for action
5. Page load speed             [MED]   — every 100ms ≈ -1% conversion
6. Visual design / whitespace  [LOW]   — polish, not persuasion
7. Footer / navigation         [LOW]   — rarely seen before conversion
```

**Blog post → Backlinks:**
```
1. Core linkable asset (data, framework, visual)  [HIGH]  — the thing people link TO
2. Title + meta description                        [HIGH]  — click-through from SERP/social
3. Outreach angle / hook                           [HIGH]  — why someone would share
4. Internal linking structure                      [MED]   — distributes authority
5. Content depth + originality                     [MED]   — qualifies for expert links
6. Schema markup / technical SEO                   [LOW]   — table stakes
```

**LLM prompt → Consistent structured output:**
```
1. Output format specification    [HIGH]  — explicit schema, examples
2. Few-shot examples              [HIGH]  — show don't tell
3. Task framing / role            [MED]   — sets the response mode
4. Constraint language            [MED]   — "must", "never", "always"
5. Input preprocessing            [LOW]   — normalization before prompt
```

**Rules:**
- 5-8 pieces. More = wrong abstraction level.
- Each piece independently changeable.
- Leverage estimates are hypotheses — the loop validates them.
- HIGH exhausted before LOW. Always.

### 3. Optimize — The Tight Loop

For each piece, highest leverage first:

```
1. RESEARCH — what do top performers do for this piece? Fetch examples, pull data. Don't guess.
2. HYPOTHESIZE — what change and why, informed by research
3. CHANGE one thing only
4. MEASURE — run the measurement tool, not your intuition
5. KEEP if better, REVERT if worse, ARCHIVE if neutral
6. LOG: what → what, result, WHY it worked/didn't
```

**Iron rule: ONE CHANGE AT A TIME.** Two changes = you don't know which helped.

**Second iron rule: MEASURE WITH TOOLS, NOT OPINIONS.** If you can't run a tool to evaluate the change, build one before proceeding. "I think this is better" is not measurement.

```
PIECE: Hero headline
#1: "Schedule meetings with AI" → "Stop scheduling meetings. Let AI do it."
    +0.4% (2.3→2.7%) — negative framing + agency beat feature statement
#2: → "You booked 47 meetings last week. AI does it in 2 seconds."
    +0.6% (2.7→3.3%) — specific number creates recognition, time contrast creates urgency
```

**Stop a piece when:** last 2-3 changes neutral, or another piece has more headroom.

### 4. Recompose — Check the Whole

Independently-tuned pieces can clash. Quick check for:
- **Redundancy** — two pieces making same argument → diversify angles
- **Contradiction** — "simple tool" headline + complex feature list
- **Flow breakage** — no natural reading/interaction path
- **Tone mismatch** — inconsistent voice across pieces

Small adjustments only. If major surgery needed, you decomposed wrong → Phase 5.

### 5. Restructure — Escape the Local Maximum

**Where most optimization efforts fail — they plateau and declare victory.**

Signs you're stuck: 5+ neutral changes, A/B testing synonyms, competitors with worse execution outperforming you.

**Four escape strategies:**

**Question the frame.** Are you optimizing the right thing?
- Optimizing page copy → what if the problem is the *offer*?
- Optimizing ad CTR → what if high-CTR attracts wrong audience?
- Improving prompt consistency → what if the model is wrong for this task?

**Study what outperforms.** Find examples that blow past your ceiling — what's *structurally* different, not just better-executed?

**Invert an assumption.** Flip something you assumed fixed.
- "Must explain the product" → what if a 10-second demo video?
- "Must be comprehensive" → what if a single striking visualization?
- "Prompt must be detailed" → what if minimal instructions + one perfect example?

**Change the unit.** Zoom out one level.
- Page → funnel (traffic source is the problem)
- Post → series (hub + spokes > standalone)
- Prompt → system (add validation step instead of perfecting one prompt)

**After restructuring → back to Phase 2.** New structure, new decomposition, higher ceiling.

## Persistent Mode — Ralph Loop Integration

By default, the agent runs a few iterations and stops. For deep optimization (10+ iterations across all pieces until the target is provably hit), wire minmaxing into a Ralph Loop.

**When to use persistent mode:**
- Target is ambitious (2x+ improvement) and requires exhausting many pieces
- The work is measurable by tools, not human judgment (so the loop can self-verify)
- You can walk away and let it run

**How to set it up:**

```bash
/ralph-loop "Follow the minmaxing skill. KPI: [metric]. Baseline: [X]. Target: [Y].

State file: .claude/minmax-state.md (create on first iteration, read on subsequent ones).

Each iteration:
1. Read .claude/minmax-state.md for current piece, iteration count, and log
2. Run one optimization step (RESEARCH → HYPOTHESIZE → CHANGE → MEASURE → LOG)
3. Update .claude/minmax-state.md with results
4. If piece plateaued (3 neutral changes), move to next piece
5. If all pieces exhausted, attempt RESTRUCTURE
6. If target met, output <promise>TARGET MET</promise>

Never output the promise unless the measurement tool confirms the target." \
  --completion-promise "TARGET MET" --max-iterations 50
```

**The state file is key.** Ralph Loop feeds the same prompt each iteration, but the agent sees its own previous work in files. `.claude/minmax-state.md` carries the decomposition, current piece, iteration log, and measurement results across iterations — giving each round full context of what's been tried.

**State file format:**
```markdown
## Metric Card
OPTIMIZE: [metric]  |  BASELINE: [X]  |  CURRENT: [Y]  |  TARGET: [Z]

## Decomposition
1. Piece A [HIGH] — status: optimizing (iteration 3)
2. Piece B [HIGH] — status: queued
3. Piece C [MED]  — status: queued
...

## Iteration Log
### Piece A
#1: [old] → [new] | RESULT: +0.4% | WHY: ...
#2: [old] → [new] | RESULT: +0.2% | WHY: ...
#3: [old] → [new] | RESULT: neutral | WHY: ...
→ PLATEAU — moving to Piece B

## Tools Built
- scripts/score_headline.py — 7-dimension weighted scorer
```

**Without persistent mode**, the skill still works for single-session optimization — the agent runs a few iterations and hands you the results. Persistent mode is for when you want the full 50-iteration grind.

## Quick Reference

| Phase | Action | Output |
|---|---|---|
| **Define** | KPI(s), baseline, target, priority order | Metric card |
| **Decompose** | 5-8 pieces, rank leverage | Piece list |
| **Optimize** | One change/measure per iteration | Iteration log |
| **Recompose** | Check harmony | Adjustment notes |
| **Restructure** | Question frame, study outliers, invert, zoom out | New decomposition |

## Common Mistakes

| Mistake | Fix |
|---|---|
| Picking KPIs without asking | The "obvious" metric is often wrong. Ask what "better" means. |
| No baseline | Measure FIRST. No exceptions. |
| Multiple KPIs without priority order | Multi-metric is fine. No conflict resolution rule is not. |
| Two changes at once | Revert. One change. Measure. |
| Skipping decomposition | "Make it better" isn't a plan. Break it down. |
| Polishing LOW before HIGH exhausted | Leverage order. Always. |
| Victory at plateau | Plateau = restructure, not stop. |
| Restructuring too early | Exhaust the loop first. Restructuring is expensive. |
| No iteration log | No log = no learning. Log every change + result + WHY. |
| Optimizing from your head | Use tools to research, measure, validate. Build tools if none exist. |
| Stopping after 3-4 iterations | Agents quit early. For ambitious targets, use persistent mode (Ralph Loop). |

## Red Flags — You're Doing It Wrong

- Tweaking font sizes when the headline doesn't convert
- Running your 6th A/B test on button color
- "It feels better" without measurement
- Applying the same approach after 3 neutral results
- Confusing activity (many changes) with progress (metric improvement)

**All of these mean: STOP. Go back to your iteration log. What does the data say?**
