---
title: Endless Mode
tags: [endless, modes]
description: A neverending wave gauntlet across three maps. Unlocked after conquering the Cursed Wilds island, Endless Mode pushes scaling, speed, and bosses past wave 25 until the defense finally breaks.
---

# Endless Mode

When the campaign ends, the true test begins. Endless Mode replays the 25-wave campaign sequence on a chosen map and then keeps going — forever, or until the last life slips away. Waves grow, enemies sprint, and bosses arrive on a relentless rhythm.

---

## Overview

| Property | Value |
|---|---|
| Unlock | Complete all four Cursed Wilds island maps (cw1–cw4) |
| Maps Available | 3 — Cursed Wilds, Volcanic Inferno, Frozen Tundra |
| Map Gating | None — all 3 maps unlock together |
| Difficulty | Fixed (Normal economy, no selector) |
| Wave Cap | None — runs indefinitely |
| Score | Saved per map (one high score slot per map) |

---

## Unlock Requirement

Endless Mode is hidden until you have **cleared the entire Cursed Wilds island** — that is, all four sub-levels **cw1, cw2, cw3, and cw4**. Finishing only [[Level 1|Cursed Wilds]] proper is not enough; the mode unlocks when the full island is conquered.

Once unlocked, **all three Endless maps are immediately selectable**. There is no further per-map unlock — the Volcanic Inferno and Frozen Tundra Endless variants do not require their campaigns to be beaten.

---

## Economy

Endless uses a **fixed Normal economy**. There is no difficulty selector:

- Tower build costs match Normal campaign costs
- Starting gold matches Normal campaign starting gold
- No Easy/Hard variants exist for Endless

Wave-bonus gold scales upward as the run progresses (see [[#Economy Scaling]] below) — the longer you survive, the richer each wave clear becomes.

---

## Wave Structure

Endless Mode plays in two phases:

### Phase 1 — Campaign Waves (1–25)

Waves 1 through 25 are the **standard campaign wave sequence** for the chosen map. Bosses at waves 5, 10, 15, 20, and 25 are the same hand-tuned encounters that appear in the campaign. HP, speed, and economy use the unmodified baseline.

### Phase 2 — Infinite Scaling (Wave 26+)

From wave 26 onward, the wave generator switches to **procedurally scaled compositions**. HP, speed, and economy each compound on their own schedule, and bosses begin to arrive every five waves with mega-bosses every ten.

---

## HP Scaling

Enemy HP at any wave is the campaign baseline multiplied by a stage multiplier:

| Wave Range | Formula | Behavior |
|---|---|---|
| 1–25 | ×1.0 | Campaign baseline |
| 26–50 | `pow(1.06, wave − 25)` | +6% compounding per wave |
| 51–75 | `stage50 × pow(1.04, wave − 50)` | +4% compounding per wave |
| 76+ | `stage75 × pow(1.025, wave − 75)` | +2.5% compounding per wave |

Where:
- `stage50 = pow(1.06, 25) ≈ 4.292`
- `stage75 = stage50 × pow(1.04, 25) ≈ 11.467`

### Reference Table

| Wave | HP × Baseline |
|---|---|
| 25 | 1.00× |
| 30 | ≈1.34× |
| 40 | ≈2.40× |
| 50 | ≈4.29× |
| 60 | ≈6.33× |
| 75 | ≈11.44× |
| 100 | ≈18.4× |
| 125 | ≈27.2× |

The compounding rate **decreases at waves 50 and 75** — the curve softens twice to let prepared builds reach deeper waves before stalling out.

---

## Speed Scaling

Every 10 waves beyond wave 25, enemies gain **+5% movement speed**, capped at ×1.50:

```
speedMult = min(1.50, 1.0 + (wave − 25) / 10.0 × 0.05)
```

| Wave | Speed Multiplier |
|---|---|
| 25 | ×1.00 |
| 35 | ×1.05 |
| 45 | ×1.10 |
| 55 | ×1.15 |
| 75 | ×1.25 |
| 95 | ×1.35 |
| 125 | ×1.50 (cap) |

Speed never increases past wave 125. Past the cap the only escalating pressure is HP.

---

## Economy Scaling

The **end-of-wave gold bonus** grows by +15% over the Normal baseline for every 10 waves beyond wave 25:

```
bonusMult = 1.0 + (wave − 25) / 10.0 × 0.15
```

| Wave | Wave-Bonus Multiplier |
|---|---|
| 25 | ×1.00 |
| 50 | ×1.375 |
| 75 | ×1.75 |
| 100 | ×2.125 |
| 125 | ×2.50 |

Kill rewards still come from individual enemies — the multiplier applies only to the **clear bonus** awarded at the end of each wave. Survive long enough and a single wave bonus will pay for a full Level 5 tower.

---

## Boss Rotation (Wave 26+)

From wave 26 onward, **a boss appears every 5 waves** (30, 35, 40, 45, 50, …). Every **10th wave** is upgraded to a **mega-boss** with the elite stat scaling and a different rotation pool.

The boss pool depends on the chosen map:

### Map 1 — Cursed Wilds (Endless)

| Pool | Bosses |
|---|---|
| Standard (every 5 waves) | [[Ent]], [[Golem]], [[Medusa]], [[Crimson Stalker]], [[Twin Dragon]], [[Lav Golem]], [[Rat King]], [[Vampire]] |
| Mega (every 10 waves) | [[Twin Dragon]], [[Demon]], [[Frostmourne Demon]] |

### Map 2 — Volcanic Inferno (Endless)

| Pool | Bosses |
|---|---|
| Standard | [[Lav Golem]], [[Rat King]], [[Vampire]], [[Lizardman]], [[Demon]], [[Twin Dragon]], [[Ice Golem]], [[Frozen Knight]] |
| Mega | [[Demon]], [[Frostmourne Demon]], [[Twin Dragon]] |

### Map 3 — Frozen Tundra (Endless)

| Pool | Bosses |
|---|---|
| Standard | [[Ice Golem]], [[Frozen Knight]], [[Skeleton Warrior]], [[Lich]], [[Frostmourne Demon]], [[Demon]], [[Twin Dragon]], [[Crimson Stalker]] |
| Mega | [[Frostmourne Demon]], [[Twin Dragon]], [[Demon]] |

Each map's pool leans into its thematic resistances — Map 1 favors armor and poison-immune walls, Map 2 mixes fire-immune and regenerating monsters, and Map 3 stacks frost- and lightning-immune behemoths.

---

## Enemy Composition (Wave 26+)

Procedural waves draw from a roster that ramps in three tiers:

| Tier | Wave Range | Composition |
|---|---|---|
| Tier 0 | 26–35 | Ramping advanced types; mostly [[Troll]] + [[Orc]] |
| Tier 1 | 36–45 | Full diversity — [[Imp]] and [[Gnoll]] join the rotation |
| Tier 2 | 46+ | Peak pressure — all enemy types, armored + fast + flying fully mixed |

### Map-Specific Lean

| Map | Composition Lean |
|---|---|
| Map 1 — Cursed Wilds | [[Goblin]] / [[Troll]] / [[Orc]] / [[Imp]] / [[Gnoll]] mix; **Troll-heavy** in early Endless |
| Map 2 — Volcanic Inferno | **Imp-heavy** fire-themed waves; [[Gnoll]] second; [[Troll]] as tank |
| Map 3 — Frozen Tundra | **Orc + Troll armored emphasis**; [[Gnoll]] mid-Endless; [[Imp]] late |

A run on Map 2 will demand more anti-air coverage than Map 1; a run on Map 3 will demand earlier armor pierce than either of the others.

---

## Scoring & Leaderboards

Endless Mode uses the **standard scoring formula** — kill rewards, boss bonuses, wave bonuses, and life-preservation modifiers all accumulate as in campaign mode. There is no cap on the total score.

A **high score is saved separately per map**. Beating your Map 1 Endless record does not overwrite your Map 2 or Map 3 records.

---

## Strategy Notes

- **Build the campaign first, scale second.** Waves 1–25 are pure Normal campaign — survive them with a flexible 3- to 4-tower core before specializing for the boss pool you expect.
- **Pre-load for the mega-boss rotation.** Every 10 waves you will face a Twin Dragon, Demon, or Frostmourne Demon. Make sure your lineup can answer at least two of those three at all times.
- **Plan for the HP curve, not the speed cap.** Speed plateaus at wave 125 but HP keeps compounding. Long-run survival is a DPS race, not a slow race.
- **Bank wave bonuses past wave 50.** The economy multiplier turns mid-Endless wave bonuses into full tower upgrades — don't sit on more gold than you can spend in two waves.
- **Anti-air discipline matters more on Map 2.** Imp-heavy compositions mean [[Arrow Tower]] and [[Lightning Tower]] coverage cannot lapse, even between bosses.
- **Map 3 Endless punishes one-element builds.** Frost- and lightning-immune mega-bosses appear often — Fire and Poison must carry your DPS.

---

## See Also

- [[Level 1|Cursed Wilds]] — campaign waves 1–25 for Map 1 Endless
- [[Level 2|Volcanic Inferno]] — campaign waves 1–25 for Map 2 Endless
- [[Level 3|Frozen Tundra]] — campaign waves 1–25 for Map 3 Endless
- [[bosses/index|Boss Roster]] — full stats for every boss in the rotation
- [[Damage Types Guide]] — resistance system reference
