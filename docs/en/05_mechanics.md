# 05 · Playable Mechanics

> **One line**: you are assembling a "container" so that it produces **conclusions** as efficiently as possible — then, on the turn a disaster card comes up, you find out whether it scraps itself on the spot.
> This piece is a spec for developers, not setting prose.

---

## 1. Core tension (plant this axis first; everything else is an accessory)

```
        high coherence κ
            ▲
            │  nanotech route: zero tolerance, one hit and it collapses, returns crush everything
            │
  ──────────┼──────────►  tolerance (repairability)
            │
            │  vacuum-tube route: high tolerance, slow, dumb, but it will not die
```

**Every build picks a position on this axis. There is no "optimal solution", only "how much tolerance you are willing to trade for κ".**

---

## 2. Player identity

The player is an **access node (badge holder)** with several **containers** in hand (1 at the start, expandable).
Each container = **Shell** + **Core** + several **plugins**, installed in **bandwidth slots**.

| Component | Function | Removable |
|:--|:--|:--|
| **Shell** | Determines **number of bandwidth slots** (P1–P4) and **base tolerance** | Swappable, at the cost of losing accumulated κ |
| **Core** | Personality algorithm, determines the output **spectrum type** (which kind of conclusion) | Swappable, resets that container's stock |
| **ME (memory engine)** | The only component that can produce **conclusions**; **takes 1 slot and cannot be revoked** | **Not removable** |
| **Carrier plugin** | License template / synchronizer / broadcaster, determines **sync efficiency** | Swappable |
| **Mutagen** | Temporarily raises κ, **permanently lowers tolerance** | Irreversible |

**Key design**: **ME cannot be revoked, and it goes offline every run.** It takes a slot, it produces conclusions, it is destined to break.
Every game the player answers the same question: **does this slot go to ME, or to a buff?**

---

## 3. Resources and turns

Three resources:

| Resource | Gained | Spent |
|:--|:--|:--|
| **κ coherence level** | Successful sync | Every "write" (creation) |
| **Tolerance** | Provided by the shell, deducted by mutagens | Deducted when damaged |
| **Stock** | Accumulates each turn by population size | Consumed by each sync (has a half-life) |

**Turn flow (four steps, simple enough to print on one card):**

```
① Assemble   install/swap plugins  →  ② Broadcast carrier (request sync)
                              ↓ resolve: core–carrier match × stock remaining
③ Settle     output: Atman (small quantity, high value) / Sub-Atman (large quantity, low value) / distortion (contamination)
                              ↓
④ Event      draw one event card (regular / disaster)
```

---

## 4. Numeric skeleton (rough tuning is enough; get it running first)

```
sync success rate    = Σ carrier strength × core match × min(1, stock/demand)
κ output             = sync success rate × mutagen coefficient
tolerance            = shell base tolerance − Σ mutagen penalty
conclusion output (Atman) = ME intact ? ⌊κ / threshold⌋ : 0
residual output (Sub-Atman) = stock consumed × 0.6      // high volume, low unit price
distortion check     = if "unpurified" or "signature forgery" was used this turn → produce 1 contamination marker
```

**Integers and two divisors only.** The fun in this thing is in the trade-offs, not in calculus.

---

## 5. Disaster cards: the heart of the whole game

**Draw one every N turns (turns 6 and 12 suggested), aimed specifically at zero-tolerance builds.**

| Card | Effect | Design intent |
|:--|:--|:--|
| **Local damage** | Tolerance ≥ 3: patch on the spot; tolerance < 3: **that container is disabled for the rest of the run** | Directly tests where you sit on the axis |
| **Staff loss** | Lose 1 ME (unrecoverable); κ halved | Tests "capability lives in people" |
| **Reference break** | All κ this turn drops to zero (money is no longer the knob) | Tests whether you only stacked κ |
| **Threshold raise** | Table-wide cap −1, permanent | Tests whether "inflation" has already been burned through |
| **Distortion outbreak** | Every container on the table carrying a contamination marker is hit with it | Tests purification as a precondition |

**Core experience**: **you will believe you have it won right up until turn 6.**

---

## 6. Two win paths (asymmetric, deliberately unequal)

| | **Efficiency line** | **Resilience line** |
|:--|:--|:--|
| Goal | κ reaches the cap before turn 10 | Survive every disaster card and still be producing |
| Method | Mutagens maxed, every slot to carriers, only 1 ME kept | Big-tolerance shell, slots left empty, redundant containers |
| Strength | Crushes early, high score | Never zeroed in the late game |
| Weakness | **One event card and it is at zero** | Very low mid-game score, easy to be ruled out early |

**Balance target: roughly a 50% win rate for each line.** If one line dominates for long, the core proposition of the whole setting (efficiency and resilience cannot both be had) has failed to hold mechanically — please file an issue. **This is the most important playability validation point in the work.**

---

## 7. Versus mode: loadout code (the core of crowdsourcing)

Players export their build as a string of code; others use it to play the same level, and three things get compared:

1. **κ output per unit** (efficiency)
2. **Post-disaster survival rate** (resilience)
3. **Distortion rate** (cleanliness)

```
loadout code format: base64(JSON)
{
  "v": 1,
  "shell": "S2",              // shell model: slot count + base tolerance
  "core": "C7",               // core model: spectrum type
  "slots": ["ME", "W3", "M1", null],   // 4 slots; null = empty slot (redundancy kept)
  "mutagens": 2               // number of mutagens (irreversible)
}
```

**Why this format matters**: it turns "loadout" into a shareable, reproducible, comparable **public asset** — no server, no account; one string of text is one build.
The shape of a forum post is: **a string of code + one line of "how do I get past this card" + a write-up.**

---

## 8. MVP suggestion (do not start with 3D)

By cost, low to high; **step 1 alone is enough to validate the core proposition**:

| Stage | Form | Cost | What it validates |
|:--|:--|:--|:--|
| **1** | **Paper / tabletop cards** (8 plugin cards, 6 event cards, 1 axis ruler) | One afternoon | **Whether the two win paths really split 50/50** |
| 2 | Single-page HTML (no backend, local save, loadout code copy-paste) | Two or three days | Whether the numbers hold up to replay, whether the loadout code spreads easily |
| 3 | Async multiplayer (forum posts + codes, no server) | One or two weeks | Whether crowdsourcing happens on its own |
| 4 | Full video game | — | — |

**If step 1 fails, do not build step 2.** If on paper a zero-tolerance build "has it won before turn 6", then disaster severity is too low; change the numbers first, do not rush to write code.

---

## 9. Three hard constraints for developers

1. **No "optimal solution" allowed.** The moment one loadout wins on every level, the whole axis collapses.
2. **ME must never become "optional".** ME is the only component that produces conclusions, and the only one destined to go offline — that contradiction has to be present at all times.
3. **Do not make the "higher-ups" the enemy.** What they lack is data, not conscience. The player's real opponent is **a circuit with no thermostat**, not some villain.
