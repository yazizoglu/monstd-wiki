---
title: Balance Model
tags: [internal, balance]
---

# Balance Model

All values are sourced directly from `TowerNode.swift` and `EnemyNode.swift`. This document defines the mathematical foundation of the game; rebalance decisions are anchored here.

---

## 1. Tower Power Model

### Formula

```
TowerPower = DPS × Coverage × Utility × Reliability
```

| Factor | Definition | Example Values |
|--------|------------|----------------|
| **DPS** | baseDamage × baseFireRate | Directly from source code |
| **Coverage** | Effective target count multiplier | Single=1.0, AoE=1.5, Chain(3)=2.5, Spread=1.2 |
| **Utility** | Non-combat value (slow, DoT persistence) | Frost slow=2.0, Poison DoT=1.3, Fire burn=1.1 |
| **Reliability** | Target retention consistency | High range/rate=1.2, Low fire rate=0.7 |

### Calculated Tower Power (base stats — v0.22.0)

| Tower | Damage | FireRate | DPS | Coverage | Utility | Reliability | **Power** | Target |
|-------|--------|----------|-----|----------|---------|-------------|-----------|--------|
| Arrow | 18 | 1.8/s | 32.4 | 1.0 | 1.0 | 1.2 | **38.9** | 40–45 ✓ |
| Frost | 30 | 1.1/s | 33.0 | 1.0 | 2.0 | 1.0 | **66.0** | 60–70 ✓ |
| Fire | 50 | **0.85/s** | **42.5** | 1.5 | 1.1 | 0.85 | **59.6** | 55–65 ✓ |
| Lightning | 40 | 1.0/s | 40.0 | 2.5 | 1.0 | 1.1 | **110.0** | 65–75 ← **over target** |
| Poison | **36** | 1.1/s | **39.6** | 1.2 | 1.3 | 0.9 | **55.7** | 55–65 ✓ |

> **Note (v0.21.0 nerf):** Lightning base damage 48→40, fireRate 1.1→1.0, chain default 2→1 bounce. Power 145→110. Still above target; Lv5 analysis: [[internal/balance/Game_Balance_System]]
> **Note (v0.22.0 buff):** Fire fireRate 0.7→0.85, Poison baseDamage 30→36. Both now within target range.

---

## 2. Enemy Threat Score Model

### Formula

```
ThreatScore = HP × (speed / 50) × abilityMult × resistMult
```

| Factor | Definition |
|--------|------------|
| **HP** | Base health (before difficulty modifier) |
| **speed / 50** | Speed normalizer (50 pt/s = baseline) |
| **abilityMult** | Threat contribution from special abilities (flying, regen) |
| **resistMult** | Weight based on how many towers it neutralizes |

`abilityMult` reference values:
- Flying: 1.2 — only 2/5 towers can target it
- Regenerating: 1.2 — recovers lost HP, requires burst DPS

`resistMult` reference values:
- Single resist/immunity: 1.3
- Double resist/immunity: 1.5
- Triple resist/immunity: 1.6–1.8

### Standard Enemy Threat Scores

| Enemy | HP | Speed | SpeedM | AbilM | ResistM | **Threat** | Trait |
|-------|-----|-------|--------|-------|---------|-----------|-------|
| Goblin | 60 | 72 | 1.44 | 1.0 | 1.0 | **86** | — |
| Troll | 200 | 45 | 0.90 | 1.0 | 1.3 | **234** | armorPlated |
| Orc | 240 | 52 | 1.04 | 1.0 | 1.3 | **325** | armorPlated |
| Imp | 130 | 70 | 1.40 | 1.2 | 1.0 | **218** | flying |
| Gnoll | 160 | 65 | 1.30 | 1.2 | 1.0 | **250** | regenerating |
| Plant | 140 | 38 | 0.76 | 1.0 | 1.3 | **138** | poisonResist |

### Map 1 Boss Threat Scores (Cursed Wilds)

| Boss | Wave | HP | Speed | SpeedM | AbilM | ResistM | **Threat** | Traits |
|------|------|----|-------|--------|-------|---------|-----------|--------|
| Ent | 5 | 480 | 28 | 0.56 | 1.0 | 1.3 | **349** | poisonResist |
| Golem | 10 | 900 | 38 | 0.76 | 1.0 | 1.5 | **1026** | armorPlated + poisonResist |
| Medusa | 15 | 1400 | 52 | 1.04 | 1.0 | 1.0 | **1456** | — |
| Crimson Stalker | 20 | 2400 | 48 | 0.96 | 1.0 | 1.0 | **2304** | — |
| Twin Dragon | 25 | 3800 | 30 | 0.60 | 1.0 | 1.5 | **3420** | fireImmune + armor×0.55 |

### Map 2 Boss Threat Scores (Volcanic Inferno)

| Boss | Wave | HP | Speed | SpeedM | AbilM | ResistM | **Threat** | Traits |
|------|------|----|-------|--------|-------|---------|-----------|--------|
| Lav Golem | 5 | 950 | 35 | 0.70 | 1.0 | 1.3 | **865** | fireImmune + armor |
| Rat King | 10 | 2100 | 52 | 1.04 | 1.0 | 1.3 | **2837** | poisonResist |
| Vampire | 15 | 3000 | 50 | 1.00 | 1.3 | 1.3 | **5070** | regenerating + iceImmune |
| Lizardman | 20 | 3300 | 45 | 0.90 | 1.0 | 1.3 | **3861** | armorPlated (×0.38) |
| Demon | 25 | 4600 | 28 | 0.56 | 1.0 | 1.6 | **4122** | fireImmune + lightningResist + armor |

### Map 3 Boss Threat Scores (Frozen Tundra)

| Boss | Wave | HP | Speed | SpeedM | AbilM | ResistM | **Threat** | Traits |
|------|------|----|-------|--------|-------|---------|-----------|--------|
| Ice Golem | 5 | 1100 | 32 | 0.64 | 1.0 | 1.3 | **915** | iceImmune + armor |
| Frozen Knight | 10 | 1750 | 48 | 0.96 | 1.0 | **1.3** | **2184** | iceImmune (lightningResist removed in v0.22) |
| Vampire | 15 | 3000 | 50 | 1.00 | 1.3 | 1.3 | **5070** | regenerating + iceImmune |
| Lich | 20 | 3600 | 34 | 0.68 | 1.0 | 1.3 | **3182** | iceImmune |
| Frostmourne Demon | 25 | 6000 | 26 | 0.52 | 1.0 | 1.8 | **5616** | iceImmune + lightningResist + armor |

---

## 3. Resist → Effective DPS Table

Base DPS values (from source code):

| Tower | Base DPS | vs None | vs Armored | vs Flying | vs fireImmune | vs iceImmune | vs lightningResist | vs poisonResist | vs Regen |
|-------|----------|---------|-----------|-----------|---------------|--------------|--------------------|-----------------|----------|
| Arrow | 32.4 | 32.4 | **21.1** | **42.1** | 32.4 | 32.4 | 32.4 | 32.4 | 32.4 |
| Frost | 33.0 | 33.0 | 33.0 | — | **49.5** | **8.3** | 33.0 | 33.0 | 33.0 |
| Fire | **42.5** | 42.5 | 42.5 | — | **10.6** | **78.6** | 42.5 | 42.5 | 42.5 |
| Lightning | 40.0 | 40.0 | **70.0** | 40.0 | 40.0 | **24.0** | **12.0** | 40.0 | 40.0 |
| Poison | **39.6** | 39.6 | 39.6 | — | 39.6 | 39.6 | 39.6 | **9.9** | **79.2** |

> **Critical:** Lightning deals 70.0 DPS vs Armored — 3.3× Arrow's 21.1. This makes Lightning indispensable in armor-heavy waves.

> **Critical:** Towers effective against Frostmourne Demon: Fire (10.6 — more impactful with AoE) + Poison (39.6) + Arrow (32.4) = overall coverage improved. Lightning (12.0) and Frost (8.3) remain practically ineffective against this boss.

---

## 4. Wave Threat Budget (Map 1 — Cursed Wilds)

Estimated wave budget. Per wave: `Σ(enemy threat × enemy count)`.

| Wave | Enemy Count | Avg Threat/Enemy | Normal Total | Boss Threat | **Wave Total** |
|------|-------------|-----------------|--------------|-------------|----------------|
| 1 | 4 | 86 (goblin) | 344 | — | **344** |
| 2 | 6 | 100 | 600 | — | **600** |
| 3 | 8 | 130 | 1040 | — | **1040** |
| 4 | 10 | 160 | 1600 | — | **1600** |
| **5** | 6 | 120 | 720 | Ent 349 | **1069** |
| 8 | 13 | 220 | 2860 | — | **2860** |
| **10** | 10 | 200 | 2000 | Golem 1026 | **3026** |
| **15** | 15 | 250 | 3750 | Medusa 1456 | **5206** |
| **20** | 18 | 280 | 5040 | Crimson S. 2304 | **7344** |
| **25** | 20 | 300 | 6000 | Twin Dragon 3420 | **9420** |

> Boss waves add threat **on top of** normal wave threat. Wave 25 boss+normal total ≈ 9400 — **27×** Wave 1.

---

## 5. Difficulty Scaling Analysis

### Current Modifiers (v0.24.0)

| Difficulty | HP Mult | Spawn Interval | Wave Bonus Mult | Start Gold | Lives |
|------------|---------|----------------|-----------------|------------|-------|
| Easy | ×0.70 | 1.00s | ×1.30 | 130g | 30 |
| Normal | ×1.00 | 0.70s | ×1.0 | 115g | 20 |
| Hard | ×1.50 | 0.62s | ×0.75 | 95g | 15 |

> v0.22.0 changes: Easy HP 0.65→0.70 (too punishing), Easy wave bonus 1.4→1.30, Hard HP 1.40→1.50, Hard spawn 0.52→0.62s (0.52 was too aggressive), Hard wave bonus 0.70→0.75.
> v0.24.0 changes: Start gold rebalanced (Normal 95g→115g, Hard 75g→95g) to match the new tower cost spread.

### Net Threat Difference (Hard vs Normal)

```
Threat(Hard) / Threat(Normal) = HP×1.50 × (spawnInterval_Normal / spawnInterval_Hard)
                               = 1.50 × (0.70 / 0.62)
                               = 1.50 × 1.13
                               ≈ 1.69×
```

Hard mode increases threat by ~69%. Income decreases by ~18% (wave bonus ×0.75, lower start gold).

**Result:** Hard is ~2× harder at net level. More accessible than the old system's 2.5×.

---

## 6. Identified Imbalances

### I. Lightning Tower (status after v0.21.0)

| Metric | Old (v0.19) | Current (v0.22) | Target |
|--------|-------------|-----------------|--------|
| Base Power | 145.2 | 110.0 | 65–75 |
| Base Damage | 48 | **40** | — |
| Base Fire Rate | 1.1/s | **1.0/s** | — |
| Default chain bounces | 2 | **1** | — |
| Chain damage fall-off | — | **×0.7/bounce** | — |

Post-nerf base Power 110 → still above target 65–75. For max level (Lv5) analysis and Arrow PathB imbalance, see [[internal/balance/Game_Balance_System]].

### II. Fire Tower underpowered ✅ RESOLVED (v0.22.0)

| Metric | Before | After |
|--------|--------|-------|
| Base Power | 40.4 | **59.6** |
| Fire rate | 0.7/s | **0.85/s** |
| Base DPS | 35.0 | **42.5** |

baseFireRate 0.7→0.85 brought Power to 59.6, within target range 55–65 ✓

### III. Poison Tower underpowered ✅ RESOLVED (v0.22.0)

| Metric | Before | After |
|--------|--------|-------|
| Base Power | 46.3 | **55.7** |
| baseDamage | 30 | **36** |
| Base DPS | 33.0 | **39.6** |
| vs Regenerating | 49.5 DPS | **79.2 DPS** |

baseDamage 30→36 brought Power to 55.7, within target range 55–65 ✓. Regen-counter role significantly strengthened.

### IV. FrozenKnight dual-resist ✅ RESOLVED (v0.22.0)

iceImmune (×0.60) + lightningResist (×0.30) = ×0.18 effective lightning (82% resist) stacking — practically unusable.

**Fix applied:** FrozenKnight traits: `[.iceImmune, .lightningResist]` → `[.iceImmune]`. ResistM 1.6→1.3, Threat 2688→2184.
FrostmourneDemon (final boss) retains dual-resist — this level of restriction on the final boss is by design.

### V. Boss resist wall too severe (Map 3)

Active towers against Frostmourne Demon: 2/5 (Fire + Poison). Lightning and Frost are practically ineffective.

**Rebalance suggestion (optional):**
- `lightningResist` multiplier: ×0.30 → ×0.45 (still a 55% penalty; Lightning contributes partially)
- `fireImmune` multiplier: ×0.25 → ×0.35 (still a 65% penalty; removes the zero-damage feel)

---

## Target Tower Power and Role Matrix

### Target Power Values

| Tower | Current | Target | Delta |
|-------|---------|--------|-------|
| Arrow | 38.9 | 40–45 | ✓ |
| Frost | 66.0 | 60–70 | ✓ |
| Fire | **59.6** | 55–65 | ✓ |
| Lightning | 110.0 | 65–75 | −35 (still high) |
| Poison | **55.7** | 55–65 | ✓ |

### Tower Role Matrix

| Tower | Swarm | Tank/Armor | Fast | Flying | Boss |
|-------|-------|------------|------|--------|------|
| Arrow | B | C | A | **S** | C |
| Fire | **S** | C | C | F | B |
| Frost | B | C | **S** | C | A |
| Lightning | A | **S** | B | A | C |
| Poison | B | **S** | C | F | **S** |

S=Strong, A=Good, B=Average, C=Weak, F=Useless

---

*Last updated: v0.24.0 — Fire/Poison buff, FrozenKnight resist fix, Easy/Hard difficulty rebalance, Arrow PathB nerf, Skeleton Warrior HP, economy rebalance. Full framework analysis and action items: [[internal/balance/Game_Balance_System]].*
