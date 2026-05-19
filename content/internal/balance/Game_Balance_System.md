---
title: Game Balance System
tags: [internal, balance]
---

# Game Balance System

Oyunun tüm balance sisteminin çatı belgesi. Sayılar `TowerNode.swift` ve `EnemyNode.swift` kaynak kodundan doğrulanmıştır (v0.22.0 sonrası). Detaylı modeller için bkz. [[internal/balance/Balance Model]] ve [[internal/balance/Enemy Threat Scoring]].

---

## 1. Çekirdek Felsefe

> Her kule, her haritada doğru olmamalı. Dirençler stratejiyi zorlar; matematiksel denge bunu mümkün kılar.

Tam liste: [[internal/balance/Balance Philosophy]]

---

## 2. Temel Birimler

Tüm balance kararları iki temel metriğe oturur:

| Metrik | Ne Ölçer | Formül |
|--------|----------|--------|
| **Threat Score** | Bir düşmanın ne kadar tehlikeli olduğu | `HP × SpeedMult × ArmorFactor × AbilityFactor` |
| **Tower Power** | Bir kulenin ne kadar etkili olduğu | `DPS × Coverage × Utility × Reliability` |

Bir wave'in geçilebilmesi için: `Σ TowerPower ≥ Σ ThreatScore / 3.5`  
(Oyuncu tüm süreyi aktif değil, kulelerin ateş yelpazesi sınırlı)

---

## 3. Hasar Formülü (Doğrulanmış)

`EnemyNode.swift:1157 takeDamage`

```
effectiveArmor = armor × (1 - armorPierce)
mult           = (1.0 - effectiveArmor) × elementalMultiplier(damageType, traits)
actual         = damage × mult × damageTakenMult × shieldDamageReduction
```

### Elemental Çarpan Matrisi

| Hasar Tipi | vs armorPlated | vs flying | vs fireImmune | vs iceImmune | vs lightningResist | vs poisonResist | vs regenerating |
|------------|----------------|-----------|---------------|--------------|-------------------|-----------------|-----------------|
| Physical   | ×0.65          | ×1.65     | —             | —            | —                 | —               | —               |
| Fire       | —              | —         | ×0.25         | ×1.85        | —                 | —               | —               |
| Ice        | —              | —         | ×1.85         | ×0.25        | —                 | —               | —               |
| Lightning  | **×1.75 WEAK** | —         | —             | ×0.60        | ×0.30             | —               | —               |
| Poison     | —              | —         | —             | —            | —                 | ×0.25           | ×2.0            |
| Arcane     | *(bypass all)* | —         | —             | —            | —                 | —               | —               |

**Önemli not:** `armorPlated WEAK to Lightning` = armorPlated düşmanlar lightning hasarına karşı zayıftır (×1.75 daha fazla alır). Bu armor value ile çarpar:

```
Troll  (armor=0.00, armorPlated): mult = 1.00 × 1.75 = 1.75  → %75 bonus lightning
Orc    (armor=0.25, armorPlated): mult = 0.75 × 1.75 = 1.31  → %31 bonus lightning
Golem  (armor=0.40, armorPlated): mult = 0.60 × 1.75 = 1.05  → %5 bonus lightning
```

Golem'de armor × weakness birbirini hemen hemen iptal eder → Lightning hâlâ counter ama çarpanlar Golem'i fiziksel hasara karşı 2.5× daha dayanıklı yapıyor.

---

## 4. Tower Base & Max Stats (v0.22.0)

### Base (Lv1)

| Kule | Maliyet | Hasar | Ateş Hızı | Menzil | Baz DPS | Özellik |
|------|---------|-------|-----------|--------|---------|---------|
| Arrow | 60g | 18 | 1.8/s | 120 | 32.4 | Physical, anti-fly |
| Poison | 95g | 30 | 1.1/s | 100 | 33 | Poison + DoT spread |
| Magic | 125g | 30 | 1.1/s | 108 | 33 | Ice + slow ×0.5 |
| Fire | 165g | 50 | 0.7/s | 110 | 35 | Fire + AoE 55pt |
| Lightning | 210g | 40 | 1.0/s | 160 | 40 | Lightning + chain |

### Max (Lv5) — Her Path

| Kule | Path | Hasar | Ateş Hızı | Menzil | DPS | Toplam Maliyet | Özellik |
|------|------|-------|-----------|--------|-----|----------------|---------|
| Arrow | A Sharpshooter | 95 | 2.5/s | 170 | **237.5** | 684g | armorPierce 40% |
| Arrow | B Storm Nest | 55 | 3.5/s | 140 | 192.5/hedef × 3 hedef | 684g | ⚠️ splitTargets=3 |
| Poison | A Plague Hive | 40 | 1.5/s | 120 | 60 | 862g | AoE spread + -%15 dmg debuff |
| Poison | B Venomfang | 62 | 1.4/s | 115 | 86.8 | 862g | Arcane (resist bypass) |
| Magic | A Frostbind | 68 | 1.4/s | 130 | 95.2 | 1786g | slow ×0.35, %15 stun |
| Magic | B Arcane Spire | 70 | 1.4/s | 130 | 98 | 1786g | Arcane |
| Fire | A Inferno Engine | 135 | 0.9/s | 125 | 121.5 | 2358g | AoE + ground fire DoT |
| Fire | B Siege Mortar | 150 | 0.75/s | 160 | 112.5 | 2358g | AoE + %8 maxHP hit |
| Lightning | A Thunderlord | 82 | 1.1/s | 190 | 90.2 primary | 3003g | 4-bounce chain |
| Lightning | B Voltaic Pylon | 108 | 1.05/s | 185 | 113.4 | 3003g | executioner ×2.5 (<25% HP) |

### Kule Yükseltme Toplam Maliyeti

| Kule | Satın Alma | Lv1→2 | Lv2→3 | Lv3→4 | Lv4→5 | **Tam Max Maliyet** |
|------|-----------|-------|-------|-------|-------|---------------------|
| Arrow | 60g | 72 | 120 | 180 | 252 | **684g** |
| Poison | 95g | 133 | 218 | 332 | 475 | **1253g** |
| Magic | 125g | 187 | 312 | 475 | 687 | **1786g** |
| Fire | 165g | 247 | 412 | 627 | 907 | **2358g** |
| Lightning | 210g | 315 | 525 | 798 | 1155 | **3003g** |

---

## 5. Tower Power Analizi

```
TowerPower = DPS × CoverageMult × UtilityMult × ReliabilityMult
```

| Coverage | Açıklama | Değer |
|----------|----------|-------|
| Tek hedef | Arrow PathA, Lightning PathB | 1.0 |
| AoE splash | Fire, Poison spread | 2.0–2.5 |
| Chain (4-bounce) | Lightning PathA | 2.5 |
| Multi-target split | Arrow PathB (3 hedef) | 3.0 |

| Utility | Açıklama | Değer |
|---------|----------|-------|
| Yok | — | 1.0 |
| DoT / Burn | Poison, Fire PathA | 1.3–1.5 |
| Slow | Magic PathA | 2.5–3.0 |
| Armor pierce | Arrow PathA | 1.1 |
| Arcane bypass | Magic PathB, Poison PathB | 1.5 |

### Hesaplanmış Tower Power (Lv5)

| Kule | DPS | Cov | Util | Rel | **Power** | **Power/1000g** |
|------|-----|-----|------|-----|-----------|-----------------|
| Arrow PathA | 237.5 | 1.0 | 1.1 | 1.2 | 313 | 458 |
| Arrow PathB | ~192 × 3 | 3.0 | 1.0 | 1.0 | **578** | **845** ⚠️ |
| Poison PathB | 86.8 | 1.8 | 1.8 | 1.0 | 281 | 224 |
| Magic PathA | 95.2 | 1.5 | 3.0 | 1.0 | 428 | 240 |
| Fire PathA | 121.5 | 2.5 | 1.4 | 0.8 | 340 | 144 |
| Fire PathB | 112.5 | 2.5 | 1.3 | 0.8 | 293 | 124 |
| Lightning PathA | ~250 eff | 2.5 | 1.3 | 1.1 | 357 | 119 |
| Lightning PathB | 113.4 | 1.5 | 1.5 | 1.1 | 281 | 94 |

**Hedef aralık:** her kulenin Power/1000g oranı 120–500 içinde olmalı.  
Arrow PathB'nin 845 değeri bu bandın 1.7–7× üstünde. 

---

## 6. Boss EHP Karşılaştırması (Wave Pozisyonu Başına)

**EHP** (Efektif HP) = HP / ortalama_hasar_oranı — kaç kule türü etkili olduğuna bağlı

Wave 5 bossları:
| Boss | Map | EHP (phys) | EHP (lightn) | EHP (fire) | **Ort. EHP** |
|------|-----|------------|--------------|------------|--------------|
| Ent | M1 | 1021 | 706 | 706 | **811** |
| Lav Golem | M2 | 1394 | 1321 | 3800 | **2172** |
| Ice Golem | M3 | 2803 | 1571 | 611 | **1662** |

Wave 10 bossları:
| Boss | Map | EHP (phys) | EHP (lightn) | EHP (fire) | **Ort. EHP** |
|------|-----|------------|--------------|------------|--------------|
| Golem | M1 | 3846 | 857 | 1500 | **2068** |
| Rat King | M2 | 3061 | 2739 | 3061 | **2954** |
| Frozen Knight | M3 | 7143 | ∞* | 3500 | **5321** ⚠️ |

*FrozenKnight iceImmune×lightningResist birlikte = ×0.18 lightning → 9722 EHP (pratikte işe yaramaz)

Wave 15 bossları — **en kritik dengesizlik:**
| Boss | Map | EHP (phys) | EHP (lightn) | EHP (fire) | **Ort. EHP** | Medusa'ya oran |
|------|-----|------------|--------------|------------|--------------|----------------|
| Medusa | M1 | 1795 | 1795 | 1795 | **1795** | 1.0× (baseline) |
| Vampire | M2 | 4000 | 4000 | 2162 | **3387** | **1.9×** |
| Skeleton Warrior | M3 | 6154 | 2286 | 4000 | **4147** | **2.3×** ⚠️ |

Hedef: aynı wave pozisyonundaki bosslar ±25% EHP içinde olmalı (1.25× max).  
Şu an W15 aralığı: 1× → 2.3× → bu 2.3 katı fazla.

---

## 7. Difficulty Analizi

### Mevcut Değerler

| Difficulty | HP Çarpanı | Spawn Aralığı | Başlangıç Altını | Can | Wave Bonus |
|------------|-----------|--------------|-----------------|-----|------------|
| Easy | ×0.65 | 1.00s | 130g | 30 | ×1.4 |
| Normal | ×1.00 | 0.70s | 95g | 20 | ×1.0 |
| Hard | ×1.40 | 0.52s | 75g | 15 | ×0.70 |

### Gerçek Zorluk Artışı (Hard vs Normal)

```
Tehdit artışı  = HP×1.40 × (0.70s/0.52s)  = 1.40 × 1.35 = 1.89×
Gelir azalışı  = wave bonus ×0.70, start gold −21%     ≈ −25%
Net etki       ≈ 2.5× daha zor
```

Hard modunda spawn hızı artışı (0.52s) oyuncuya gösterilmiyor — UI sadece HP artışını ima ediyor. Bu, beklenti yönetimini bozuyor.

### Önerilen Değerler

| Difficulty | HP | Speed (enemy move) | Spawn Aralığı | Reward Çarpanı |
|------------|----|--------------------|--------------|----------------|
| Easy | ×0.65 | ×0.95 (hafif yavaş) | 0.95s | ×1.15 |
| Normal | ×1.00 | ×1.00 | 0.70s | ×1.00 |
| Hard | ×1.20 | ×1.10 (hız artar) | 0.62s | ×0.90 |

Değişiklikler: Hard HP ×1.40→×1.20 (spawn rate farkı kompanse edildi), enemy speed Hard'da +%10, oyuncunun gördüğü değişiklik.

---

## 8. Tespit Edilen Dengesizlikler — Action Items

### [KRİTİK] Arrow PathB (Storm Nest) maliyet verimliliği

**Durum:** Power/1000g = 845, Lightning PathA = 119 → 7.1× fark  
**Kök neden:** splitTargets=3 + ateşHızı=3.5/s → 3 hedefe eşzamanlı 192.5 DPS, toplam 578 efektif  
**Seçenek A** (tercih): splitTargets = 3→2, damage = 55→50  
**Seçenek B**: Lv3-5 upgrade maliyetlerini 1.5× artır  
**Etki:** En ucuz kulenin swarm temizleme dominansı kırılır

### [ORTA] Wave 15 Boss EHP farkı

**Durum:** Medusa 1795 EHP, Skeleton Warrior 4147 EHP → 2.3× fark  
**Kök neden:** Skeleton Warrior'ın hem 2800 HP hem armorPlated trait'i var  
**Seçenek A** (tercih): Skeleton Warrior HP 2800→2000  
**Seçenek B**: armorPlated trait kaldır, sadece armor=0.30 kalsın  
**Seçenek A formülü:** 2000 × 0.70 × 0.65 = 910 phys EHP → Medusa ile daha dengeli

### [ORTA] FrozenKnight ve Frostmourn Demon çift direnç sorunu

**Durum:** iceImmune × lightningResist = ×0.60 × ×0.30 = ×0.18 lightning (82% resist!)  
**Sonuç:** Lightning pratikte kullanılamaz, sadece Fire + Physical + Arcane etkili  
**Seçenek A** (tercih): FrozenKnight'tan lightningResist kaldır (iceImmune yeterli)  
**Seçenek B**: lightning vs iceImmune ×0.60→×0.75 (daha az sert)  
**Etki:** Map3'te build çeşitliliği artar

### [KÜÇÜK] Hard difficulty spawn rate görünmez nerf

**Durum:** Spawn aralığı 0.52s (Normal 0.70s) — UI'da gösterilmiyor  
**Düzeltme:** Difficulty description'a spawn rate'i ekle, ya da yukarıdaki önerilen değerlere geç

### [KÜÇÜK] armorPlated yorum satırı hatası

**Durum:** `EnemyNode.swift:8` yorum "%50 direnç" yazıyor, kod ×0.65 uyguluyor (35%)  
**Gerçek:** Troll (armor=0): 35% reduction. Orc (armor=0.25): ~51% combined (yorum yaklaşık doğru ama sadece Orc için)  
**Düzeltme:** Yorumu → `// Physical hasarına 35% direnç (trait); base armor ile birlikte ~50% olabilir`

---

## 9. Boss Tasarım Kuralları

Yeni boss eklerken kontrol listesi:

1. **Zayıflık ve güçlü yön net olmalı** — en az 1 kule tipi %50+ bonus, en az 1 kule tipi %50+ ceza
2. **EHP hedefi** — aynı wave pozisyonundaki diğer map bosslarıyla ±25% içinde olmalı
3. **Invuln faz = +EHP** — invuln faz süresi × hasar tasarrufu = +%25-50 effective HP
4. **Map3 premium** — Map3 bossları Map1'den %30-50 daha zor OLMALI (2.3× değil)
5. **Ability multiplier referans değerleri:**
   - Petrify / Tower disable: +1.5× AbilityFactor
   - Phase invulnerability: +1.4–1.8× (süreye göre)
   - Hız burst (Scurry, Rush): +1.2× AbilityFactor
   - Regenerating trait: EHP formülüne özel — Poison önerileri değiştirir

---

## 10. Yeni Kule veya Düşman Eklerken Şablon

### Yeni Düşman Threat Kontrolü

```
ThreatScore = HP × (speed / 52) × AbilityFactor × ResistFactor
ResistFactor: tek trait=1.3, çift=1.5, üçlü=1.6–1.8
AbilityFactor: özel ability yok=1.0, burst speed=1.2, flying=1.5, invuln=1.6+
```

Hedef aralıklar (Normal):
- Normal düşman: aynı wave'deki düşmanların ±40% içinde
- W5 boss: 500–1200
- W10 boss: 1500–3500
- W15 boss: 2000–4500 (Medusa 1795 → baseline, ~2000-2250 hedef)
- W25 boss: 5000–8000

### Yeni Kule Power Kontrolü

```
Power = DPS × Coverage × Utility × Reliability
Hedef Power/1000g: 120–500 (600+ = problematik)
```

---

*Tüm sayılar v0.22.0 kaynak kodundan doğrulanmıştır: `TowerNode.swift:115-151` (base), `TowerNode.swift:832-876` (branches), `EnemyNode.swift:64-165` (düşman), `EnemyNode.swift:1157-1210` (hasar formülü).*
