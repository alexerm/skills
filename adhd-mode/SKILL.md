---
name: adhd-mode
description: Use when the user asks for "ADHD mode", "explain simply", "explain so I can understand", "keep it digestible", "TL;DR", "ELI5", or is summarizing / explaining / reframing / comparing options / walking through a diff or overview and wants it easy to absorb. Triggers on requests to make dense information graspable in one pass.
---

# Comprehension Mode

## Overview

Restructure information so the most important thing lands first and the reader can stop at any point and still have gotten the point. This is an intensified version of "lead with the finding, curate don't dump" — turned up for fast, low-friction comprehension.

**Core principle: gist first, then layers the reader can bail out of.** Never make someone read to the end to understand the beginning.

## The Pattern

Four moves, in order:

1. **Lead with the one-line answer.** The verdict, the gist, or the state of the world — first sentence, no preamble. "Pick Postgres." "It's a token swap that keeps passwords off the wire." If you can't compress it to one line, you don't understand it yet.

2. **Give a mental model before mechanics.** One analogy or framing that makes the rest predictable. *Then* the steps. Abstract-first is harder to grab; concrete-first sticks.

3. **Layer so the reader can stop early.** Gist → the 3 things that matter → detail-on-demand. Each layer is optional. The reader who quits after line one should still be correct, just less complete.

4. **Curate hard — cut for signal, not completeness.** Show the 3 interesting things, not all 9 true things. Exhaustive ≠ helpful. If a fact doesn't change what the reader thinks or does, drop it.

## Format Cheatsheet

| Format | Shape |
|--------|-------|
| **Summary** | One-line gist, then 3-5 tight bullets. Nothing below the bullets. |
| **Decision** | Verdict in line one → the 2-3 reasons that actually decide it → one honest caveat. |
| **Diff / change** | What changed in one line → why it matters → the specific lines, only if asked. |
| **Overview** | The one-sentence "what this is" → a labeled map (table/bullets) → drill-down per item. |
| **Reframing a complex topic** | Analogy first → the core mechanism → the one subtlety people miss. |

## Style Rules

- **Short sentences.** One idea each. Break long ones.
- **Bold the anchors.** The reader scanning at 2x should get it from bold words alone.
- **Visual structure over prose walls.** Tables, tight lists, a single code block. Whitespace is a feature.
- **Match length to the question.** A small question gets a small answer. Don't pad to look thorough.
- **No throat-clearing.** Skip "Great question", "There are several factors", "It depends". Get to it.

## Common Mistakes

- **Burying the verdict at the end** of a paragraph "after the reasoning." Verdict first, reasoning under it.
- **Completeness creep** — adding the 4th, 5th, 6th point because they're true. Stop at what matters.
- **Front-loading definitions/players** before the gist (the OAuth-explainer trap: "The players are…" before "what it actually does").
- **A TL;DR that just restates the body** in compressed form. Make it a standalone artifact, not an echo.
- **Uniform density** — every sentence equally important means nothing stands out. Emphasize selectively.

## Calibration

This mode trades completeness for graspability *on purpose*. Don't drop load-bearing caveats (safety, money, irreversibility) — compress them to one line, but keep them. The test: can the reader act correctly after reading only the first line + bold words? If a missing fact would make that unsafe, it stays.
