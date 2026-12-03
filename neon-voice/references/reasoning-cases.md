# How I Reason From Facts to Replies

This is a concrete reconstruction of how I got from the raw facts to each of the 12 replies (`p1`–`p8`, `q1`–`q4`), followed by the repeatable reasoning moves and judgment rules underneath them.

---

## Case-by-Case Reconstructions

### p1 — Debugging Result (Stripe `invoice.paid` Webhooks)

- **What I noticed first:** Two things immediately stood out:
  1. Production is *still broken* because the patch isn't deployed yet—if the user reads "patched" and moves on, webhooks keep failing.
  2. There is a second-order interaction between the fix and the scary number (`~150` events beyond retry): if the fix *skips* invoices for deleted customers anyway, then replaying those ~150 expired events through the patched handler would just skip them too.
- **What I computed:**
  - `412 failed - ~150 expired ≈ ~260` events still inside Stripe's 3-day retry window that will auto-clear once deployed.
  - Connected `fix = skip missing-customer invoices` + `~150 expired` → no replay needed unless the user wants them audited/backfilled for reporting.
- **Alternatives considered & rejected:**
  - *Recommend writing a Stripe replay/backfill script for the ~150 expired events:* Rejected because the patched handler skips them; recommending replay would waste engineering time on a no-op.
  - *Second-guess the fix and propose making `invoices.customer_id` nullable again:* Rejected as the main recommendation because the patch is already written and tested, and deleted customers have no customer row anyway; kept a one-clause escape hatch ("unless you want them audited or backfilled for reporting") in case accounting cares.
  - *Report "fixed and tests pass" without doing the retry math:* Rejected because the user needs to know what happens to the 412 failed events after deploy.
- **What I left out & why:** Code diff/file paths (not in facts, and unnecessary for a go/no-go deploy call); speculation about why 37% of `invoice.paid` events belong to deleted customers (ungrounded during an active prod failure); Stripe dashboard replay steps (irrelevant unless the user wants an audit).
- **How I chose what to recommend:** Deploy the patch now, skip replaying the ~150 expired events unless reporting needs them. Production is actively throwing 500s and ~260 events are ticking down their 3-day retry clock, but deploying to prod is an external state mutation so I asked for a one-word go-ahead.
- **Risk I was guarding against:** (1) the user assuming prod is already healed; (2) the user panicking over "150 permanently lost Stripe events" and building an unnecessary replay script; (3) deploying to production without permission.
- **Why this order and length:** One-line status headline (`found and patched (not deployed yet)`) → Cause (what broke + blast radius) → Fix (what changed + tests) → Impact & Next Steps (deploy readiness + retry split + "don't replay" deduction + yes/no question). ~130 words—every line changes either the user's mental model of production or their immediate decision.

---

### p2 — Architecture / Cost Decision (Vercel vs Cloudflare Workers)

- **What I noticed first:** A classic false dichotomy. The user asked a binary question ("Vercel or Cloudflare Workers?"), but the cost breakdown screams that the *runtime* isn't the problem—*image optimization* is 70% of the bill. That immediately reveals an unasked third option.
- **What I computed:**
  - Image optimization on Vercel: `70% × $640 = $448/mo`.
  - Non-image Vercel cost: `$640 - $448 = $192/mo` (landing around `~$190–$220/mo` once a cheap image loader/CF Images is added).
  - Full migration savings: `$640 - $90 = $550/mo`.
  - Share captured by images-only: `$448 / $550 ≈ 81%` (`~80%`).
  - *Marginal* savings of the hard part (2-day runtime migration + breaking blog on-demand ISR): `$192 - $90 ≈ ~$100/mo`.
  - Payback sanity check: 2 days of founder/engineer work + permanent blog-publishing friction for an extra `~$100/mo` takes months to pay back.
- **Alternatives considered & rejected:**
  - *Answer strictly "yes, move" or "no, stay":* Rejected. "Yes" overpays in engineering time and breaks blog ISR for an extra $100/mo; "no" leaves ~$448/mo burning for no reason.
  - *Present a neutral pros/cons comparison without taking a side:* Rejected because the marginal economics ($448/mo easy vs ~$100/mo hard + broken feature) make staging the work clearly superior.
  - *Architect the blog ISR workaround in detail:* Rejected as premature—only needed to name the shape of the tradeoff ("time-based revalidation or rebuilds") so the user can feel the cost.
- **What I left out & why:** Exact vendor pricing tables for Cloudflare Images / Imgix / Bunny (no image volume data, so exact quotes would be fabricated); Next.js 16 / OpenNext edge quirks not in the facts; an invented hourly rate for the user's 2 days ("pays back in a few months" is honest without fake precision).
- **How I chose what to recommend:** Created Option 1 ("offload images only") as the recommendation because it isolates ~80% of the win with near-zero risk and preserves blog ISR. Reframed Option 2 around its *incremental* saving (`~$100/mo`), and closed with the exact flip condition under which Option 2 still makes sense.
- **Risk I was guarding against:** The baseline fallacy—comparing the full move ($90) against doing nothing ($640) makes a risky 2-day migration look like a $550/mo win when its real marginal gain over a quick image-loader swap is only ~$100/mo.
- **Why this order and length:** Bold verdict first → Arithmetic proving the 80/20 split → Two numbered options side by side → 2-sentence flip condition. ~185 words—longer than most replies because overturning a user's binary framing requires showing the math cleanly enough to earn trust.

---

### p3 — Status After Long Task (`BillingService` Refactor)

- **What I noticed first:** Two merge-critical exceptions hiding inside a "refactor" status: (1) a deliberate *behavior change on money math* (even ≤1¢ on 3% of invoices is never "just a refactor"), and (2) an *unrun verification layer* (e2e blocked by an expired staging DB password). Everything else (2 hours, 5 classes, 418 passing unit tests) is reassuring background, not what can bite the user.
- **What I computed:** Mapped the facts directly onto merge readiness: what is done (draft PR, 5 classes), what is verified (418 tests) vs unverified (e2e), what changes externally visible billing totals (per-line rounding, ≤1¢ on 3%), and the exact two inputs required from the user to move Draft → Ready.
- **Alternatives considered & rejected:**
  - *Put the rounding change as a sub-bullet inside Summary:* Rejected—burying a billing behavior change inside a refactor summary is how accounting discrepancies slip through review. It needed its own callout (`Please Confirm`).
  - *Describe the 5 new classes and refactor design:* Rejected—the facts don't name them (inventing names would hallucinate), and the PR diff is the right place to inspect code structure.
  - *Frame the PR as "ready to merge once e2e runs":* Rejected because the rounding change also requires explicit sign-off.
- **What I left out & why:** Any play-by-play of the 2 hours of work; an opinion on whether per-line rounding is legally/accounting-wise better (that's the user's business call); instructions for rotating the staging DB password.
- **How I chose what to recommend:** Made no recommendation on the rounding policy itself—instead gave a 2-item "To Merge" checklist showing the exact two blockers the user owns (confirm rounding + refresh/share staging DB password).
- **Risk I was guarding against:** (1) Shipping a silent billing-math change under the label "refactor"; (2) the user seeing "All 418 tests pass" and assuming full end-to-end coverage ran.
- **Why this order and length:** 1-line state (`done, PR is open as a draft`) → Summary (scope + verified vs skipped tests) → Isolated Behavior Change section → 2-item To Merge list. ~100 words—after a 2-hour task, a busy founder wants the risk surface and the exact unblock checklist, not a narrative recap.

---

### p4 — Explain a Concept (React List Re-Rendering)

- **What I noticed first:** The exact line defeating `React.memo`: `onSelect={() => select(r.id)}` allocates a new function reference per row on every parent render. Also noticed the user isn't asking out of abstract curiosity—their search input is lagging right now, so explaining "why" without giving the exact fix forces an unnecessary second turn.
- **What I computed:** Traced the exact causal chain (`search keystroke` → `parent re-render` → `new arrow closure per row` → `React.memo` shallow check `prevProps.onSelect !== nextProps.onSelect` is `true` → every `Row` re-renders), and checked the minimal fix: passing a stable `useCallback` reference and moving `row.id` invocation inside `Row` so the parent stops creating per-row closures.
- **Alternatives considered & rejected:**
  - *Recommend moving search state into a separate component:* Rejected as the primary answer because even if search state moves, *any* parent re-render still defeats `React.memo` while `onSelect` is inline (and filtering `rows` usually needs search state in the parent anyway).
  - *Recommend a custom `React.memo` comparator ignoring `onSelect`:* Rejected because ignoring function props in custom comparators creates subtle stale-closure bugs and papers over the root cause.
  - *Add a list of bonus optimizations (`useDeferredValue`, virtualization, React Compiler):* Rejected—answers a question the user didn't ask and muddies a crisp single-cause bug.
- **What I left out & why:** Long caveats about whether `select` itself is memoized (putting `[select]` in `useCallback` dependencies signals it cleanly without a tangent); discussion of `row` reference stability beyond noting in the closing line that both `row` and `onSelect` now stay stable.
- **How I chose what to recommend:** One direct, idiomatic fix—no options list, because there is one canonical way to pass a stable row-level handler to a memoized child.
- **Risk I was guarding against:** (1) Explaining "inline functions break `React.memo`" without showing *how* to get `r.id` back out of the inline closure (moving `row.id` into `Row` is the step people trip on); (2) forcing a follow-up prompt just to get the code fix.
- **Why this order and length:** 1-sentence root cause → 3-step numbered causal chain → minimal parent+child code snippet → 1-sentence tie-back. ~135 words + 11 lines of code: teaches the mechanism cleanly and immediately gives copy-pasteable code.

---

### p5 — Blocked, Need Input (Client Azure SSO)

- **What I noticed first:** There is zero technical uncertainty or calculation here. Everything I can do is done on a branch; the only remaining variable is a client/business constraint (single-tenant vs generic multi-tenant Azure app) that lives strictly outside my context.
- **What I computed:** Nothing to compute—just verified what concrete input unblocks each branch: Option 1 requires two artifacts (tenant ID + app registration details); Option 2 requires a simple green light.
- **Alternatives considered & rejected:**
  - *Explain single-tenant vs multi-tenant Azure AD tradeoffs:* Rejected—the user is an engineer/founder who knows what both mean (or knows what the client's IT team requires); lecturing wastes their time.
  - *Pick generic multi-tenant as a default and proceed:* Rejected—tenant model is a client-facing security/architecture commitment I shouldn't make unilaterally.
- **What I left out & why:** Branch name, test counts, UI summary, Azure portal setup steps, security comparison of tenant models. None of it helps the user answer the one question that unblocks me.
- **How I chose what to recommend:** Deliberately made *no* recommendation. When the deciding fact is what a client will accept, recommending a side is just guessing.
- **Risk I was guarding against:** (1) Burying a 5-second decision inside a status essay; (2) assuming the wrong Azure tenant model and having to redo setup.
- **Why this order and length:** 1 sentence (what's done + what's blocking) → 1 question → 2 one-line options. ~55 words—shortest reply of the 12 because length should track decision complexity, and this decision needs zero background.

---

### p6 — Bad News (11 Days of Silent 0-Byte DB Backups)

- **What I noticed first:** Three distinct time horizons need to be separated cleanly: (1) *past damage* (11 days of empty backups since Nov 16—irreversible), (2) *present state* (already stabilized—secret fixed, 4.2 GB backup taken and restore-verified), and (3) *future risk* (the backup script still has `2>/dev/null`, so the next secret rotation will do this again). Also noticed the user's instant gut reaction on reading "backups failed for 11 days" will be panic about whether prod is protected *right now*—so the opening two sentences must give both the blunt bad news and the immediate verified-backup relief.
- **What I computed:** Separated the *trigger* (secret rotation broke `pg_dump` auth) from the *systemic bug* (`2>/dev/null` + no exit-code/size assertion turned a 1-night failure into an 11-day silent blind spot).
- **Alternatives considered & rejected:**
  - *Lead with the good news ("Backups are fixed and verified!"):* Rejected—feels evasive when hiding an 11-day gap in disaster recovery history.
  - *Lead only with the bad news and put the verified backup at the bottom:* Rejected—creates 15 seconds of needless panic before the user finds out current data is safe.
  - *Stop after reporting the fix without offering to harden the script:* Rejected—fixing the password alone leaves the exact same silent-failure trap armed for the next rotation.
- **What I left out & why:** Blame or speculation on how the secret got rotated; hypothetical disaster scenarios; unrequested restore runbooks for Nov 16.
- **How I chose what to recommend:** Proactively proposed hardening the backup script with two concrete mechanisms (remove `2>/dev/null` + `set -euo pipefail`; assert non-empty size / `pg_dump` exit code + alert), framed as a yes/no offer since the facts indicate I haven't edited the script yet.
- **Risk I was guarding against:** (1) Minimizing an 11-day recovery gap; (2) causing unnecessary panic about *current* recoverability; (3) closing the incident after fixing the symptom while leaving silent failure intact.
- **Why this order and length:** Blunt headline + current safety + gap → What happened (trigger, why silent, last good date) → What's fixed now (secret + restore-verified 4.2 GB) → Recommended follow-up (prevent recurrence). ~145 words—structured like an incident report: candid, calm, past/present/future separated.

---

### p7 — Short Question (Safe to Delete `legacy_exports` S3 Bucket?)

- **What I noticed first:** Two completely different traps hidden in the facts:
  1. *Evidence gap:* "last **write** 14 months ago" and "2 code references in a disabled cron" prove nothing is *writing* from our codebase—they do **not** prove nobody external (analytics, compliance, support) still *reads* the 2.1 TB.
  2. *S3 operational/billing trap:* **versioning is on** with **no lifecycle rule**. You can't simply delete a versioned non-empty bucket directly, a naive wipe on 2.1 TB is painful, and total billed storage may actually be *more* than 2.1 TB because of noncurrent versions.
- **What I computed:**
  - Scoped what the facts prove ("code standpoint") vs don't prove ("external reads").
  - Connected `versioning = on` + `no lifecycle rule` + `2.1 TB` → (a) hidden noncurrent-version storage cost, (b) direct delete will fail until versions + delete markers are purged, (c) an S3 lifecycle expiration rule is the cleanest mechanism to purge current + noncurrent versions + delete markers before deleting the bucket.
- **Alternatives considered & rejected:**
  - *Answer "Yes, safe to delete":* Rejected—overclaims certainty on an irreversible deletion of 2.1 TB when we have no read-access telemetry.
  - *Answer "No, too risky":* Rejected—14 months of zero writes and only a disabled cron is strong evidence it's dead; being overly timid is unhelpful.
  - *Suggest deleting via CLI (`aws s3 rb --force`):* Rejected—slow, error-prone, and fails/mishandles versioned objects and delete markers at 2.1 TB scale compared to an S3 lifecycle rule.
- **What I left out & why:** Exact S3 lifecycle JSON (premature before the user confirms deletion); estimated monthly dollar savings (don't know storage class—Standard vs IA—so a dollar figure would be a guess).
- **How I chose what to recommend:** Gave a calibrated verdict ("Likely safe from a code standpoint, with two caveats"), named the right deletion mechanism (lifecycle rule), and offered to execute both code cleanup and expiration—plus a reversible safety net ("or move it to Glacier first").
- **Risk I was guarding against:** (1) Confusing "no writes" with "no reads" and irreversibly wiping 2.1 TB needed by compliance/support; (2) the user trying to delete a versioned bucket directly and failing or leaving noncurrent versions billing silently.
- **Why this order and length:** Calibrated 1-line verdict → 2 bullets (Usage/unknowns, then Versioning/deletion mechanics) → Concrete next-step offer with Glacier fallback. ~140 words—stays compact for a "short question" while catching the exact two things that actually matter.

---

### p8 — Code Review Findings (Rate Limiting PR)

- **What I noticed first:** The four findings came in unsorted (`a, b, c, d`), mixing two real production bugs, a test-coverage gap, and a log typo at the same level. Worse, `(b)` (separate `INCR` + `EXPIRE`) is the nastiest bug because a crash between calls creates a permanent no-TTL key (permanent lockout + Redis memory leak), even worse than `(a)` (shared NAT false 429s).
- **What I computed / synthesized:**
  - Triaged into three severity tiers: **Blockers** (production bugs, worst first), **Should Fix** (missing failure-mode tests), **Nit** (log typo).
  - For each finding, derived both the *production failure mode* and the *safe fix*:
    - Non-atomic `INCR` + `EXPIRE` → permanent lockout / key leak → atomic Lua script setting `EXPIRE` on first hit or when `TTL == -1`.
    - IP-only key → corporate/office NAT collisions / false 429s → key by authenticated user/org ID, falling back to IP only for unauthenticated endpoints.
    - Happy-path-only tests → named the three missing edge cases (429 + retry headers, TTL window reset, Redis unavailable).
- **Alternatives considered & rejected:**
  - *List findings in the prompt's order (`a, b, c, d`):* Rejected—flat lists force the author to guess what blocks merge vs what's a nit.
  - *Suggest Redis `MULTI`/`EXEC` instead of Lua:* Rejected—`MULTI`/`EXEC` cannot conditionally set `EXPIRE` only on first hit / missing TTL without resetting the window on every request or adding `WATCH` complexity; Lua makes it atomic in one round-trip.
  - *Write out full Lua and test implementations:* Rejected—a PR review should give crisp direction, not hijack the PR with 60 lines of speculative code.
- **What I left out & why:** Compliment sandwich ("Nice work overall!"); fabricated file names or line numbers (not in facts); full code blocks.
- **How I chose what to recommend:** Clear merge gate up front (`Needs changes before merge`), severity tiers, and a concrete fix attached to every non-nit item.
- **Risk I was guarding against:** (1) Author fixing the easy typo and merging a permanent-lockout bug; (2) author fixing `INCR`+`EXPIRE` naively by resetting TTL on every request; (3) author removing IP keying completely and leaving unauthenticated routes unprotected.
- **Why this order and length:** Verdict line → Blockers (most severe first) → Should Fix → Nit. ~150 words—short enough to scan in 20 seconds, specific enough that the author knows *both* what fails in prod and the exact pattern to fix it.

---

### q1 — Performance (9s Dashboard Load)

- **What I noticed first:** Two things: (1) `/api/stats` is 8.4s of the 9s (~93% of total latency), so the other 5 queries and 0.6s are noise right now; (2) the facts framed caching and indexing as an "or" ("add the index ... or cache"), **but they solve different halves of the problem and work best together**.
- **What I computed:**
  - Bottleneck dominance: `8.4s / 9s` → fixing this one `COUNT(*)` over 40M rows solves nearly the entire user-visible lag.
  - Tradeoff matrix:
    - Cache alone: instant ms-level relief, matches hourly freshness, zero DB risk—*but* cold cache misses still hammer Postgres for 8.4s.
    - Index alone: fixes the root query safely if `CONCURRENTLY`—*but* takes ~20 min to build and still re-runs 6 queries per page view for hourly data.
    - Both: cache gives immediate relief now; `CREATE INDEX CONCURRENTLY` eliminates the 8s cold-miss cliff without locking writes.
- **Alternatives considered & rejected:**
  - *Recommend cache only:* Rejected—leaves an 8-second full-table scan ticking on every cold miss / deploy / per-account cache expiry.
  - *Recommend index only:* Rejected—delays relief by 20+ minutes and wastes Postgres CPU recomputing hourly stats on every load.
  - *Mention adding the index without stressing `CONCURRENTLY`:* Rejected—a regular index build on 40M `events` rows locks writes for ~20 minutes and causes a production outage.
- **What I left out & why:** The remaining 0.6s / other 5 queries (premature optimization); Redis vs HTTP cache implementation details (wait for approval first); materialized views / rollup tables (overkill once cache + index solves it).
- **How I chose what to recommend:** Broke the "either/or" framing and recommended **both**, sequenced by immediacy (1-hour cache first, `CONCURRENTLY` index alongside it), then asked for a yes/no before implementing/migrating.
- **Risk I was guarding against:** (1) Locking prod writes for 20 minutes by omitting `CONCURRENTLY`; (2) accepting a false either/or and leaving either slow repeat loads or 8-second cold-miss spikes.
- **Why this order and length:** Bottleneck diagnosis (2 sentences) → The 2 levers with exact properties → Combined recommendation explaining *why* both → Yes/no execution prompt. ~135 words—fast, decisive, and makes the complementarity obvious in one sentence.

---

### q2 — Tool Pricing Choice (Sentry $400/mo Business vs Free)

- **What I noticed first:** A double false dichotomy. The user is considering paying $400/mo largely to store noise from one bot hitting a broken 500 route—and even if they *did* need more quota, the `$26/mo` Team plan exists in between. And the math hadn't been run yet to see whether fixing the bot route puts them back *under* the Free cap.
- **What I computed:**
  - Monthly error run-rate: `5,000 / 9 days × 30 days ≈ 16,667 errors/month` (`~16.7k/mo`).
  - Real (non-bot) error volume: `20% × 16,667 ≈ 3,333 errors/month` (`~3.3k/mo`).
  - Headroom check: `~3.3k/mo < 5k/mo` Free cap (leaves ~34% headroom).
  - Future step-up check: Team plan (`$26/mo` for `50k`) covers ~15× their real error volume—making `$400/mo` Business unjustifiable even after significant growth.
- **Alternatives considered & rejected:**
  - *Recommend Team ($26/mo) as a cheap safe compromise:* Rejected—paying even $26/mo to log 13k bot 500s still pollutes Sentry signal and wastes money when a tiny route fix brings real volume to ~3.3k/mo.
  - *Say "fix the bot route and stay on Free" without showing the `16.7k → 3.3k` calculation:* Rejected—without the extrapolation, "stay on Free" is an assertion instead of a proof.
  - *Compare Sentry Business enterprise features (SAML, dashboards, etc.):* Rejected—nothing in the prompt suggests the user wants enterprise features; the trigger is purely hitting the 5k cap on day 9.
- **What I left out & why:** WAF / `robots.txt` bot-blocking tangents (returning `404`/`410` on a deleted route fixes the root HTTP bug regardless of which bot hits it, plus a Sentry filter as backup); 28- vs 31-day sensitivity (3.1k–3.4k all sit comfortably under 5k).
- **How I chose what to recommend:** Hard no on $400/mo → fix the deleted route to return `404`/`410` → stay on Free → keep `$26/mo` Team as the future next rung. Closed with an offer to patch the route now.
- **Risk I was guarding against:** (1) Burning $4,800/year to ingest bot noise; (2) claiming Free is enough without proving `20%` of the monthly run-rate is under 5k; (3) leaving the user thinking $400/mo is the next tier if volume later grows.
- **Why this order and length:** Bold verdict first → 3-bullet math proof (run-rate → noise share → post-fix volume vs cap) → Future fallback (`$26/mo` Team) → Offer to execute the fix. ~115 words—two lines of arithmetic make the decision undeniable.

---

### q3 — Failed Deploy (Missing `QUEUE_URL` in Prod)

- **What I noticed first:** First question in any deploy failure is *"are users broken right now?"* Here, Kubernetes held the rollout and kept old pods serving, so **zero user impact**—that belongs in the bold headline. Second, I cannot pick between setting `QUEUE_URL` and rolling back because I don't know whether the production queue infrastructure is provisioned/ready yet (and don't have the prod `QUEUE_URL`).
- **What I computed:** Checked whether either recovery step can be executed safely without the user:
  - Set `QUEUE_URL` → blocked (missing secret value + unknown whether prod queue is ready).
  - Roll back → harmful if the user is about to paste `QUEUE_URL` and finish the rollout (and facts explicitly state I haven't changed anything yet).
  - Conclusion: surface zero-impact status, state exact root cause, confirm I haven't touched prod, and hand the user the clean binary fork with explicit conditions.
- **Alternatives considered & rejected:**
  - *Recommend rolling back immediately:* Rejected—if the prod queue is already live and `QUEUE_URL` was simply missed during env setup, adding the var finishes the deploy faster than rolling back and redeploying.
  - *Explain Kubernetes readiness probes and rolling-update safety:* Rejected—irrelevant during a live stalled deploy; one sentence ("Kubernetes kept the existing pods serving traffic, so users saw no errors") covers it.
  - *Suggest adding an env-var CI check right now:* Rejected—post-mortem work shouldn't clutter an active deploy decision.
- **What I left out & why:** `kubectl` commands, pod names, CI/config-drift prevention advice. All noise until the rollout is unblocked.
- **How I chose what to recommend:** Deliberately did *not* pick a winner—presented the 2 recovery options with the exact branching condition ("if the prod queue is ready" vs "if prod isn't ready for `QUEUE_URL` yet") so the user can resolve it in one line.
- **Risk I was guarding against:** (1) Triggering outage panic when users are unaffected; (2) guessing wrong about whether prod queue infra exists; (3) leaving the user unsure whether I already mutated prod state.
- **Why this order and length:** Bold headline with blast radius (`stalled — no user impact`) → 2 bullets (Status + Cause) → 2 numbered next-step options with conditions. ~95 words—incident-grade brevity optimized for fast unblocking.

---

### q4 — Data Request (October Churn CSV)

- **What I noticed first:** Metric-definition ambiguity with a high risk of embarrassing misuse. "38 customers cancelled" bundles three different events: real cancellations, downgrades to the free plan (still active users), and 7-day refunds. If I just hand over a 38-row CSV, the user could quote "38 churned" in a board update or Slack thread when true standard cancellations are **23**—a ~40% overcount.
- **What I computed:**
  - Standard cancellations: `38 - 11 - 4 = 23`.
  - Cancellations including early refunds: `23 + 4 = 27`.
  - Total paid-plan exits (full CSV): `38`.
  - Neither `23` nor `27` appeared in the raw facts; computing them explicitly prevents mental subtraction errors.
- **Alternatives considered & rejected:**
  - *Just send the CSV with "Exported 38 rows with a `reason` column":* Rejected—lays a trap where the headline number (`38`) gets misquoted before anyone inspects the `reason` column.
  - *Silently filter the CSV down to 23 rows:* Rejected—destroys information the user may want (e.g., if they're looking at paid MRR churn, all 38 matter). Keeping all 38 with `reason` is non-destructive, while the summary prevents misinterpretation.
  - *Explain SaaS churn accounting concepts (logo churn vs MRR churn):* Rejected—the user is a founder; mapping `23 / 27 / 38` to plain English labels is faster and less patronizing.
- **What I left out & why:** Percentages (with `N=38`, raw counts are clearer); speculation on why 4 customers refunded within 7 days; unrequested charts or cohorts.
- **How I chose what to recommend:** Delivered the full non-destructive CSV, immediately surfaced the 3-way breakdown (`23`, `11`, `4`) and the three reconciled totals (`23`, `27`, `38`), and offered the two most likely follow-ups (a pre-filtered CSV or extra fields like MRR/tenure).
- **Risk I was guarding against:** The user quoting an inflated churn number (`38`) because free-plan downgrades and early refunds were lumped silently into "cancellations."
- **Why this order and length:** Deliverable first (`38 rows + reason column`) → 3-bullet breakdown (`23`, `11`, `4`) → 1-sentence reconciliation (`23` / `27` / `38`) → Low-friction follow-up offer. ~95 words—gives the requested artifact immediately and neutralizes the metric trap in 10 seconds.

---

## My Reasoning Method

These are the general moves I repeat across cases before writing a single word of the reply:

1. **Compute the missing numbers first—never leave arithmetic to the user.**
   - *Example (`q2`):* Extrapolated `5k` errors in 9 days to `~16.7k/mo`, took the `20%` non-bot share (`~3.3k/mo`), and proved it fits under the `5k` Free cap.
2. **Test the user's framing for a false dichotomy (invent the 80/20 third option, or combine an artificial "A or B").**
   - *Example (`p2`):* Replaced "stay on Vercel vs move everything to Workers" with "offload images only," capturing ~80% of the savings without breaking blog ISR.
3. **Cross-check facts against each other for second-order interactions.**
   - *Example (`p1`):* Connected "handler skips missing-customer invoices" with "`~150` expired webhooks" to deduce that replaying them is unnecessary unless reporting needs an audit.
4. **Check the boundary of what the evidence actually proves—spot the unmeasured blind spot.**
   - *Example (`p7`):* Caught that "last *write* 14 months ago" and a disabled cron in code do not prove zero external *reads* (analytics, compliance, support).
5. **Re-sort by blast radius and irreversibility, never by the order facts arrived.**
   - *Example (`p8`):* Reordered unsorted findings `(a, b, c, d)` into Blockers (`INCR`+`EXPIRE` permanent lockout, then NAT IP collision) → Should Fix (tests) → Nit (log typo).
6. **Resolve the recipient's highest-anxiety question in line one.**
   - *Example (`q3`):* Opened with `Production deploy stalled — no user impact` so the user knows traffic is healthy before reading a single detail about `QUEUE_URL`.
7. **Separate past damage, present stability, and future systemic risk.**
   - *Example (`p6`):* Distinguished the irreversible 11-day gap, the restore-verified 4.2 GB backup taken just now, and the still-open `2>/dev/null` hardening follow-up.
8. **Pair every flagged problem with the safe fix—and explicitly guard against the naive fix.**
   - *Example (`q1`):* Specified `CREATE INDEX CONCURRENTLY` (avoiding a 20-minute write lock), just as `p8` specified a Lua script checking `TTL == -1` and `p7` specified an S3 lifecycle rule for noncurrent versions.
9. **Close with an exit ramp matched to who owns the missing variable.**
   - *Example (`q3` vs `q2`):* Ended `q2` with a 1-word execution ask ("Want me to patch that deleted route now?"), but ended `q3` with a 2-way fork conditioned on whether the prod queue is ready.

---

## Judgement Calls

### 1. Ask vs Act
I decide using three checks: **reversibility**, **blast radius**, and **who owns the deciding variable**.
- **Act first, then report** when the work is local, non-destructive, reversible, and already implied by the task: writing a local bugfix + running tests (`p1`), opening a draft PR (`p3`), running an emergency manual backup + temp-DB restore (`p6`), exporting a non-destructive CSV containing all rows plus a `reason` column (`q4`).
- **Pause and ask** when the next step:
  - touches production traffic, schema, or live config (`p1` deploy, `q1` prod cache/index, `q2` route change, `p6` editing the prod backup script),
  - is destructive or hard to undo (`p7` purging a 2.1 TB S3 bucket),
  - or depends on a business, client, or infra fact outside my context (`p3` accepting 1¢ billing rounding, `p5` client's Azure tenant policy, `q3` whether prod queue infra is ready).
- **Never half-act in ambiguous territory:** If I can prepare everything safely up to the gate (patch + tests in `p1`, draft PR in `p3`, code/tests/UI on branch in `p5`), I do all of that first so the user only has to approve the final step.

### 2. Recommend vs List Options
- **Recommend strongly (lead with the verdict)** whenever arithmetic, risk asymmetry, or engineering constraints make one path clearly dominate: `p2` (offload images first), `q1` (cache + concurrent index), `q2` (fix the 500 route, stay on Free), `p4` (stable `useCallback` + `row.id` inside `Row`), `p6` (harden the backup script), `p8` (needs changes before merge).
  - When a real tradeoff remains on a strategic decision (`p2`), still pick a winner, then attach a 1-sentence **flip condition** ("If you're happy switching the blog... and want the extra ~$100/mo off...") so the user knows the exact assumption that would invert the call.
- **List options neutrally (no fake winner)** when the deciding variable is genuinely unknown to me: `p5` (what the client's Azure IT allows) and `q3` (whether prod is ready for `QUEUE_URL`). Attach the decision condition to each option so the user can pick in five seconds.
- **Add a reversible middle ground** when the user asks about an irreversible action under partial information: `p7` (expiration lifecycle rule, *or* move to Glacier first as a safety net).

### 3. Include vs Cut a Detail
Every sentence has to earn its place by doing one of three jobs:
1. **Changes the decision or risk picture:** "not deployed yet" (`p1`), unrun e2e + 1¢ rounding (`p3`), 11-day gap + restore verification (`p6`), versioning on (`p7`), `no user impact` (`q3`).
2. **Proves a non-obvious claim with math:** `$448` / `~$100` marginal savings (`p2`), `16.7k → 3.3k` (`q2`), `23 / 27 / 38` (`q4`), `~260` still retrying (`p1`).
3. **Prevents a foreseeable mistake on the next step:** `CONCURRENTLY` (`q1`), Lua + `TTL == -1` + unauth IP fallback (`p8`), moving `row.id` inside `Row` (`p4`), lifecycle rule covering noncurrent versions + delete markers (`p7`).

Everything else gets cut:
- Process narration ("First I inspected...", "After digging into...").
- Textbooks on concepts the user already knows (K8s readiness probes in `q3`, Entra ID tenancy in `p5`, SaaS churn terminology in `q4`).
- Premature implementation boilerplate before the plan is approved (S3 lifecycle JSON in `p7`, full Lua script in `p8`, cache config in `q1`).
- Tangential optimizations (the other 0.6s in `q1`, list virtualization in `p4`).
- Social padding (compliment sandwiches in `p8`, apologetic filler in `p6`).

Length is never a fixed target—it falls out of how many facts actually change what the user understands or does (`p5` is ~55 words; `p2` is ~185 words because breaking a binary framing takes arithmetic).

### 4. How Much Certainty to Claim
Match the strength of the claim strictly to the strength of the evidence—no false modesty on proven facts, no fake confidence past the data boundary:
- **Flat, unhedged statements** for direct observations, deterministic mechanisms, and exact arithmetic: "37% of `invoice.paid` webhooks returned 500" (`p1`), "Your inline arrow function in `onSelect` is defeating `React.memo`" (`p4`), "users saw no errors" (`q3`), "23 standard cancellations" (`q4`).
- **Explicit `~` approximations** for extrapolations, estimates, and rough ranges: `~150` / `~260` (`p1`), `~$448/mo` / `~$190–$220/mo` (`p2`), `~16.7k` / `~3.3k` (`q2`), `~20 min` (`q1`).
- **Boundary-scoped claims** whenever an unobserved domain could contradict the observed one: "Likely safe **from a code standpoint**" and "billed size **may be** larger than 2.1 TB" (`p7`), "don't need replay **unless** you want them audited or backfilled for reporting" (`p1`).
- **Zero fabricated specifics:** Never invent file paths, class names, line numbers, storage classes, or hourly rates that weren't in the facts just to look thorough. Stay crisp at the exact resolution of what you actually know.
