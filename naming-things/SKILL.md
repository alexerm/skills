---
name: naming-things
description: Use when naming anything — features, products, campaigns, content series, pricing tiers, audience segments, internal projects, integrations, tools. Triggers on "name this", "what should we call", "naming ideas", or any task that requires choosing a name for something non-code.
---

# Naming Things

A name frames how people think about the thing. Your instinct will be to describe it. Resist — descriptive names feel safe but are almost always the wrong choice.

## Difficulty & Expectations

| Task | Difficulty | Candidates needed |
|------|-----------|-------------------|
| Internal codename / Campaign | Easy | 15-30 |
| Content series / Audience segment | Medium | 15-30 |
| Feature / Pricing tiers | Medium-Hard | 30-50 |
| API product / Developer tool | Hard | 50-100 |
| **Company / Product** | **Very Hard** | **1,000+ across rounds. MUST load `company-naming.md`** |

**HARD GATE: For company/product naming, you MUST read `company-naming.md` before generating a single name.** The base process in this file is insufficient for company naming — it will produce common English words that are all taken, skip endurance checks, and waste rounds. The company guide has the methods, filters, and discipline that this file does not.

## The Naming Spectrum

```
FUNCTIONAL ──→ EXPERIENTIAL ──→ EVOCATIVE ──→ INVENTED
"AutoSort"     "Finder"          "Slack"       "Figma"
"FileDrop"     "Spotlight"       "Notion"      "Vercel"
```

**Default to evocative.** Go functional only for UI labels, form fields, or contexts where users must find it without learning.

## Process

### 1. Frame Before You Name

- **Map existing names.** What pattern exists? Follow it or break it deliberately.
- **Positioning**: How should it *feel*?
- **Audience**: What words live in their world?
- **Architecture**: Masterbrand (Google Maps), Endorsed (Courtyard by Marriott), or Individual (Tide/Pampers)?
- **Markets**: What languages must the name work in?

### 2. Generate

Use multiple approaches:
- **Conceptual spelunking**: Core concept → parent categories → child concepts → sibling terms → metaphors from unrelated domains
- **Thesaurus chains**: 3-4 levels deep to unexpected connections
- **Domain borrowing**: What would this be called in nature? Architecture? Music?
- **Real words in new context**: Stripe, Notion, Linear, Loom
- **Lightly coined**: Canvas→Canva, Figure→Figma, Velocity→Vercel

For company names, see `company-naming.md` for additional methods: client's mouth, DTC/consumer, matrix method, reframing loops.

### 3. Filter

Run in order — each stage eliminates before the next:

**Stage 1: SCRATCH kill filter** — Kill any name that is: **S**pelling challenged, **C**opycat, **R**estrictive, **A**nnoying, **T**ame, **C**urse of Knowledge, **H**ard to pronounce.

**Stage 2: Sentence test** — "I set up ___." "Have you tried ___?" Natural in speech?

**Stage 3: SMILE quality check** — **S**uggestive, **M**eaningful, **I**magery, **L**egs, **E**motional.

**Stage 4: Neumeier scorecard** (finalists) — Strong/Adequate/Weak on: Differentiated, Brief (≤4 syllables), Appropriate, Easy to spell, Mouthfeel, Has legs, Protectable.

For company names, add Stage 0 (namespace check FIRST) and Stage 5 (endurance checks). See `company-naming.md`.

### 4. Present Finalists (3-5)

- Name + spectrum category
- Neumeier scorecard
- Sentence showing natural use
- What legs it has
- **The trade-off** — every name has a weakness, name it explicitly
- **Domain status** (for company/product names)

Only present names that passed ALL filter stages. **For company/product names: you MUST have actually run namespace checks before presenting. "Worth checking" is not a check — it's a deferral. Do the check or don't present the name.**

**Domain verification order (mandatory for company/product names):**
1. **DNS lookup FIRST** — `dig +short domain.tld` — no DNS = likely registrable. Batch-check 30+ candidates in one bash command.
2. **Google check SECOND** — only for DNS survivors. Search from EVERY target market locale (English Google misses European companies).
3. **Never use Google search alone** — parked domains, squatted domains, and small international companies don't appear in search results. DNS is the only reliable availability signal.

## Context-Specific Rules

| Context | Key rule |
|---------|----------|
| **Feature** | Balance evocative with discoverable. Supporting copy: "Currents — automatic file routing" |
| **Company/Product** | Load `company-naming.md`. Namespace check FIRST. Multiple rounds required. |
| **Campaign** | Temporary — be bold. Pain-point or challenge framing. |
| **Content series** | "The [Noun] [Noun]" pattern has legs. Each edition adds to the frame. |
| **Pricing tiers** | A SYSTEM, not 3 names. Ascending story. Test: "You're on [T1] — upgrade to [T2]" |
| **Developer/API** | 1-2 syllables, works in `import X` and CLI. Check domain AND npm/pip. |
| **Internal codename** | Metaphor from a craft. Sub-component potential. |
| **Audience segment** | Descriptive internally, evocative externally. |

## Anti-Patterns — Kill on Sight

| Pattern | Example | Why |
|---------|---------|-----|
| Adjective + Noun | SmartFiles, AutoDocs | Generic, zero differentiation |
| Copycat | "Smart Folders" (Apple's) | Borrows equity you don't own |
| Portmanteau cringe | Docuflow, Filematic | Forced cleverness = desperation |
| Descriptive for ownable slot | "Auto-Sort" | Wastes brand equity opportunity |
| -ly/-ify suffix | Sortify, Renameably | One winner per generation |
| i-/e- prefix | iDocs, eFile | Dated 2005 |
| AI-generic evocative | Forge, Keystone, Beacon, Nexus, Catalyst, Pinnacle | Signals "an AI named this" |
| Accidental negative frame | Halfwork, Thin Team, Idle Hands | First thought is the negative read |
| Naming for internal ambition | Meta, X, Pearl Milling Company | Company's vision ≠ user's reality |

## Renaming Existing Things

Only rename when: SCRATCH violation, actively misleads users, or blocks positioning. <10% adoption = rename freely. >50% = full migration (soft introduce → parallel → retire over 9 weeks). Consider SEO impact and localization cost first.

## Framing Power

Your competitor calls it "document management" — call yours "document autopilot" = new frame. **To find your frame:** "What category do I want people to put this in?"

## Deep Reference

- `company-naming.md` — Full company/product naming process: generation methods, reframing, namespace strategy, endurance checks, kill discipline, taste tests, 2026 patterns
- `naming-reference.md` — Worked examples, strong/weak pairs, pricing tiers, dev products, trade-offs, phonetics, linguistic screening, persona testing, name stories

## Sources

Neumeier (*Zag*), Igor Naming Guide, Watkins (*Hello, My Name Is Awesome*), Meyerson (*Brand Naming*), Lakoff (*Don't Think of an Elephant*), Altman (*Don't Call It That*), Lexicon/David Placek (Lenny's Newsletter), Wolff Olins case studies, 100+ SaaS name analysis, DTC brand analysis (Liquid Death, Poppi, Chomps), German startup register data (2026).
