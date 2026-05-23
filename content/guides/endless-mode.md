---
title: Endless Mode Guide
description: Survive infinite waves in MonsTD's endless mode — scaling enemies, Overcharge upgrades, boss rotations and leaderboard tips (v0.25.0).
tags: [guide, endless, strategy, overcharge]
---

# Endless Mode Guide

When the campaign ends, the **real run** begins. Endless Mode picks up after the 25-wave campaign sequence and keeps going — forever, or until the last life slips through your defense. Bosses arrive on a clock, HP compounds wave after wave, and a brand-new **Overcharge** upgrade tier (v0.25.0) gives your strongest towers a way to keep up.

This guide covers everything you need to chase your first deep run and climb the per-map leaderboards.

---

## What Is Endless Mode

Endless Mode is unlocked after clearing the full **Cursed Wilds** island (cw1–cw4). Once unlocked, **all three Endless maps** become available:

| Map | Theme | Boss Pool Lean |
|---|---|---|
| Cursed Wilds (cw) | Forest / stone | Armor + poison-immune walls |
| Volcanic Inferno (vi) | Lava | Fire-immune + regen |
| Frozen Tundra (ft) | Ice | Frost- and lightning-immune behemoths |

Key facts:

- Replays the 25-wave campaign sequence of the chosen map, **then** switches to procedural infinite waves at W26.
- **Only Normal difficulty** — no difficulty selector is shown to the player. Normal economy, Normal tower costs, Normal starting gold.
- **Score is saved per map** — one high-score slot per map drives the leaderboard.
- **No wave cap.** Runs end when your last life is lost.

---

## Wave Counter

In endless mode the HUD reads:

```
W42 / ∞
```

The infinity symbol replaces the campaign's `W/25` to make it clear there is no finish line — only how deep you can dig.

---

## Difficulty Scaling (v0.25.0)

> **v0.25.0 rebalance:** Both HP and speed scaling were **steepened** after W25. The early endless waves are unchanged, but the curve bites much harder past W50.

### HP Scaling

Enemy HP at any wave = campaign baseline × stage multiplier:

| Wave Range | Formula |
|---|---|
| 1–25 | ×1.0 (campaign baseline) |
| 26–50 | `pow(1.07, wave − 25)` |
| 51–75 | `stage50 × pow(1.05, wave − 50)` |
| 76+ | `stage75 × pow(1.03, wave − 75)` |

**Reference table:**

| Wave | HP × Baseline |
|---|---|
| 25 | 1.00× |
| 30 | ≈1.40× |
| 50 | **≈5.43×** |
| 75 | **≈18.4×** |
| 100 | **≈38.5×** |
| 125 | **≈80.5×** |

> [!warning] It Gets HARD after W50
> The curve was deliberately steepened so that **W50–W100 is where most runs end**. Past W75, every extra wave demands real DPS, not just clever placement.

### Speed Scaling

```
speedMult = min(1.55, 1.0 + (wave − 25) / 10.0 × 0.06)
```

| Wave | Speed Multiplier |
|---|---|
| 25 | ×1.00 |
| 50 | ×1.15 |
| 75 | ×1.30 |
| 100 | ×1.45 |
| **117** | **×1.55 (cap)** |

Speed never increases past W117. Beyond that, every escalation comes from HP.

### Economy Scaling

The **end-of-wave gold bonus** grows linearly:

```
bonusMult = 1.0 + (wave − 25) / 10.0 × 0.30
```

| Wave | Wave-Bonus Multiplier |
|---|---|
| 25 | ×1.00 |
| 50 | ×1.75 |
| 75 | ×2.50 |
| 100 | ×3.25 |
| 125 | ×4.00 |

This applies only to the **clear bonus** awarded at end of wave — kill rewards still come from individual enemies, with an additional **endless kill bonus** of roughly `wave / 7.5` extra gold per kill.

---

## Boss System

From **W26 onward**, a boss arrives **every 5 waves** (W30, W35, W40 …). Every **10th wave** (W30, W40, W50 …) is upgraded to a **Mega-Boss** with elite scaling and a separate pool.

### Map Boss Rotations

#### Map 1 — Cursed Wilds (cw)

| Pool | Bosses |
|---|---|
| Standard (every 5 waves) | Ent → Golem → Medusa → Crimson Stalker → Twin Dragon → Lav Golem → Rat King → Vampire |
| Mega (every 10 waves) | Twin Dragon → Demon → Frostmourne Demon |

#### Map 2 — Volcanic Inferno (vi)

| Pool | Bosses |
|---|---|
| Standard | Lav Golem → Rat King → Vampire → Lizardman → Demon → Twin Dragon → Ice Golem → Frozen Knight |
| Mega | Demon → Frostmourne Demon → Twin Dragon |

#### Map 3 — Frozen Tundra (ft)

| Pool | Bosses |
|---|---|
| Standard | Ice Golem → Frozen Knight → Skeleton Warrior → Lich → Frostmourne Demon → Demon → Twin Dragon → Crimson Stalker |
| Mega | Frostmourne Demon → Twin Dragon → Demon |

> [!tip] Plan for the Mega rotation
> Every 10 waves you will face a Twin Dragon, Demon, or Frostmourne Demon. Make sure your lineup can answer **at least two of those three** at all times.

---

## Economy & Milestones

### Wave Bonus + Kill Reward

- **Wave bonus:** `baseBonus × (1.0 + (wave − 25) / 10 × 0.30)`
- **Kill reward boost (endless only):** ~`wave / 7.5` extra gold per kill
- Combined effect: a single W75+ wave bonus can pay for a full L5 tower in one tick.

### Crystal Milestones

| Wave | Reward |
|---|---|
| W30 | First crystal drop |
| W50 | Second crystal drop |

### Achievements

| Wave Reached | Achievement |
|---|---|
| W35 | `endless_35` |
| W50 | `endless_50` |
| W75 | `endless_75` |

### Score Formula

```
score += enemy.reward × wave × (boss ? 3 : 1)
```

High score is saved **per map** — one slot for Cursed Wilds, one for Volcanic Inferno, one for Frozen Tundra.

---

## Overcharge System (v0.25.0)

Overcharge is the **endless-only** upgrade tier added in v0.25.0. After a tower hits L5 (normal max), Endless Mode unlocks **L6–L10** as the new "OC1–OC5" overcharge ladder. The Upgrade button changes its label to **⚡ Overcharge**, and a gold **OC1–OC5 badge** appears on the tower.

### Overcharge Cost (multiples of base tower cost)

| Tier | Cost Multiplier |
|---|---|
| OC1 (L6) | **×8** base |
| OC2 (L7) | **×12** base |
| OC3 (L8) | **×18** base |
| OC4 (L9) | **×26** base |
| OC5 (L10) | **×36** base |

Cost is **exponential** — investing in Overcharge is a deliberate gold-sink that drains the inflated late-wave economy and converts it into raw firepower.

### Stat Multipliers (per tier, applied multiplicatively)

| Tier | Damage | Rate | Range |
|---|---|---|---|
| OC1 | ×1.15 | ×1.05 | — |
| OC2 | ×1.15 | ×1.05 | — |
| OC3 | ×1.15 | ×1.08 | ×1.05 |
| OC4 | ×1.20 | ×1.10 | — |
| OC5 | ×1.20 | ×1.10 | ×1.05 |

### Cumulative Power (OC5 vs L5)

| Stat | OC5 Cumulative |
|---|---|
| Damage | **≈ ×2.20** |
| Rate | ≈ ×1.42 |
| Range | ≈ ×1.10 |

> [!info] What OC5 means in practice
> An OC5 Lightning Tower deals **more than 2× the per-shot damage** of a standard L5, fires ~40% faster, and reaches 10% farther. That's the difference between stalling at W70 and pushing past W100.

---

## Strategy Tips

> [!tip] 1. Build the campaign first, then specialize
> Waves 1–25 are pure Normal campaign. Survive them with a flexible 3–4 tower core before you start committing gold to one Overcharge target.

> [!tip] 2. Lean into the economy multiplier early
> The wave-bonus multiplier passes ×1.75 at W50. Don't sit on more gold than you can spend in two waves — bank into upgrades, not idle savings.

> [!tip] 3. Rush the first Overcharge on your strongest tower
> OC1 is the cheapest tier (×8 base) and delivers an immediate +15% damage / +5% rate. Pick the tower carrying your DPS and convert there first.

> [!tip] 4. Lightning and Fire scale best into late Endless
> **Lightning Tower** chain damage and **Fire Tower** AoE both compound with OC damage multipliers, and their elements punish the Twin Dragon / Demon mega-boss rotation. Frost and Magic are control picks, not late-game DPS picks.

> [!tip] 5. Hit W30 for the first crystal
> Even on a "throwaway" run, reaching W30 nets you a crystal drop and the start of the achievement ladder. Don't quit at W26.

> [!warning] 6. Map 3 punishes one-element builds
> Frostmourne Demon, Lich, and Frozen Knight pile up frost- and lightning-immunes. On Frozen Tundra endless, **Fire and Poison must carry your DPS**.

---

## See Also

- [[Endless Mode]] — full mechanics reference
- [[Beginner Guide]] — campaign fundamentals (waves 1–25)
- [[Damage Types Guide]] — resistance system reference
- [[bosses/index|Boss Roster]] — full stats for every boss in the rotation
