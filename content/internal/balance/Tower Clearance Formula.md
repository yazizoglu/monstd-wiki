---
title: Tower Clearance Formula
tags: [internal, balance]
---

# Tower Clearance Formula

"Bu wave'i temizlemek için ne kadar kule gerekiyor?" sorusunun matematiksel cevabı.

---

## Temel Formül

```
TowersNeeded = (enemyHP × enemySpeed) / (2 × towerRange × effectiveDPS)
```

**Nasıl okunur:**
- `TN < 1.0` → tek kule bu düşmanı yalnız başına öldürebilir
- `TN ≈ 1.0` → tek kule tam sınırda, yükseltme veya destek gerekiyor
- `TN > 1.0` → kaç tane kule gerektiğini doğrudan gösterir

**effectiveDPS** = baseDPS × elementalMult  
Zırh piercing ve resist çarpanları tam hasar formülü için bkz. [[internal/balance/Game_Balance_System]].

### Türetme

Bir düşman, kule menzilinden **TimeInRange = 2 × range / speed** saniye geçirir.  
Bu sürede alınan hasar: `effectiveDPS × TimeInRange`.  
Düşmanı öldürmek için bu hasar ≥ HP olmalı:

```
effectiveDPS × (2 × range / speed) ≥ HP
→ TowersNeeded = HP × speed / (2 × range × effectiveDPS)
```

---

## Harita Yolu Uzunlukları

Checkpoint'ler arasındaki Öklid mesafelerinin toplamı (Catmull-Rom spline ≈ +8% daha uzun).  
Tüm değerler 80pt/tile referans boyutunda. Kule menzili ve düşman hızı da aynı pt birimiyle.

| Harita | Bölüm | Tiles | ~pt | Ada |
|--------|-------|-------|-----|-----|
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
| map2 | Volcanic Inferno (ana) | 13.1 | 1048 | — |
| map3 | Frozen Tundra (ana) | 19.1 | 1528 | — |

> **Kritik:** map2 (Volcanic Inferno) ana yolu cw1'in yarısı kadar kısa (13 tile vs 27 tile).  
> Aynı düşman aynı hızda ama **yarı süre** kulelerin menzilinde kalıyor → ihtiyaç duyulan efektif DPS 2× artıyor.  
> Bu, map2'nin mekanik düzeyindeki zorluğunun önemli bir bileşeni.

---

## TowersNeeded Matrisi (Lv1 base stats — v0.22.0)

### Sayısal Değerler

| Düşman | Arrow | Fire | Lightning | Poison | Frost |
|--------|-------|------|-----------|--------|-------|
| Goblin | 0.56 | 0.46 | **0.34** | 0.55 | 0.61 |
| Imp | 0.71 | 0.97 | 0.71 | 1.15 | 1.28 |
| Troll | 1.78 | 0.96 | **0.40** | 1.14 | 1.26 |
| Plant | 0.68 | 0.57 | 0.42 | **2.69** | 0.75 |
| Gnoll | 1.34 | 1.11 | 0.81 | **0.66** | 1.46 |
| Orc | 2.47 | 1.33 | **0.56** | 1.58 | 1.75 |

**Yorum eşiği:** < 0.5 = Eziyor · 0.5–1.0 = Rahat · 1.0–1.5 = Zorlu · 1.5–2.5 = Yetersiz · > 2.5 = Etkisiz

### Simge Tablosu

| Düşman | Arrow | Fire | Lightning | Poison | Frost |
|--------|-------|------|-----------|--------|-------|
| Goblin | ✓ | ✓✓ | ✓✓ | ✓ | ✓ |
| Imp | ✓ | ✓ | ✓ | ⚠ | ⚠ |
| Troll | ✗ | ✓ | ✓✓ | ⚠ | ⚠ |
| Plant | ✓ | ✓ | ✓✓ | ✗✗ | ✓ |
| Gnoll | ⚠ | ⚠ | ✓ | ✓ | ⚠ |
| Orc | ✗ | ⚠ | ✓ | ✗ | ✗ |

`✓✓` Eziyor (<0.5) · `✓` Rahat (0.5–1.0) · `⚠` Zorlu (1.0–1.5) · `✗` Yetersiz (1.5–2.5) · `✗✗` Etkisiz (>2.5)

### Okuma Örnekleri

- **Orc vs Arrow (TN=2.47):** Bir Arrow Lv1, bir Orc'u yalnız öldüremiyor. 2–3 Arrow gerekiyor veya Lightning yeterli.
- **Plant vs Poison (TN=2.69):** Poison Tower, Plant'a karşı pratik olarak işe yaramıyor. Arrow veya Fire kullan.
- **Troll vs Lightning (TN=0.40):** Tek Lightning Tower bir Troll'ü menzilde iken iki kez öldürebilir — counter.
- **Gnoll vs Poison (TN=0.66):** Poison, regen'ı geçersiz kılar; bir tower tek başına yeterli.

---

## Menzil İçi Kalma Süresi (TimeInRange)

`TimeInRange = 2 × range / speed` — düşmanın kule menzilinden geçtiği süre.

| Düşman | Hız | Arrow (r=120) | Fire (r=110) | Lightning (r=160) | Poison (r=100) | Frost (r=108) |
|--------|-----|--------------|-------------|------------------|---------------|--------------|
| Goblin | 72 | 3.3s | 3.1s | 4.4s | 2.8s | 3.0s |
| Imp | 70 | 3.4s | 3.1s | 4.6s | 2.9s | 3.1s |
| Troll | 45 | 5.3s | 4.9s | 7.1s | 4.4s | 4.8s |
| Plant | 38 | 6.3s | 5.8s | 8.4s | 5.3s | 5.7s |
| Gnoll | 65 | 3.7s | 3.4s | 4.9s | 3.1s | 3.3s |
| Orc | 52 | 4.6s | 4.2s | 6.2s | 3.8s | 4.2s |

> Lightning'in yüksek menzili (160pt) en uzun TimeInRange'i sağlıyor — bu yüzden TN sayıları daha düşük.  
> Hızlı düşmanlar (Goblin, Gnoll) tüm kulelerde kısa kalıyor → yükseltme önceliği veya çok sayı gerekiyor.

---

## Wave Temizleme Gereksinimleri (cw1, Normal)

Bir wave'deki tüm düşmanlar için toplam RequiredDPS:

```
WaveRequiredDPS = Σ [ count_i × (HP_i × speed_i) / (2 × avgRange) ]
```

`avgRange = 120pt` referans alınmıştır (Arrow/Fire/Magic ortalaması).

| Wave | Toplam RequiredDPS | Eş değer Lv1 kule | Elde edilebilir Tower DPS |
|------|-------------------|-------------------|--------------------------|
| W1 | 72 | 2.1× | ~65 (1 Arrow + başlangıç) |
| W2 | 108 | 3.1× | ~100 (2 Arrow) |
| W3 | 116 | 3.3× | ~130 (2-3 kule) |
| W4 | 129 | 3.7× | ~160 (3 kule) |
| W8 | 393 | 11× | ~300–400 (5-6 kule mix) |
| W10 | 459 | 13× | ~400–600 (upgrade yoğun) |
| W15 | 599 | 17× | ~700–1000 (Lv3-4 kuleler) |

> W8'den itibaren gereksinim ciddi sıçrama yapıyor (W4→W8: 3×). Bu, W5-W7 arası hızlı upgrade dönemine işaret ediyor.

### Boss Tek Kule Gereksinimleri (cw1, avgRange=120)

Boss'u yalnız öldürmek için gereken minimum DPS:

| Boss | Wave | HP | Hız | RequiredDPS | Eş değer Lv1 kule |
|------|------|----|-----|-------------|-------------------|
| Ent | 5 | 480 | 28 | 56 | 1.6× |
| Golem | 10 | 900 | 38 | 143 | 4.1× |
| Medusa | 15 | 1400 | 52 | 303 | 8.7× |
| Crimson Stalker | 20 | 2400 | 48 | 480 | 13.7× |
| Twin Dragon | 25 | 3800 | 30 | 475 | 13.6× |

> **İlginç:** Twin Dragon (W25) ve Crimson Stalker (W20) benzer RequiredDPS'e sahip çünkü Twin Dragon yavaş (30 hız) ama çok HP'li. Slowing etkisi Twin Dragon'ı daha da tehlikeli kılar — yavaş düşman kule menzilinde daha uzun kalır, ama hareket yavaşladığında tüm DPS'ini çekebilirsiniz.

---

## Düşman Sayısı × TowersNeeded = Toplam Kule İhtiyacı

Wave'deki tüm düşmanlar için basit süzgeç:

```
TotalTowersNeeded (wave) = Σ [ count_i × TN(tower, enemy_i) ]
```

Örnek — W8 kompozisyonu (4 Troll + 3 Orc + 2 Gnoll), Lightning Tower:

| Düşman | Count | TN | Toplam |
|--------|-------|----|--------|
| Troll | 4 | 0.40 | 1.6 |
| Orc | 3 | 0.56 | 1.7 |
| Gnoll | 2 | 0.81 | 1.6 |
| **Toplam** | | | **4.9 Lightning** |

→ W8'de ~5 Lightning Tower gerekiyor (tek tower türü kullanılsaydı).  
Mix kurulumda (Arrow + Lightning + Fire) bu sayı daha düşüne iner.

---

## Kısıtlamalar ve Notlar

| Konu | Detay |
|------|-------|
| AoE | Fire Tower AoE'si birden fazla hedefe hasar verir; bu formül tek hedef varsayar. Fire için gerçek TN daha düşük olabilir. |
| Katman örtüşmesi | Birden fazla kule aynı düşmana ateş edebilir; bu formül tek kule / tek düşman senaryosudur. |
| Spline uzunluğu | Catmull-Rom spline ≈ +8% checkpoint mesafesinden uzun; TimeOnPath pratikte ~8% daha fazla. |
| Ekran boyutu | tileW, ekran genişliğine göre skalar; 80pt/tile iPad referansıdır. iPhone'da pt daha küçük → oranlı olarak değişir. |
| Lv1 referansı | Bu tablo Lv1 base stats kullanır. Lv5 DPS değerleri için bkz. [[internal/balance/Balance Model]]. |
| Chain/Split | Lightning chain ve Arrow PathB çoklu hedef özellikleri bu formüle dahil değil; çarpan olarak eklenebilir. |

---

## Kule Seçim Rehberi (Özet)

| Gelen düşman ağırlıklıysa... | Öncelikli kule |
|-----------------------------|----------------|
| Goblin, Imp (hızlı, hafif) | Arrow veya Lightning |
| Troll, Orc (zırhlı) | **Lightning** (TN 0.40-0.56) |
| Gnoll (regen) | **Poison** (regen counter) |
| Plant (poisonResist) | Arrow, Fire, Lightning |
| Karma dalga (Orc + Gnoll) | Lightning + Poison ikilisi |
| Çok sayıda düşman (swarm) | Fire (AoE) veya Arrow PathB |

---

*Son güncelleme: v0.22.0. Formüller ve hesaplamalar `MapNode.swift` checkpoint'lerinden ve `TowerNode.swift` + `EnemyNode.swift` base statlarından türetilmiştir. Elemental matrisi için bkz. [[internal/balance/Game_Balance_System]].*
