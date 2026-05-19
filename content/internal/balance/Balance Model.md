---
title: Balance Model
tags: [internal, balance]
---

# Balance Model

Tüm değerler `TowerNode.swift` ve `EnemyNode.swift` kaynak kodundan alınmıştır. Bu belge oyunun matematiksel temelini tanımlar; rebalance kararları buraya dayanır.

---

## 1. Tower Power Modeli

### Formül

```
TowerPower = DPS × Coverage × Utility × Reliability
```

| Faktör | Tanım | Değer Örnekleri |
|--------|-------|----------------|
| **DPS** | baseDamage × baseFireRate | Kaynak koddan doğrudan |
| **Coverage** | Efektif hedef sayısı çarpanı | Single=1.0, AoE=1.5, Chain(3)=2.5, Spread=1.2 |
| **Utility** | Savaş dışı değer (slow, DoT kalıcılığı) | Frost slow=2.0, Poison DoT=1.3, Fire burn=1.1 |
| **Reliability** | Hedef tutma tutarlılığı | Yüksek range/rate=1.2, Düşük fire rate=0.7 |

### Hesaplanmış Tower Power (base stats — v0.22.0)

| Tower | Damage | FireRate | DPS | Coverage | Utility | Reliability | **Power** | Hedef |
|-------|--------|----------|-----|----------|---------|-------------|-----------|-------|
| Arrow | 18 | 1.8/s | 32.4 | 1.0 | 1.0 | 1.2 | **38.9** | 40–45 ✓ |
| Frost | 30 | 1.1/s | 33.0 | 1.0 | 2.0 | 1.0 | **66.0** | 60–70 ✓ |
| Fire | 50 | **0.85/s** | **42.5** | 1.5 | 1.1 | 0.85 | **59.6** | 55–65 ✓ |
| Lightning | 40 | 1.0/s | 40.0 | 2.5 | 1.0 | 1.1 | **110.0** | 65–75 ← **fazla** |
| Poison | **36** | 1.1/s | **39.6** | 1.2 | 1.3 | 0.9 | **55.7** | 55–65 ✓ |

> **Not (v0.21.0 nerf):** Lightning base damage 48→40, fireRate 1.1→1.0, chain default 2→1 bounce. Power 145→110. Hâlâ hedefin üzerinde; Lv5 analizi: [[internal/balance/Game_Balance_System]]
> **Not (v0.22.0 buff):** Fire fireRate 0.7→0.85, Poison baseDamage 30→36. Her ikisi de hedef aralığına girdi.

---

## 2. Enemy Threat Score Modeli

### Formül

```
ThreatScore = HP × (speed / 50) × abilityMult × resistMult
```

| Faktör | Tanım |
|--------|-------|
| **HP** | Baz can (difficulty modifier öncesi) |
| **speed / 50** | Hız normalizer (50 pt/s = baseline) |
| **abilityMult** | Özel yeteneğin tehdit katkısı (flying, regen) |
| **resistMult** | Kaç tower'ı etkisizleştirdiğine göre ağırlık |

`abilityMult` referans değerleri:
- Uçan (flying): 1.2 — sadece 2/5 tower hedefleyebilir
- Regen: 1.2 — hasar kaybını geri alıyor, burst DPS gerekiyor

`resistMult` referans değerleri:
- Tek resist/immunity: 1.3
- Çift resist/immunity: 1.5
- Üçlü resist/immunity: 1.6–1.8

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
| Frozen Knight | 10 | 1750 | 48 | 0.96 | 1.0 | **1.3** | **2184** | iceImmune (lightningResist kaldırıldı v0.22) |
| Vampire | 15 | 3000 | 50 | 1.00 | 1.3 | 1.3 | **5070** | regenerating + iceImmune |
| Lich | 20 | 3600 | 34 | 0.68 | 1.0 | 1.3 | **3182** | iceImmune |
| Frostmourne Demon | 25 | 6000 | 26 | 0.52 | 1.0 | 1.8 | **5616** | iceImmune + lightningResist + armor |

---

## 3. Resist → Efektif DPS Tablosu

Base DPS değerleri (kaynak koddan):

| Tower | Base DPS | vs None | vs Armored | vs Flying | vs fireImmune | vs iceImmune | vs lightningResist | vs poisonResist | vs Regen |
|-------|----------|---------|-----------|-----------|---------------|--------------|--------------------|-----------------|----------|
| Arrow | 32.4 | 32.4 | **21.1** | **42.1** | 32.4 | 32.4 | 32.4 | 32.4 | 32.4 |
| Frost | 33.0 | 33.0 | 33.0 | — | **49.5** | **8.3** | 33.0 | 33.0 | 33.0 |
| Fire | **42.5** | 42.5 | 42.5 | — | **10.6** | **78.6** | 42.5 | 42.5 | 42.5 |
| Lightning | 40.0 | 40.0 | **70.0** | 40.0 | 40.0 | **24.0** | **12.0** | 40.0 | 40.0 |
| Poison | **39.6** | 39.6 | 39.6 | — | 39.6 | 39.6 | 39.6 | **9.9** | **79.2** |

> **Kritik:** Lightning Armored'a karşı 70.0 DPS çıkarıyor. Arrow'un (21.1) 3.3×'i. Bu, Lightning'i armor meta'sında vazgeçilmez kılıyor.

> **Kritik:** Frostmourne Demon'a karşı aktif olan tower'lar: Fire(10.6→AoE ile daha katkılı) + Poison(39.6) + Arrow(32.4) = genel dağılım iyileşti. Lightning(12.0) ve Frost(8.3) hâlâ pratikte etkisiz bu bossa karşı.

---

## 4. Wave Threat Budget (Map 1 — Cursed Wilds)

Tahmini wave budget. Her wave için: `Σ(düşman threat × düşman sayısı)`.

| Wave | Düşman Sayısı | Ort. Threat/düşman | Toplam Normal | Boss Threat | **Wave Toplam** |
|------|---------------|-------------------|---------------|-------------|-----------------|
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

> Boss wave'lerde threat, normal wave threat'in **üzerine** ekleniyor. Wave 25'te boss+normal toplam ~9400 — wave 1'in **27×'i**.

---

## 5. Difficulty Scaling Analizi

### Mevcut Modifierlar

| Difficulty | HP Mult | Spawn Interval | Wave Bonus Mult | Start Gold | Lives |
|------------|---------|----------------|-----------------|------------|-------|
| Easy | ×0.70 | 1.00s | ×1.30 | 130g | 30 |
| Normal | ×1.00 | 0.70s | ×1.0 | 95g | 20 |
| Hard | ×1.50 | 0.62s | ×0.75 | 75g | 15 |

> v0.22.0 değişiklikleri: Easy HP 0.65→0.70 (çok ezici idi), Easy wavebonus 1.4→1.30, Hard HP 1.40→1.50, Hard spawn 0.52→0.62s (0.52 çok agresifti), Hard wavebonus 0.70→0.75.

### Net Tehdit Farkı (Hard vs Normal)

```
Threat(Hard) / Threat(Normal) = HP×1.50 × (spawnInterval_Normal / spawnInterval_Hard)
                               = 1.50 × (0.70 / 0.62)
                               = 1.50 × 1.13
                               ≈ 1.69×
```

Hard modunda tehdit ~%69 artıyor. Gelir ise wave bonus ×0.75 ve start gold 75g → yaklaşık %18 azalıyor.

**Sonuç:** Hard'da ~1.7× tehdit, ~%82 gelir = net ~2× daha zor. Eski sistemin 2.5×'inden daha erişilebilir.

---

## 6. Tespit Edilen İmbalanslar

### I. Lightning Tower (v0.21.0 sonrası durum)

| Metrik | Eski (v0.19) | Güncel (v0.22) | Hedef |
|--------|-------------|---------------|-------|
| Base Power | 145.2 | 110.0 | 65–75 |
| Base Damage | 48 | **40** | — |
| Base Fire Rate | 1.1/s | **1.0/s** | — |
| Default chain bounces | 2 | **1** | — |
| Chain damage fall-off | — | **×0.7/bounce** | — |

Nerf sonrası base Power 110 → hâlâ hedef 65–75'in üstünde. Max level (Lv5) analizi ve Arrow PathB dengesizliği için bkz. [[internal/balance/Game_Balance_System]].

### II. Fire Tower underpowered ✅ ÇÖZÜLDÜ (v0.22.0)

| Metrik | Önceki | Sonraki |
|--------|--------|---------|
| Base Power | 40.4 | **59.6** |
| Fire rate | 0.7/s | **0.85/s** |
| Base DPS | 35.0 | **42.5** |

baseFireRate 0.7→0.85 ile Power 59.6'ya ulaştı, hedef 55–65 aralığında ✓

### III. Poison Tower underpowered ✅ ÇÖZÜLDÜ (v0.22.0)

| Metrik | Önceki | Sonraki |
|--------|--------|---------|
| Base Power | 46.3 | **55.7** |
| baseDamage | 30 | **36** |
| Base DPS | 33.0 | **39.6** |
| vs Regenerating | 49.5 DPS | **79.2 DPS** |

baseDamage 30→36 ile Power 55.7'ye ulaştı, hedef 55–65 aralığında ✓. Regen counter rolü önemli ölçüde güçlendi.

### IV. FrozenKnight dual-resist ✅ ÇÖZÜLDÜ (v0.22.0)

iceImmune (×0.60) + lightningResist (×0.30) = ×0.18 efektif lightning (82% resist) stacking, pratik olarak kullanılamaz.

**Uygulanan fix:** FrozenKnight traits: `[.iceImmune, .lightningResist]` → `[.iceImmune]`. ResistM 1.6→1.3, Threat 2688→2184.
FrostmournDemon (final boss) dual-resist koruyor — son boss için bu seviye kısıtlama tasarım gereği.

### V. Boss resist duvarı çok sert (Map 3)

Frostmourne Demon'a karşı aktif tower sayısı: 2/5 (Fire + Poison). Lightning ve Frost pratikte etkisiz.

**Rebalance önerisi (opsiyonel):**
- `lightningResist` multiplier: ×0.30 → ×0.45 (hâlâ %55 ceza, Lightning kısmen katkı sağlar)
- `fireImmune` multiplier: ×0.25 → ×0.35 (hâlâ %65 ceza, "sıfır hasar" hissi gider)

---

## Hedef Tower Power ve Role Matrix

### Hedef Power Değerleri

| Tower | Şu an | Hedef | Delta |
|-------|-------|-------|-------|
| Arrow | 38.9 | 40–45 | ✓ |
| Frost | 66.0 | 60–70 | ✓ |
| Fire | **59.6** | 55–65 | ✓ |
| Lightning | 110.0 | 65–75 | −35 (hâlâ yüksek) |
| Poison | **55.7** | 55–65 | ✓ |

### Tower Role Matrix

| Tower | Swarm | Tank/Armor | Fast | Flying | Boss |
|-------|-------|------------|------|--------|------|
| Arrow | B | C | A | **S** | C |
| Fire | **S** | C | C | F | B |
| Frost | B | C | **S** | C | A |
| Lightning | A | **S** | B | A | C |
| Poison | B | **S** | C | F | **S** |

S=Güçlü, A=İyi, B=Normal, C=Zayıf, F=İşe yaramaz

---

*Son güncelleme: v0.22.0 — Fire/Poison buff, FrozenKnight resist fix, Easy/Hard difficulty rebalance, Arrow PathB nerf, Skeleton Warrior HP. Tam çatı analizi ve action items için bkz. [[internal/balance/Game_Balance_System]].*
