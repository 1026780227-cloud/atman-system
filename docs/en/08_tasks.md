# 08 · Open Task Board

> **This page is for people who want to do something but don't know where to start.**
> Every entry spells out: what skill it takes, roughly how long, what to deliver, how it's judged.
> **How to claim: open an issue with the title `[claim] task ID`.**

---

## Tier A · Finishable in one night (best first step)

### T-01 Paper prototype (highest priority)

- **What it takes**: 8 plugin cards, 6 event cards, 1 axis ruler (print and play)
- **How long**: one afternoon
- **Deliverable**: a printable PDF/A4 sheet plus **one complete match log** (with κ, tolerance and inventory for every round)
- **Pass criteria**: play ten games, **the win rate of the efficiency line and of the resilience line each land between 4 and 6**.
- **Why anyone would want to**: it is the only thing that can test whether "the core proposition holds". If a zero-tolerance build wins by round 6 on paper, the whole setting is fake at the mechanics level.
- ⚠ **If this step fails, do not build the digital version.**

### T-02 Loadout-code parser

- **What it takes**: a single-page HTML, no backend, paste base64(JSON), validate it and render it as a card
- **How long**: two or three hours
- **Pass criteria**: validates the version number, warns on "slot over limit", one-click copy
- **Why**: the loadout code is this project's only "social currency". Without it, discussion scatters across chat logs.

### T-03 Glossary cross-reference (anti-misreading)

- **What it takes**: one table — this system's term ⇄ common misreading ⇄ the nearest thing in other works
- **How long**: two hours
- **Pass criteria**: at least 20 entries, each one stating "**what it is not**"
- **Why**: once this is public, the first arrivals aren't developers, they're people who read it as "qi / karma". This table is the first flood wall.

---

## Tier B · Within a week (needs some craft)

### T-04 Number sandbox (Excel/CSV)

- **What it takes**: turn the formulas in [`05`](05_mechanics.md) §4 into a table with adjustable parameters
- **Deliverable**: one sheet plus one conclusion: "which three parameters most affect the win rate of the two lines"
- **Pass criteria**: changing a parameter shows the win-rate change immediately, with no recomputation

### T-05 Structural diagrams (vector)

- **What it takes**: production-line arrow diagram, κ↔tolerance axis diagram, three-layer Interface diagram (SVG)
- **Pass criteria**: monochrome printable, still readable when shrunk to 400px wide
- **Why**: spreading depends on images, not text. The README currently has not a single image; that is the biggest gap.

### T-06 Ten-minute short-film script (only three parts)

- **What it takes**: only M1 (production line), M7 (protocol stack) and M9 (organizational anchoring) are allowed, and **no explanatory monologue whatsoever**
- **Pass criteria**: after watching, the audience can say for themselves "he backed off because the cost had been reckoned out", without any character saying it

---

## Tier C · The kind that's actually worth money

### T-07 Fault-finding (**the contribution this repo welcomes most**)

- **What it takes**: find one observation that **can overturn** some `✓` or `●` proposition
- **Deliverable**: proposition ID + observation description + data source + why it constitutes a counterexample
- **Pass criteria**: it gets the author to change that proposition's status mark (`✓`→`⚠`, or rewrite the whole thing)
- **Why**: it is the only action that can save this project from "self-indulgence".
- **Hint**: the easiest ones to hit are **A1 (license × headcount)**, **A3 (diminishing)**, **T4 (resilience is priceless)**.

### T-08 Real-world case library (explain three things with M3+M10)

- **What it takes**: three real cases (one chip, one platform, one organization), explained using only the two cards "tolerance axiom + information payoff"
- **Pass criteria**: each case followed by one line — "**if this explanation is wrong, what would we see**"
- **Note**: **no theological vocabulary allowed**. These three have to stand alone as a short essay.

### T-09 Parameter-swap experiment (the fourth group)

- **What it takes**: find a proposition where "**you change the parameters and it stubbornly doesn't change**"
- **Why it matters**: the existing three parameter-swap groups can all overturn the conclusion (see [`02`](02_axioms.md) §4). If a fourth proposition exists that **doesn't change even when the parameters change**, that is a real bug in this system.
- **Pass criteria**: you can point out which proposition holds under any parameters ⇒ meaning it is a platitude and should be deleted

### T-10 Monte Carlo (optional)

- **What it takes**: a single-file script, 100,000 random games, outputting the win-rate distribution of the two lines and the sensitivity of key parameters
- **Pass criteria**: finishes within 5 seconds, results in the same order of magnitude as T-01's paper data

---

## Claims we don't accept

- "I'll help you make the setting grander" (this repo doesn't lack grandeur, it lacks counterexamples)
- "I think you should add cultivation levels" (adds words, not criteria)
- "Turn it into a power fantasy / turn it into saving the world" (see [`06`](06_script.md) §1)

---

## One line

**What's scarcest here isn't writers; it's people willing to spend an afternoon playing ten hands of cards and then tell you "your two lines aren't balanced at all".**
