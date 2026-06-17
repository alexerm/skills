# Company & Product Naming Guide

Company naming is the hardest naming task. Every common word is taken. Expect 1,000+ candidates across multiple rounds and reframes. The kill rate is 99.9%. Tell the user upfront this will take multiple rounds.

**You cannot solve company naming alone.** AI generation converges — the same methods produce the same candidates every time (the client's mouth method always lands on "Already" for automation products, the matrix method always produces similar Latin-rooted coinages). You NEED human input to break out of convergence. After each round, present what you have AND ask the user to push you in a new direction: "What feels wrong about these? What domain haven't I tried? What would you NEVER name a company?" The human's job is to break your patterns. Your job is to be disciplined about checking what they suggest.

## Before You Start: Constraints That Change Everything

Ask these BEFORE generating a single name:

1. **Domain budget**: "<$100" (must be registrable) vs "$1K-$50K" (can acquire parked domains) vs "no limit" — this determines whether you can use real words at all.
2. **Target TLD**: .com only? .ai acceptable? .io? Other? In 2026, .ai is legitimate and prestigious for AI products.
3. **Target markets**: Which countries/languages must the name work in? Check Google from EACH locale, not just English US.
4. **Suffix preferences**: Ask what endings FEEL right vs cheap. Some users hate -o endings, some hate -ly. Get this early.

**If the budget is <$100, skip directly to the Invented Words section.** Real English words, cultural borrowings, and common Latin/Greek roots are ALL taken as .com and most as .ai. You will waste rounds discovering this. Start with `[root]+[suffix]` invented words.

## Round 0: Burn Through the Obvious (15 minutes max)

Your first instinct will be common English words related to the product's function: Sorted, Tidy, Filed, Stacked, Clerq, Sift. **These are always taken.** Every agent generates them. Every founder has already Googled them. Don't fight this instinct — burn through it fast. Write 20 obvious candidates, batch-check their domains and Google, confirm they're all taken, then move on. Round 0 is throat-clearing, not naming. The real work starts after.

## Primary Generation Method: The Client's Mouth

Imagine the client has been using your product/service for 6 months. A friend asks "how's it going?" What does the client SAY? Write out 5-10 of these client sentences. The name candidates are hiding INSIDE those sentences — words the client naturally uses when describing the outcome.

**Why this works when other methods fail:** Every other method generates from the namer's vocabulary (thesaurus, Latin roots, nature metaphors). This generates from the customer's vocabulary — a completely different word pool that is inherently more unique and more resonant.

## Secondary: The DTC/Consumer Method

Generate from sound, provocation, or absurdity — not meaning:

- **Oxymoron/contradiction**: Liquid Death (water), Impossible (burger). Two words that shouldn't go together.
- **The sound of the experience**: Chomps (eating), Poppi (fizzing). What does using your product SOUND like?
- **Deliberate imperfection**: Phlur (flower misspelled), Vytal (vital misspelled). Breaking spelling rules signals rebellion and is more likely to have available domains.
- **Cultural borrowing with soul**: Mejuri (Arabic "jewel"), Grüns (German "greens" with umlaut). Not Latin/Greek (exhausted) — living languages.
- **Squished sounds**: Owala (sounds like "oh water"), Feastables (feast + edibles). Say the experience fast.
- **Anti-category provocation**: Name it the OPPOSITE of what the category expects.
- **The secret invitation**: Death & Co, Please Don't Tell, Employees Only. The name creates complicity — you're being let in on something.

**When to use:** When every professional-sounding name is taken. When the brand is bold, founder-led, or consumer-facing. Not for enterprise B2B unless deliberately subversive.

## Invented Words (PRIMARY method when budget <$5K)

**In 2026, this is where you START for budget-constrained naming.** Real words, cultural borrowings, Latin roots, and lightly coined words (Canva, Figma) are all taken. Every one. Don't waste rounds proving this — go straight to invention.

**The [root]+[suffix] pattern:** Take 2-3 letter roots from concept words (ren- from rename, fil- from file, doc- from document, ord- from order, shel- from shelve) and combine with brandable suffixes (-va, -ra, -ri, -ix, -ex, -na). This produces words that don't exist in any language, so there's nothing to collide with.

**The workflow:**
1. Ask user which concept roots resonate (naming? filing? organizing? sorting?)
2. Ask user which suffix endings feel premium vs cheap (test: -va, -ri, -ra, -ix, -o, -ex, -na, -al)
3. Generate 30-50 combinations
4. Batch DNS check ALL of them in one command (see Namespace Check section)
5. Only score/present the DNS survivors
6. User picks favorites → Google check those few → done

**Why this works:** 30 roots × 10 suffixes = 300 candidates. Even with 90% sounding wrong, that's 30 candidates to DNS check. With ~60% available (invented words have high availability), you get ~18 registrable options. That's more than enough to find one the user loves.

**Sound rules:**
- Endings in -va, -ra feel warm/Scandinavian (Canva, Strava)
- Endings in -ix, -ex feel tech/precise (Linux, Vercel)
- Endings in -ri, -na feel clean/modern
- Endings in -o can feel cheap to some users — ASK before generating
- 2 syllables with stress on first = most natural English pattern
- Starting with concept root (fil-, ren-, doc-) creates subliminal association

## Other Generation Methods

When invented words haven't produced a smile, or when budget allows acquiring domains:

- **Lightly coined**: Drop a letter (Canvas→Canva), swap ending (Figure→Figma), compress (Velocity→Vercel). Nearly exhausted in 2026 but worth a quick pass.
- **Matrix method**: Formal prefix × suffix matrix. See `naming-reference.md` > The Matrix Method. Same principle as invented words above but more systematic.
- **Uncommon pair**: Two real words unique together — [Quality] + [Mechanism]. Neither ownable alone, the pair is.
- **Untouched pool**: Word classes nobody uses — past participles, conversational phrases, non-Latin/Greek languages. **Critical filter: the word must stand alone as a declaration.** "Merely" is available because it's weak. If the word needs another word, it's a modifier, not a name.

## The Reframing Loop

When a round produces nothing that makes you smile, don't generate more from the same frame. Change the question:

| Frame | Question | Example output |
|-------|----------|----------------|
| Function | "What does it do?" | AutoSort, Delegate |
| Metaphor | "What is it like?" | Torque, Lever |
| Audience | "What words do they use?" | Blueprint, Jobsite |
| Material | "What's it built from?" | (matrix method — unique per project) |
| Outcome | "What does the client feel after?" | Already, Handled |
| Conversation | "What dialogue does the name create?" | "Already?" "Exactly." |

Most people stop at Function or Metaphor. The taste-level names live in Outcome and Conversation.

## Namespace Check (BEFORE Everything Else)

For company names, run this FIRST — before scoring, before falling in love:

### Step 1: DNS Check (the ONLY reliable availability test)

**Google search does NOT tell you if a domain is available.** Parked domains, squatted domains, and small international companies don't show up in search results. You MUST use DNS lookups:

```bash
# Batch check — run this for every candidate
for domain in candidate1.ai candidate2.ai candidate3.ai; do
  result=$(dig +short "$domain" 2>/dev/null)
  ns=$(dig +short NS "$domain" 2>/dev/null)
  if [ -z "$result" ] && [ -z "$ns" ]; then
    echo "LIKELY AVAILABLE: $domain"
  elif [ -z "$result" ]; then
    echo "REGISTERED (no site): $domain"
  else
    echo "TAKEN: $domain"
  fi
done
```

- **No A record AND no NS record** = likely unregistered (available for ~$10-80)
- **NS records but no A record** = registered but parked (squatter, will cost $$$)
- **Has A record** = active website (taken)

**Generate 30-50 candidates, then batch DNS check ALL of them in one command.** This is 100x faster than Googling one at a time. Only score/present the survivors.

### Step 2: Google Check (multi-locale)

For DNS survivors only, THEN Google — but from EVERY target market:

- Search the name from US Google AND German/European Google (different results!)
- Search `"[name]"` in quotes for exact matches
- Search `[name] software` and `[name] app` for competing products

**Critical: English-language Google misses European companies.** A German industrial conglomerate, a Dutch AI startup, a Swedish mortgage company — none of these show up in English US search results. If your product serves European markets, you MUST check from European locales.

### Step 3: Standard Checks

- **Domain strategy** (tiered — not binary):
  - Tier 1: Exact .com available (rare — almost never in 2026)
  - Tier 2: .ai/.dev/.io registrable (<$100)
  - Tier 3: .com acquirable via broker ($2K-$500K)
  - Tier 4: Launch on get[name].com, acquire later
- **Language check**: Common word in non-English languages? ("Gift" = poison in German)
- **Typeability test**: Can target users type and pronounce it without hesitation?

## Endurance Checks (MANDATORY Before Presenting)

These kill names that pass every framework but won't survive real use:

- **The 10-year test**: Would the founder still want to say this at their thousandth conference? Costume vs identity: if it feels like a costume after 3 years, kill it.
- **The repeat client test**: Does the name work on the 5th engagement? "We hired Debut again" contradicts. "We use Already for everything" strengthens.
- **The novelty decay test**: Is the charm based on a pun or reference? That charm has a half-life. Names whose charm comes from transparency don't decay.
- **The boring Tuesday test**: You're tired, emailing a prospect. "Hi, I'm [name] from ___." Does it feel right or like you're performing?

## Kill Discipline

**Kill means kill.** Once a name fails any filter, remove it permanently. Do not carry it forward as a "runner-up."

**Signs you're anchoring:**
- "The .com is taken but .agency works..." (negotiating with reality)
- "It has a collision but in a different industry..." (Google doesn't care)
- "It's hard to spell but once people learn it..." (they won't)
- Recommending the same name after flagging its problems in the previous round

## The Taste Test

Frameworks get you 70%. These find the remaining 30%:

1. **Conversation loop**: Does saying the name invite a question that sells the company?
2. **Client's feeling, not your function**: Lives in the customer's emotional vocabulary, not yours.
3. **Punchline**: A moment of delight or surprise that makes the name stick.
4. **Zero explanation, rewards curiosity**: Accessible on surface, richer with thought.
5. **Lives in the outcome conversation**: Clients accidentally say the brand name when describing results.
6. **Effortless to say**: The dinner party test — interesting without performing.

**The meta-signal: smile before analysis.** If your first reaction is to evaluate it, it's not the one. If your first reaction is a smile, then "...yeah" — it is.

## Patterns That Work in 2026

Classic case studies (Toyota, Sony) are irrelevant — different era, different constraints. These patterns come from the last 5 years:

- **What people already call it**: "The Met" was already what everyone said. Before inventing, ask if the name already exists informally.
- **The oxymoron**: Liquid Death, Butterfly Cannon. Contradiction demands attention.
- **Live with it**: Write finalists somewhere visible, cross out ones that stop feeling right over 48-72 hours. Time is a filter no framework can replace.

## Anti-Patterns Specific to Company Naming

| Pattern | Example | Why |
|---------|---------|-----|
| AI-generic evocative | Forge, Keystone, Beacon, Nexus, Apex, Catalyst, Pinnacle | Signals "an AI named this" |
| Accidental negative frame | Halfwork ("half-assed"), Thin Team ("losing weight") | First thought is the negative read |
| Naming for internal ambition | Meta, X, Pearl Milling Company | Named for company's vision, not user's reality |

## After the Name

- **Deep linguistic screening**: pronunciation, connotation, cultural taboos, slang velocity. See `naming-reference.md`.
- **Persona focus groups**: 3-5 AI personas from your target audience, interview about each finalist. See `naming-reference.md`.
- **"Why This Name" story**: problem → insight → meaning → proof. See `naming-reference.md`.
