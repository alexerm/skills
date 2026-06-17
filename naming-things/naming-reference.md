# Naming Reference

Deep reference material for the naming-things skill. Load when you need worked examples, pattern libraries, or decision frameworks.

## Worked Example: Conceptual Spelunking

**Task:** Name a feature that auto-sorts files into folders by content type.

```
Core concept: "file sorting"
  ↑ UP (parent categories): organization, order, systems, structure, taxonomy
  ↓ DOWN (child concepts): sorting, filing, shelving, categorizing, triaging
  ↔ SIDEWAYS (siblings): curating, archiving, cataloging, indexing, routing

Metaphor layer — ask "who does this in the real world?"
  → Librarian, Archivist, Curator, Mail carrier, Switchboard operator
  → Nature: currents, tributaries, roots, migration patterns, homing
  → Infrastructure: routes, channels, rails, pipelines, circuits
  → Music: harmony, arrangement, composition

Candidates from this exploration:
  Currents, Routes, Rails, Triage, Catalog, Switchboard, Harmony,
  Channels, Roots, Homing, Compose, Arrange, Circuit, Flow, Drift
```

Filter through SCRATCH → Sentence test → SMILE → Neumeier scorecard.
"Channels" = Slack copycat (killed). "Flow" = too generic (killed). "Routes" = strong (experiential, industry-native). "Currents" = strong (evocative, natural metaphor).

## Strong vs. Weak Pairs

### Consumer Brands (Neumeier)

| Strong | Weak | Why |
|--------|------|-----|
| Starbucks | Coffee Bean & Tea Leaf | Mouthfeel, brevity, non-descriptive but feels right |
| Dreamworks | United Artists | Evocative vs generic descriptor |
| Citibank | First Bank | Distinctive vs "bank in a comic strip" |
| Progressive | GEICO | Self-explanatory vs acronym needing a gecko |
| Burt's Bees | Herbal Luxuries | Story + specificity vs bland category label |
| Crossfire | Achieva | Mouthfeel + imagery vs patronizing aspiration |

### SaaS Products

| Strong | Weak-ish | Why |
|--------|----------|-----|
| Notion | Coda | Both are real words, but "notion" = idea/possibility (expansive), "coda" = ending (limiting) |
| Linear | Monday | "Linear" = clean, direct, principled. "Monday" = a day everyone dislikes, hard to own in search |
| Figma | InVision | Invented-but-intuitive vs generic "in" prefix + abstract noun |
| Stripe | Square | Both strong, but "Stripe" has more mouthfeel — the consonant cluster (str-) creates energy |
| Loom | Vidyard | Evocative (weaving, creation) vs compound descriptor (video + yard?) |
| Vercel | Netlify | Invented-but-sharp vs -ify suffix follower |

### Feature Names

| Strong | Weak | Why |
|--------|------|-----|
| Spotlight | Smart Search | Evocative (drama, focus) vs adjective + noun |
| AirDrop | Wireless File Transfer | Experiential (effortless, invisible) vs functional description |
| Autopilot | Watch Folders | Active + trusted vs passive + generic |
| Time Machine | System Backup | Evocative (travel, recovery) vs technical label |
| Handoff | Device Sync | Experiential (physical gesture) vs functional |
| Stage Manager | Window Tiling | Evocative (theater, direction) vs functional |

## Pricing Tier Patterns

### Real Examples (with analysis)

| Company | Tiers | Analysis |
|---------|-------|----------|
| Notion | Free / Plus / Business / Enterprise | Generic. "Plus" is the weakest tier name in SaaS — says nothing about what you get. |
| Linear | Free / Standard / Plus / Enterprise | Slightly better — "Standard" implies a baseline. Still generic. |
| Vercel | Hobby / Pro / Enterprise | "Hobby" is great — signals identity (this is for side projects), makes "Pro" feel like graduation. |
| Figma | Starter / Professional / Organization / Enterprise | Functional but clear. "Organization" as a tier name is clever — it's who you ARE. |
| Basecamp | Free / Pro ($299 flat) | Radical simplicity. Two tiers, one price. The NAMING isn't special but the structure is. |

### Tier System Principles

- **The anchor tier** is the one most users land on (usually mid-tier). Give it the strongest name.
- **2 tiers** (Free/Paid): Name the paid tier — it IS the product. "Free" is just the door.
- **3 tiers**: Must tell an ascending story. Read them aloud as a sequence — do they build?
- **4+ tiers**: The middle tiers blur. Consider whether you actually need 4 names or can use a 3-name system with an add-on.

### Patterns by Strategy

| Strategy | Example | Best for |
|----------|---------|----------|
| Metaphor progression | Tidy → Fluent → Sovereign | Products where mastery IS the value prop |
| Role/identity | Maker → Studio → Company | Products where the user's ROLE determines the tier |
| Capability arc | Starter → Growth → Scale | Products positioned around business growth |
| Aspiration | Hobby → Pro → Enterprise | Products where upgrading = professional seriousness |

## Developer Product Naming

### Domain Strategy

Developer names need a URL. Plan for it:
- `[name].dev` — premium, clear signal
- `[name].io` — standard for dev tools
- `get[name].com` — when .com is taken
- `use[name].com` — alternative
- `[name]hq.com` — corporate-feeling fallback
- `try[name].com` — marketing landing page

**Filter early**: If no reasonable domain variant exists, the name has a protectability problem.

### Package Name Check

Before finalizing, verify:
- `npm install [name]` — is it taken?
- `pip install [name]` — is it taken?
- `import [name]` — is it a reserved word in any major language?
- Does it work as a function: `[name].classify(doc)`, `[name](file)`?

### B2D vs B2B API Naming

- **B2D** (sold to developers): Name for the developer. Short, verb-y, composable. Parse, Render, Deploy.
- **B2B API** (sold to businesses who employ developers): Name for the buyer. Can be slightly longer, more evocative. Twilio, Plaid, Segment.

## Trade-Off Decision Framework

Every name has weaknesses. The question isn't "which name is perfect" — it's "which weakness can I live with?"

**Heuristic: Optimize for the constraint hardest to change later.**

| Constraint | Changeability | Implication |
|-----------|---------------|-------------|
| Legal protectability | Very hard (lawsuits, trademark conflicts) | If two names are close, pick the more protectable one |
| Meaning in other languages | Hard (can't change culture) | Check top 5 markets before committing |
| Searchability / SEO | Medium (takes 6-12 months to build) | A unique word (Figma) is better than a common word (Linear) for search |
| Recognizability | Easy (marketing spend solves this) | Don't over-index on "people won't understand it" — that's solvable |
| Visual identity | Easy (design solves this) | A "plain" word with great visual design > a "fancy" word with bad design |

### Common Trade-Offs

| Trade-Off | When to go left | When to go right |
|-----------|----------------|-----------------|
| **Ownable ← → Recognizable** | Small marketing budget, need to win in search | Large audience, need instant comprehension |
| **Evocative ← → Discoverable** | Brand-building, premium positioning | Utility product, users need to find it in menus |
| **Brief ← → Meaningful** | Developer tools, frequent use, needs to be typed | Infrequent use, needs to communicate on first encounter |
| **Novel ← → Borrowed** | Long-term brand building, unique positioning | Speed to market, leveraging existing mental models |
| **Global ← → Local** | International product from day one | Single-market product with no expansion plans |

## The Phonetics of Mouthfeel

Why some names "feel" better to say:

- **Plosive consonants** (b, d, g, k, p, t) create energy and punch: Stripe, Slack, Dropbox, Figma
- **Fricatives** (f, s, sh, v, z) create smoothness: Vercel, Zoom, Shopify
- **Consonant clusters at the start** (str-, sl-, sp-, cr-) signal sharpness: Stripe, Slack, Spark, Craft
- **Two syllables with stress on the first** is the most natural English pattern: Notion, Linear, Loom, Figma, Stripe
- **Avoid**: Sibilant-heavy names that hiss (Sassiness), names ending in weak vowels (Achieva), names with ambiguous stress (is it re-CORD or RE-cord?)

**Quick test**: Say the name out loud 5 times fast. If your mouth enjoys it, it has mouthfeel. If you stumble or feel awkward, it doesn't.

## International / Cultural Checks

Before finalizing a name for any product with international users:

| Language | Common traps |
|----------|-------------|
| German | "Gift" = poison, "Mist" = manure, "Art" = type/kind |
| French | "Bite" = penis (slang), "Sale" = dirty |
| Spanish | "Tuna" = prickly pear, "Burro" = donkey |
| Japanese | "Shi" = death, "Ku" = suffering |
| Chinese | Check tonal meanings — same syllable, different tone = different meaning |
| Portuguese | "Pinto" = slang for penis in Brazilian Portuguese |

**Minimum check**: Google "[name] meaning in [language]" for your top 5 markets.

### Deep Linguistic Screening

For company/product names, go beyond the trap table. For each finalist, check all of these:

**Pronunciation audit** — Does the name sound the same in each market?
- English: say it aloud. Record the pronunciation.
- Ask: "How would a Spanish/German/French/Japanese speaker read this word?" The letter combinations that seem obvious in English may produce completely different sounds elsewhere. ("Vercel" sounds different in French vs English — Lexicon tested with 5 linguists.)
- Consonant clusters (str-, pr-, kr-) that work in English may be unpronounceable in Japanese or Mandarin.

**Connotation check** — Does the name accidentally mean something?
- Search "[name] meaning in [language]" AND "[name] slang [language]" for top 5 markets
- Check Urban Dictionary for English slang meanings
- Check if the name is a common surname in any major market (awkward for a brand)
- Check if it sounds like a word in another language when spoken aloud (phonetic false friends, not just spelling)

**Cultural taboo check** — Does the name touch anything sensitive?
- Religious terms or sacred words in any culture
- Political associations (party names, movement slogans)
- Historical references that may be negative in specific countries
- Numbers or colors that carry bad luck in certain cultures (4 in China/Japan, white for mourning in some Asian cultures)

**Slang velocity check** — Is this word currently being adopted as slang?
- Search TikTok and Twitter/X for the word — if it's becoming slang with a specific meaning, that meaning will overtake yours
- "Slay," "fire," "mid," "sigma" — all were neutral words that got hijacked by slang. A brand named "Mid" in 2020 would be dead by 2023.

## Persona Focus Groups (AI-Simulated Consumer Testing)

Professional agencies run focus groups with real humans. You can simulate this with AI personas to get directional signal before investing in real research. This won't replace human testing but catches obvious problems and reveals which names resonate.

### How to Run a Persona Focus Group

**Step 1: Define 3-5 personas from your target audience.** Be specific — not "small business owner" but a concrete person:

```
Persona: Maria, 42
- Runs a 15-person construction company in Texas
- Handles admin herself, no IT person
- Frustrated by paperwork but skeptical of "AI" claims
- Tech she uses: QuickBooks, Excel, iPhone, texts mostly
- Words she'd use: "hassle," "buried in paperwork," "just need it to work"
```

**Step 2: For each persona, set up a conversation** with this system prompt:

```
You are [persona description]. You're being shown potential names for
[product/service description]. React naturally — first impression,
what it makes you think of, whether you'd trust a company with this name,
whether you'd remember it tomorrow. Be honest and specific. Don't be
polite — if it sounds stupid, say so.
```

**Step 3: Test each finalist name.** For each name, ask:
1. "What's your first reaction when you hear the name [X]?"
2. "What do you think a company called [X] does?"
3. "Would you feel comfortable telling a colleague 'We hired [X]'?"
4. "If you saw [X] and [Competitor] side by side, which sounds more trustworthy?"
5. "Will you remember this name tomorrow morning?"

**Step 4: Look for patterns across personas.**
- If 3/5 personas misunderstand what the company does → name fails clarity
- If 2/5 personas say "sounds scammy" or "wouldn't trust it" → name fails trust
- If 4/5 personas say "I'd forget that by lunch" → name fails memorability
- If a persona says "oh that's clever" unprompted → strong signal

**What this catches that frameworks miss:**
- "Iron Relay" → Maria: "Sounds like an electrical supply company. I wouldn't call them about my invoices."
- "Already" → Maria: "Already what? ...Oh. Already done? Ha, I like that. Yeah I'd remember that."

**Limitations:** AI personas will be more articulate and less emotionally reactive than real humans. They won't give you the awkward silence, the confused squint, or the genuine laugh. Use this for directional signal, then validate with real people if the stakes are high.

## The "Why This Name" Story

Every great name has an origin story that deepens appreciation when told. Craft this AFTER choosing the name — it's marketing, not naming.

### Structure

1. **The problem** (1-2 sentences): What naming challenge did you face?
2. **The insight** (1-2 sentences): What reframe or discovery led to the name?
3. **The meaning** (2-3 sentences): What does the name mean, and what layers does it have?
4. **The proof** (1 sentence): How does the name work in practice?

### Example: Already (AI Automation Agency)

> We spent weeks searching for the right name. Every word that described what we do — automate, delegate, operate — was either taken or sounded like a robot factory. Then we stopped asking what we do and asked what our clients say when it's working. The answer was always the same: "It's already done." Already isn't what we do. It's what you feel. And every time a client describes the result, they accidentally say our name.

### Example: Stripe (Payments)

> The founders considered names like PayDemon and PayForge. They set a deadline: if nothing better by December 20th, they'd go with Stripe. Nothing better came. Later they realized Apple did the same thing — set a deadline and stuck with the default. Sometimes the name that's already in front of you is the one.

### When to Use the Story
- **Press/PR:** Journalists always ask "why the name?" Have the answer ready.
- **About page:** The naming story humanizes the brand.
- **Pitch decks:** A 30-second naming story builds memorability.
- **Internal culture:** The team should know why they work at [name], not just what [name] does.

### Anti-patterns in Name Stories
- Don't fabricate etymology. If it's a coined word, say so — "we invented it because..."
- Don't over-explain. If the name needs a paragraph to justify, it might be the wrong name.
- Don't apologize. "We know it's unusual, but..." — own it or change it.

## The Matrix Method (for Company/Product Naming)

When real words and obvious coinages are exhausted — which they will be for company naming in 2026 — use the Lexicon-style prefix × suffix matrix approach. This is how Vercel, Pentium, Swiffer, Sonos, and BlackBerry were named.

### The Process

**Step 1: Define the sound profile.** Before generating anything, decide what the name should SOUND like:
- Should it sound fast? (use v, z, s, l — like Vercel, Dasani)
- Precise? (use t, k, p — like Pentium)
- Reliable? (use n, m, r — like Sonos, Navan)
- Bold? (use b, d, hard g — like BlackBerry)

**Step 2: Build component lists.** Create two lists:
- **Prefixes** (40-60): syllables that communicate your positioning. Draw from Latin, Greek, Sanskrit roots, plus English word fragments. Example for "speed + precision": ver-, vel-, pro-, cal-, tru-, pra-, dri-, ren-, bri-, tal-
- **Suffixes** (80-100): endings that create the right feel. Example for "technology + reliability": -el, -ix, -on, -ra, -va, -en, -os, -ex, -al, -um, -is

**Step 3: Combine and listen.** Cross prefixes × suffixes. This produces hundreds of combinations. Read them aloud. Most will sound wrong — that's expected. Pull the 50-60 that have energy.

**Step 4: Repeat 3 times.** Each round with different prefix/suffix lists or different sound targets. Over 2-3 rounds you'll generate 150-200 candidates worth screening.

**Step 5: Namespace check the survivors.** Google + domain + trademark. The coined approach has a MUCH higher survival rate than real words — expect 10-20% to survive vs <1% for real words.

### Worked Example

**DO NOT reuse names from this example.** This demonstrates the METHOD, not the output. Every naming project must generate its own candidates.

Brief: "Developer deployment platform — should feel fast and precise"
- Sound profile: fast (v, z, s, l), precise (t, k, p)
- Prefixes: ver-, vel-, dri-, cal-, tru-, ren-, bri-
- Suffixes: -el, -ix, -on, -en, -ex, -al

Process: 7 prefixes × 6 suffixes = 42 combinations → read aloud → 8 with energy → Google check → 3 survivors → Neumeier scorecard → 1 finalist.

The method produces unique results every time because the prefix/suffix lists are derived from each project's specific sound profile and positioning. If you're reusing someone else's output, you're not using the method.

### Why This Works When Everything Else Fails

Real words are a finite namespace. Modified real words (Canvas→Canva) are nearly exhausted too. But prefix × suffix combinations are combinatorially vast — 50 prefixes × 100 suffixes = 5,000 candidates per sound profile. Even with a 99% kill rate, that's 50 survivors.

The key insight from Lexicon (David Placek): **"Invented names actually take LESS money to build into brands than existing words. They signal 'new and innovative' better. They generate more attention because they are unexpected."**

## The Naming Brief (for formal naming projects)

When the naming project is large enough to warrant a brief (new product, company rename, major feature):

1. **Goal**: What are we naming and why now?
2. **Positioning**: How should this be perceived in the market? (1-2 sentences)
3. **Audience**: Who are the primary users? What words do they use?
4. **Competitors**: What are the competing names in this space? (to avoid and to contrast)
5. **Brand personality**: 5 adjectives that describe the desired tone
6. **Architecture**: How does this name relate to other names in our system?
7. **Constraints**: Domain needs, trademark concerns, character limits, localization requirements
8. **Style likes**: 5 names you admire and why
9. **Style dislikes**: 5 names you dislike and why
10. **Acid test**: Complete the sentence: "I use ___ to ___."
