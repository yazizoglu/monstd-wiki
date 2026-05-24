---
title: Tower Clearance Formula
tags: [internal, balance]
---

# Tower Clearance Formula

The mathematical answer to "how many towers does it take to clear this wave?"

---

## Core Formula

```
TowersNeeded = (enemyHP × enemySpeed) / (2 × towerRange × effectiveDPS)
```

**How to read it:**
- `TN < 1.0` → a single tower can kill this enemy alone
- `TN ≈ 1.0` → one tower is right at the limit — an upgrade or support is needed
- `TN > 1.0` → directly shows how many towers are required

**effectiveDPS** = baseDPS × elementalMult  
For armor piercing and resist multipliers see the full damage formula in [[internal/balance/Game_Balance_System]].

### Derivation

An enemy spends **TimeInRange = 2 × range / speed** seconds inside the tower's range.  
Damage taken in that time: `effectiveDPS × TimeInRange`.  
To kill the enemy, that damage must be ≥ HP:

```
effectiveDPS × (2 × range / speed) ≥ HP
→ TowersNeeded = HP × speed / (2 × range × effectiveDPS)
```

---

## Map Path Lengths

Sum of Euclidean distances between checkpoints (Catmull-Rom spline ≈ +8% longer).  
All values at 80pt/tile reference size. Tower range and enemy speed use the same pt unit.

| Map | Section | Tiles | ~pt | Island |
|-----|---------|-------|-----|--------|
| cw1 | The Hollow | 27.0 | 2160 | Cursed Wilds |
| cw2 | The Writhing Path | 21.0 | 1680 | Cursed Wilds |
| cw3 | The Thorned Maze | 21.0 | 1680 | Cursed Wilds |
| cw4 | The Cursed Descent | 26.0 | 2080 | Cursed Wilds |
| vi1 | Lava Fields | 25.0 | 2000 | Volcanic Inferno |
| vi2 | Magma Bend | 20.0 | 1600 | Volcanic Inferno |
| vi3 | The Sulfur Maze | 24.0 | 1920 | Volcanic Inferno |
| vi4 | The Caldera | 24.0 | 1920 | Volcanic Inferno |
| ft1 | The Frozen Gate | 22.0 | 1760 | Frozen Tundra |
| ft2 | Ice Crossing | 20.0 | 1600 | Frozen Tundra |
| ft3 | The Frozen Labyrinth | 22.0 | 1760 | Frozen Tundra |
| ft4 | The Blizzard Maw | 26.0 | 2080 | Frozen Tundra |

> **Critical:** The main Volcanic Inferno path is roughly half the length of cw1 (13 tiles vs 27).  
> The same enemy at the same speed spends **half as long** in any tower's range → effective DPS requirement doubles.  
> This is a significant mechanical component of Map 2's difficulty.

---

## TowersNeeded Matrix (Lv1 base stats — v0.22.0)

### Numeric Values

| Enemy | Arrow | Fire | Lightning | Poison | Frost |
|-------|-------|------|-----------|--------|-------|
| Goblin | 0.56 | 0.46 | **0.34** | 0.55 | 0.61 |
| Imp | 0.71 | 0.97 | 0.71 | 1.15 | 1.28 |
| Troll | 1.78 | 0.96 | **0.40** | 1.14 | 1.26 |
| Plant | 0.68 | 0.57 | 0.42 | **2.69** | 0.75 |
| Gnoll | 1.34 | 1.11 | 0.81 | **0.66** | 1.46 |
| Orc | 2.47 | 1.33 | **0.56** | 1.58 | 1.75 |

**Thresholds:** < 0.5 = Dominates · 0.5–1.0 = Comfortable · 1.0–1.5 = Challenging · 1.5–2.5 = Insufficient · > 2.5 = Ineffective

### Symbol Table

| Enemy | Arrow | Fire | Lightning | Poison | Frost |
|-------|-------|------|-----------|--------|-------|
| Goblin | ✓ | ✓✓ | ✓✓ | ✓ | ✓ |
| Imp | ✓ | ✓ | ✓ | ⚠ | ⚠ |
| Troll | ✗ | ✓ | ✓✓ | ⚠ | ⚠ |
| Plant | ✓ | ✓ | ✓✓ | ✗✗ | ✓ |
| Gnoll | ⚠ | ⚠ | ✓ | ✓ | ⚠ |
| Orc | ✗ | ⚠ | ✓ | ✗ | ✗ |

`✓✓` Dominates (<0.5) · `✓` Comfortable (0.5–1.0) · `⚠` Challenging (1.0–1.5) · `✗` Insufficient (1.5–2.5) · `✗✗` Ineffective (>2.5)

### Reading Examples

- **Orc vs Arrow (TN=2.47):** A Lv1 Arrow Tower can't kill an Orc alone. 2–3 Arrows needed, or switch to Lightning.
- **Plant vs Poison (TN=2.69):** Poison Tower is practically useless against Plants. Use Arrow or Fire.
- **Troll vs Lightning (TN=0.40):** A single Lightning Tower can kill a Troll twice over while it's in range — the hard counter.
- **Gnoll vs Poison (TN=0.66):** Poison negates regen; one tower is enough solo.

---

## Time in Range (TimeInRange)

`TimeInRange = 2 × range / speed` — time the enemy spends inside a tower's range.

| Enemy | Speed | Arrow (r=120) | Fire (r=110) | Lightning (r=160) | Poison (r=100) | Frost (r=108) |
|-------|-------|--------------|-------------|------------------|---------------|--------------|
| Goblin | 72 | 3.3s | 3.1s | 4.4s | 2.8s | 3.0s |
| Imp | 70 | 3.4s | 3.1s | 4.6s | 2.9s | 3.1s |
| Troll | 45 | 5.3s | 4.9s | 7.1s | 4.4s | 4.8s |
| Plant | 38 | 6.3s | 5.8s | 8.4s | 5.3s | 5.7s |
| Gnoll | 65 | 3.7s | 3.4s | 4.9s | 3.1s | 3.3s |
| Orc | 52 | 4.6s | 4.2s | 6.2s | 3.8s | 4.2s |

> Lightning's high range (160pt) gives the longest TimeInRange — which is why its TN numbers are lower.  
> Fast enemies (Goblin, Gnoll) have short dwell time in all towers → upgrades or higher count required.

---

## Wave Clearance Requirements (cw1, Normal)

Total RequiredDPS for all enemies in a wave:

```
WaveRequiredDPS = Σ [ count_i × (HP_i × speed_i) / (2 × avgRange) ]
```

`avgRange = 120pt` reference (Arrow/Fire/Frost average).

| Wave | Total RequiredDPS | Equiv. Lv1 towers | Achievable Tower DPS |
|------|-------------------|-------------------|----------------------|
| W1 | 72 | 2.1× | ~65 (1 Arrow + start) |
| W2 | 108 | 3.1× | ~100 (2 Arrow) |
| W3 | 116 | 3.3× | ~130 (2–3 towers) |
| W4 | 129 | 3.7× | ~160 (3 towers) |
| W8 | 393 | 11× | ~300–400 (5–6 tower mix) |
| W10 | 459 | 13× | ~400–600 (upgrade-heavy) |
| W15 | 599 | 17× | ~700–1000 (Lv3–4 towers) |

> From W8 onward, requirements jump sharply (W4→W8: 3×). This signals a critical upgrade window during waves 5–7.

### Boss Solo Requirements (cw1, avgRange=120)

Minimum DPS needed to kill a boss alone:

| Boss | Wave | HP | Speed | RequiredDPS | Equiv. Lv1 towers |
|------|------|----|-------|-------------|-------------------|
| Ent | 5 | 480 | 28 | 56 | 1.6× |
| Golem | 10 | 900 | 38 | 143 | 4.1× |
| Medusa | 15 | 1400 | 52 | 303 | 8.7× |
| Crimson Stalker | 20 | 2400 | 48 | 480 | 13.7× |
| Twin Dragon | 25 | 3800 | 30 | 475 | 13.6× |

> **Interesting:** Twin Dragon (W25) and Crimson Stalker (W20) have nearly the same RequiredDPS because Twin Dragon is slow (speed 30) but has massive HP. A slow tower stacks well against Twin Dragon — the enemy stays in range longer, giving full DPS exposure.

---

## Enemy Count × TowersNeeded = Total Tower Requirement

Simple filter for all enemies in a wave:

```
TotalTowersNeeded (wave) = Σ [ count_i × TN(tower, enemy_i) ]
```

Example — W8 composition (4 Troll + 3 Orc + 2 Gnoll), Lightning Tower:

| Enemy | Count | TN | Total |
|-------|-------|----|-------|
| Troll | 4 | 0.40 | 1.6 |
| Orc | 3 | 0.56 | 1.7 |
| Gnoll | 2 | 0.81 | 1.6 |
| **Total** | | | **4.9 Lightning** |

→ W8 would need ~5 Lightning Towers if using only that type.  
In a mixed build (Arrow + Lightning + Fire) the count drops significantly.

---

## Limitations and Notes

| Topic | Detail |
|-------|--------|
| AoE | Fire Tower AoE hits multiple targets; this formula assumes single-target. Actual TN for Fire is lower. |
| Overlapping coverage | Multiple towers can fire at the same enemy; this formula models one tower vs one enemy. |
| Spline length | Catmull-Rom spline ≈ +8% longer than checkpoint distance; TimeOnPath is ~8% higher in practice. |
| Screen scale | tileW scales with screen width; 80pt/tile is an iPad reference. Proportionally smaller on iPhone. |
| Lv1 reference | This table uses Lv1 base stats. For Lv5 DPS values see [[internal/balance/Balance Model]]. |
| Chain/Split | Lightning chain and Arrow PathB multi-target mechanics are not modelled here; apply as a multiplier. |

---

## Tower Selection Quick Reference

| If incoming enemies are mostly… | Priority tower |
|----------------------------------|----------------|
| Goblin, Imp (fast, light) | Arrow or Lightning |
| Troll, Orc (armored) | **Lightning** (TN 0.40–0.56) |
| Gnoll (regenerating) | **Poison** (regen counter) |
| Plant (poisonResist) | Arrow, Fire, Lightning |
| Mixed wave (Orc + Gnoll) | Lightning + Poison pair |
| Large swarm | Fire (AoE) or Arrow Path B |

---

*Last updated: v0.22.0. Formulas and values derived from `MapNode.swift` checkpoints and `TowerNode.swift` + `EnemyNode.swift` base stats. Elemental matrix: [[internal/balance/Game_Balance_System]].*
