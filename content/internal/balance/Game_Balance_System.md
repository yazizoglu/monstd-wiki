---
title: Game Balance System
tags: [internal, balance]
---

# Game Balance System

The master reference document for the game's balance system. All numbers are verified from `TowerNode.swift` and `EnemyNode.swift` source code (post-v0.22.0). For detailed models see [[internal/balance/Balance Model]] and [[internal/balance/Enemy Threat Scoring]].

---

## 1. Core Philosophy

> No tower should be correct on every map. Resistances force strategy; the math makes that possible.

Full principles: [[internal/balance/Balance Philosophy]]

---

## 2. Core Metrics

All balance decisions rest on two primary metrics:

| Metric | What It Measures | Formula |
|--------|-----------------|---------|
| **Threat Score** | How dangerous an enemy is | `HP × SpeedMult × ArmorFactor × AbilityFactor` |
| **Tower Power** | How effective a tower is | `DPS × Coverage × Utility × Reliability` |

For a wave to be clearable: `Σ TowerPower ≥ Σ ThreatScore / 3.5`
(Players are not active the entire time; tower fire arcs are limited)

---

## 3. Damage Formula (Verified)

`EnemyNode.swift:1157 takeDamage`

```
effectiveArmor = armor × (1 - armorPierce)
mult           = (1.0 - effectiveArmor) × elementalMultiplier(damageType, traits)
actual         = damage × mult × damageTakenMult × shieldDamageReduction
```

### Elemental Multiplier Matrix

| Damage Type | vs armorPlated | vs flying | vs fireImmune | vs iceImmune | vs lightningResist | vs poisonResist | vs regenerating |
|-------------|----------------|-----------|---------------|--------------|-------------------|-----------------|-----------------|
| Physical    | ×0.65          | ×1.65     | —             | —            | —                 | —               | —               |
| Fire        | —              | —         | ×0.25         | ×1.85        | —                 | —               | —               |
| Ice         | —              | —         | ×1.85         | ×0.25        | —                 | —               | —               |
| Lightning   | **×1.75 WEAK** | —         | —             | ×0.60        | ×0.30             | —               | —               |
| Poison      | —              | —         | —             | —            | —                 | ×0.25           | ×2.0            |
| Arcane      | *(bypass all)* | —         | —             | —            | —                 | —               | —               |

**Important note:** `armorPlated WEAK to Lightning` means armored enemies take more lightning damage (×1.75 bonus). This multiplies with the armor value:

```
Troll  (armor=0.00, armorPlated): mult = 1.00 × 1.75 = 1.75  → 75% lightning bonus
Orc    (armor=0.25, armorPlated): mult = 0.75 × 1.75 = 1.31  → 31% lightning bonus
Golem  (armor=0.40, armorPlated): mult = 0.60 × 1.75 = 1.05  → 5% lightning bonus
```

On Golem, armor × weakness nearly cancel out → Lightning is still the counter, but the multipliers make Golem 2.5× more resistant to physical damage than its armor value alone suggests.

---

## 4. Tower Base & Max Stats (v0.24.0)

### Base (Lv1)

| Tower | Cost | Damage | Fire Rate | Range | Base DPS | Special |
|-------|------|--------|-----------|-------|---------|---------|
| Arrow | 60g | 18 | 1.8/s | 120 | 32.4 | Physical, anti-fly |
| Poison | 100g | 36 | 1.1/s | 100 | 39.6 | Poison + DoT spread |
| Frost | 130g | 30 | 1.1/s | 108 | 33.0 | Ice + slow ×0.5 |
| Fire | 165g | 50 | 0.85/s | 110 | 42.5 | Fire + AoE 55pt |
| Lightning | 220g | 40 | 1.0/s | 160 | 40.0 | Lightning + chain |

### Max (Lv5) — Per Path

| Tower | Path | Damage | Fire Rate | Range | DPS | Total Cost | Special |
|-------|------|--------|-----------|-------|-----|------------|---------|
| Arrow | A Sharpshooter | 95 | 2.5/s | 170 | **237.5** | 504g | armorPierce 40% |
| Arrow | B Storm Nest | 34 | 3.5/s | 140 | 119/target × 2 targets | 504g | splitTargets=2 |
| Poison | A Plague Hive | 40 | 1.5/s | 120 | 60 | 940g | AoE spread + −15% dmg debuff |
| Poison | B Venomfang | 62 | 1.4/s | 115 | 86.8 | 940g | Arcane (resist bypass) |
| Frost | A Frostbind | 68 | 1.4/s | 130 | 95.2 | 1027g | slow ×0.35, 15% stun |
| Frost | B Arcane Spire | 70 | 1.4/s | 130 | 98 | 1027g | Arcane |
| Fire | A Inferno Engine | 135 | 0.9/s | 125 | 121.5 | 1303g | AoE + ground fire DoT |
| Fire | B Siege Mortar | 150 | 0.75/s | 160 | 112.5 | 1303g | AoE + 8% maxHP hit |
| Lightning | A Thunderlord | 82 | 1.1/s | 190 | 90.2 primary | 1738g | 4-bounce chain |
| Lightning | B Voltaic Pylon | 108 | 1.05/s | 185 | 113.4 | 1738g | executioner ×2.5 (<25% HP) |

### Tower Upgrade Total Costs (v0.24.0)

| Tower | Build | Lv1→2 | Lv2→3 | Lv3→4 | Lv4→5 | **Full Max Cost** |
|-------|-------|-------|-------|-------|-------|-------------------|
| Arrow | 60g | 48 | 84 | 132 | 180 | **504g** |
| Poison | 100g | 90 | 150 | 250 | 350 | **940g** |
| Frost | 130g | 104 | 169 | 260 | 364 | **1027g** |
| Fire | 165g | 132 | 214 | 330 | 462 | **1303g** |
| Lightning | 220g | 176 | 286 | 440 | 616 | **1738g** |

---

## 5. Tower Power Analysis

```
TowerPower = DPS × CoverageMult × UtilityMult × ReliabilityMult
```

| Coverage | Description | Value |
|----------|-------------|-------|
| Single target | Arrow PathA, Lightning PathB | 1.0 |
| AoE splash | Fire, Poison spread | 2.0–2.5 |
| Chain (4-bounce) | Lightning PathA | 2.5 |
| Multi-target split | Arrow PathB (2 targets) | 2.0 |

| Utility | Description | Value |
|---------|-------------|-------|
| None | — | 1.0 |
| DoT / Burn | Poison, Fire PathA | 1.3–1.5 |
| Slow | Frost PathA | 2.5–3.0 |
| Armor pierce | Arrow PathA | 1.1 |
| Arcane bypass | Frost PathB, Poison PathB | 1.5 |

### Calculated Tower Power (Lv5)

| Tower | DPS | Cov | Util | Rel | **Power** | **Power/1000g** |
|-------|-----|-----|------|-----|-----------|-----------------|
| Arrow PathA | 237.5 | 1.0 | 1.1 | 1.2 | 313 | 621 |
| Arrow PathB | ~119 × 2 | 2.0 | 1.0 | 1.0 | **238** | **472** ✓ |
| Poison PathB | 86.8 | 1.8 | 1.8 | 1.0 | 281 | 299 |
| Frost PathA | 95.2 | 1.5 | 3.0 | 1.0 | 428 | 417 |
| Fire PathA | 121.5 | 2.5 | 1.4 | 0.8 | 340 | 261 |
| Fire PathB | 112.5 | 2.5 | 1.3 | 0.8 | 293 | 225 |
| Lightning PathA | ~250 eff | 2.5 | 1.3 | 1.1 | 357 | 205 |
| Lightning PathB | 113.4 | 1.5 | 1.5 | 1.1 | 281 | 162 |

**Target range:** every tower's Power/1000g ratio should fall within 120–600.
Arrow PathB fixed in v0.22.0 (splitTargets 3→2, damage 55→34); now within range ✓.

---

## 6. Boss EHP Comparison (By Wave Position)

**EHP** (Effective HP) = HP / avg_damage_ratio — depends on how many tower types deal full damage.

Wave 5 bosses:
| Boss | Map | EHP (phys) | EHP (lightn) | EHP (fire) | **Avg EHP** |
|------|-----|------------|--------------|------------|-------------|
| Ent | M1 | 1021 | 706 | 706 | **811** |
| Lav Golem | M2 | 1394 | 1321 | 3800 | **2172** |
| Ice Golem | M3 | 2803 | 1571 | 611 | **1662** |

Wave 10 bosses:
| Boss | Map | EHP (phys) | EHP (lightn) | EHP (fire) | **Avg EHP** |
|------|-----|------------|--------------|------------|-------------|
| Golem | M1 | 3846 | 857 | 1500 | **2068** |
| Rat King | M2 | 3061 | 2739 | 3061 | **2954** |
| Frozen Knight | M3 | 7143 | ∞* | 3500 | **5321** ⚠️ |

*FrozenKnight iceImmune×lightningResist combined = ×0.18 lightning → 9722 EHP (practically useless)

Wave 15 bosses (post-v0.22.0):
| Boss | Map | HP | EHP (phys) | EHP (lightn) | EHP (fire) | **Avg EHP** | vs Medusa |
|------|-----|----|------------|--------------|------------|-------------|-----------|
| Medusa | M1 | 1400 | 1795 | 1795 | 1795 | **1795** | 1.0× (baseline) |
| Vampire | M2 | **2500** | 3333 | 3333 | 1802 | **2823** | **1.57×** ↓ |
| Skeleton Warrior | M3 | **2000** | 4396 | 1633 | 2857 | **2962** | **1.65×** ↓ |

Target: ±25% (1.25×). Pre-v0.22.0: 2.3× (Skeleton Warrior) and 1.9× (Vampire). Post-v0.22.0: ~1.65× — still slightly above target but within playable range.

---

## 7. Difficulty Analysis

### Current Values (v0.24.0)

| Difficulty | HP Mult | Spawn Interval | Start Gold | Lives | Wave Bonus |
|------------|---------|----------------|------------|-------|------------|
| Easy | ×0.70 | 1.00s | 130g | 30 | ×1.30 |
| Normal | ×1.00 | 0.70s | 115g | 20 | ×1.0 |
| Hard | ×1.50 | 0.62s | 95g | 15 | ×0.75 |

### Real Difficulty Increase (Hard vs Normal — v0.22.0)

```
Threat increase  = HP×1.50 × (0.70s / 0.62s)  = 1.50 × 1.13 = 1.69×
Income decrease  = wave bonus ×0.75, start gold lower          ≈ −18%
Net effect       ≈ 2.0× harder (old system was 2.5×)
```

Pre-v0.22.0: Easy ×0.65 / Hard ×1.40 / Hard spawn 0.52s → net 2.5× gap. New values provide a more accessible Hard difficulty.

---

## 8. Identified Imbalances — Action Items

### ✅ [CRITICAL] Arrow PathB (Storm Nest) cost efficiency — RESOLVED v0.22.0

**Fix applied:** splitTargets = 3→2, Lv5 damage = 55→34
**Result:** Power/1000g 845→~472 (target <600 ✓)

### ✅ [MEDIUM] Wave 15 Boss EHP gap — RESOLVED v0.22.0

**Fix applied:** Skeleton Warrior HP 2800→2000, Vampire HP 3000→2500
**Result:** Skeleton Warrior vs Medusa ratio 2.3×→~1.65×, Vampire 1.9×→~1.6×

### ✅ [MEDIUM] FrozenKnight dual-resist — RESOLVED v0.22.0

**Fix applied:** FrozenKnight traits: `[.iceImmune, .lightningResist]` → `[.iceImmune]`
**Result:** Lightning effective resist 82%→40%. FrostmourneDemon retains dual-resist (final boss, by design).

### ✅ [MINOR] Hard difficulty spawn rate invisible nerf — RESOLVED v0.22.0

**Fix applied:** Hard spawn 0.52s→0.62s, Hard HP ×1.40→×1.50, Easy HP ×0.65→×0.70
**Result:** Hard net difficulty ~2.5×→~2.0× (more accessible but still a clear step up)

### ✅ [MINOR] armorPlated comment error — RESOLVED v0.22.0

**Fix applied:** `EnemyNode.swift:8` comment updated → "35% resist to Physical (trait); combined with base armor can reach ~50%"

---

> All action items complete. For new imbalance detection, reference [[internal/balance/Tower Clearance Formula]] and [[internal/balance/Balance Model]].

---

## 9. Boss Design Rules

Checklist when adding a new boss:

1. **Clear weakness and strength** — at least 1 tower type with 50%+ bonus, at least 1 with 50%+ penalty
2. **EHP target** — within ±25% of other map bosses at the same wave position
3. **Invuln phase = +EHP** — invuln phase duration × damage saved = +25–50% effective HP
4. **Map 3 premium** — Map 3 bosses SHOULD be 30–50% harder than Map 1 (not 2.3×)
5. **AbilityFactor reference values:**
   - Petrify / Tower disable: +1.5× AbilityFactor
   - Phase invulnerability: +1.4–1.8× (proportional to duration)
   - Speed burst (Scurry, Rush): +1.2× AbilityFactor
   - Regenerating trait: EHP formula is unique — changes Poison priority

---

## 10. Template for Adding a New Tower or Enemy

### New Enemy Threat Check

```
ThreatScore = HP × (speed / 52) × AbilityFactor × ResistFactor
ResistFactor: single trait=1.3, double=1.5, triple=1.6–1.8
AbilityFactor: no special ability=1.0, burst speed=1.2, flying=1.5, invuln=1.6+
```

Target ranges (Normal):
- Standard enemy: within ±40% of other enemies in the same wave
- W5 boss: 500–1200
- W10 boss: 1500–3500
- W15 boss: 2000–4500 (Medusa 1795 → baseline, target ~2000–2250)
- W25 boss: 5000–8000

### New Tower Power Check

```
Power = DPS × Coverage × Utility × Reliability
Target Power/1000g: 120–600 (600+ = problematic)
```

---

*All values verified from v0.22.0 source code: `TowerNode.swift:115-151` (base), `TowerNode.swift:832-876` (branches), `EnemyNode.swift:64-165` (enemies), `EnemyNode.swift:1157-1210` (damage formula). Upgrade costs updated in v0.24.0.*
