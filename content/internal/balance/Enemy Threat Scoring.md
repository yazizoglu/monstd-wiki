---
title: Enemy Threat Scoring
tags: [internal, balance]
---

# Enemy Threat Scoring

Threat scoring system based on actual source code values. Full model: [[internal/balance/Balance Model]].

---

## Formula

```
ThreatScore = HP × (speed / 50) × abilityMult × resistMult
```

- **speed / 50**: Baseline 50 pt/s. Goblin (72 pt/s) = 1.44×, Twin Dragon (30 pt/s) = 0.60×
- **abilityMult**: flying=1.2, regenerating=1.2, other=1.0
- **resistMult**: single resist=1.3, double resist=1.5, triple resist=1.6–1.8

---

## Standard Enemy Threat Scores

| Enemy | HP | Speed | SpeedM | AbilM | ResistM | **Threat** | Trait |
|-------|-----|-------|--------|-------|---------|-----------|-------|
| [[Goblin]] | 60 | 72 | 1.44 | 1.0 | 1.0 | **86** | — |
| [[Plant\|Frost Plant]] | 140 | 38 | 0.76 | 1.0 | 1.3 | **138** | poisonResist |
| [[Imp]] | 130 | 70 | 1.40 | 1.2 | 1.0 | **218** | flying |
| [[Troll]] | 200 | 45 | 0.90 | 1.0 | 1.3 | **234** | armorPlated |
| [[Gnoll]] | 160 | 65 | 1.30 | 1.2 | 1.0 | **250** | regenerating |
| [[Orc]] | 240 | 52 | 1.04 | 1.0 | 1.3 | **325** | armorPlated |

> The 3.8× gap between Goblin (86) and Orc (325) means that an Orc wave without a Lightning Tower present is a critical deficit.

---

## Map 1 Boss Threat Scores (Cursed Wilds)

| Boss | Wave | HP | Speed | **Threat** | Traits |
|------|------|----|-------|-----------|--------|
| [[Ent]] | 5 | 480 | 28 | **349** | poisonResist |
| [[Golem]] | 10 | 900 | 38 | **1026** | armorPlated + poisonResist |
| [[Medusa]] | 15 | 1400 | 52 | **1456** | — |
| [[Crimson Stalker]] | 20 | 2400 | 48 | **2304** | — |
| [[Twin Dragon]] | 25 | 3800 | 30 | **3420** | fireImmune + armor (×0.55) |

---

## Map 2 Boss Threat Scores (Volcanic Inferno)

| Boss | Wave | HP | Speed | **Threat** | Traits |
|------|------|----|-------|-----------|--------|
| [[Lav Golem]] | 5 | 950 | 35 | **865** | fireImmune + armor |
| [[Rat King]] | 10 | 2100 | 52 | **2837** | poisonResist |
| [[Vampire]] | 15 | 3000 | 50 | **5070** | regenerating + iceImmune |
| [[Lizardman]] | 20 | 3300 | 45 | **3861** | armorPlated (×0.38) |
| [[Demon]] | 25 | 4600 | 28 | **4122** | fireImmune + lightningResist + armor |

---

## Map 3 Boss Threat Scores (Frozen Tundra)

| Boss | Wave | HP | Speed | **Threat** | Traits |
|------|------|----|-------|-----------|--------|
| [[Ice Golem]] | 5 | 1100 | 32 | **915** | iceImmune + armor |
| [[Frozen Knight]] | 10 | 1750 | 48 | **2688** | iceImmune + lightningResist + armor |
| [[Bosses/Skeleton Warrior\|Skeleton Warrior]] | 15 | 2800 | 46 | **3864** | armorPlated + poisonResist |
| [[Lich]] | 20 | 3600 | 34 | **3182** | iceImmune |
| [[Frostmourne Demon]] | 25 | 6000 | 26 | **5616** | iceImmune + lightningResist + armor |

---

## Calibration Targets

- Standard enemies: **80–350**
- Wave 5 boss: **350–1000**
- Wave 25 boss: **3000–6000**
- Vampire (Threat 5070) is the Map 2 W15 boss — high threat from the regenerating+iceImmune combo; without a Poison Tower this boss is nearly uncontainable.
- Skeleton Warrior (Threat 3864) is the Map 3 W15 boss — 2.6× higher than Medusa (1456); see [[internal/balance/Game_Balance_System]] for EHP analysis.

---

## Adding a New Enemy

1. Calculate threat score with the formula
2. Compare against enemies in the same map/wave tier
3. If threat too high: reduce HP or speed, or remove a trait
4. If threat too low: increase group count or raise stats
5. Playtest at the wave where it first appears

*Last updated: v0.22.0. Map 3 Wave 15: Vampire → Skeleton Warrior. Full formula and power model: [[internal/balance/Balance Model]], full master analysis: [[internal/balance/Game_Balance_System]].*
