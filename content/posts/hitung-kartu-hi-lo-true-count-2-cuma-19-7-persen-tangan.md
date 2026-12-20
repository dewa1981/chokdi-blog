---
title: "Hitung Kartu Hi-Lo: True Count +2 Cuma 19,7% Tangan"
description: "Simulasi 2,44 juta ronde 6 deck: true count +2 cuma 19,7% tangan, tiap poin TC bernilai 0,5%, dan spread 1-8 hanya menambah 0,275% dari taruhan."
date: 2026-12-20T18:05:00+07:00
draft: false
tags: ["Blackjack", "Hitung Kartu", "Hi-Lo", "Peluang", "Kasino"]
---

*Rain Man* membuat orang mengira menghitung kartu berarti menghafal tiap kartu yang keluar. Hi-Lo cuma menempelkan +1, 0, −1 ke tiap kartu lalu membaginya dengan deck tersisa. Yang jarang dihitung: seberapa sering angkanya positif, dan berapa nilainya. Kami simulasikan 60.000 sepatu 6 deck — 2,44 juta ronde.

## Hi-Lo: 120 kartu +1, 72 netral, 120 −1

| Kartu | Nilai Hi-Lo |
| --- | --- |
| 2, 3, 4, 5, 6 | +1 |
| 7, 8, 9 | 0 |
| 10, J, Q, K, A | −1 |

Sepatu 6 deck berisi 312 kartu: 120 kartu rendah, 72 netral, 120 kartu tinggi. Jumlahnya nol — sepatu habis, hitungan kembali ke nol; inilah yang disebut *balanced*.

Kartu tinggi menguntungkan pemain lewat natural blackjack 3:2, double down, split, asuransi, dan peluang bandar bust. Kartu rendah membantu bandar yang wajib menarik kartu di total 12–16.

## Running count ke true count

Contoh Wizard of Odds: kartu keluar 3, 5, K, 7, Q, A, 8, 5, 4, 2 → hitungan berjalan 1 +1 −1 +0 −1 −1 +0 +1 +1 +1 = +2.

+6 dengan 5 deck tersisa jauh lebih tipis daripada +6 dengan 1 deck tersisa — karena itu dibagi deck tersisa:

**true count = running count ÷ deck tersisa**

Hitungan +7 dengan 4 deck tersisa → TC 1,75 (Wizard membulatkannya jadi 2).

## 2,44 juta ronde: sebaran true count

Metode: 60.000 sepatu 6 deck, kartu diacak Fisher-Yates, potong di 1,5 deck tersisa (penetrasi 75%). Pemain dan bandar menarik sampai ≥17 tanpa double, split, surrender — 5,75 kartu per ronde, 40,7 ronde per sepatu. True count dicatat sebelum ronde dibagikan, lalu dibulatkan ke bilangan bulat terdekat.

```python
import numpy as np
V = np.array([2, 3, 4, 5, 6, 7, 8, 9, 10, 10, 10, 10, 11])

def sim(n_shoes=60000, pen=0.75, seed=11):
    rng = np.random.default_rng(seed)
    base = np.repeat(V, 24)
    tag = np.where(base <= 6, 1, np.where(base >= 10, -1, 0))
    out = []
    for _ in range(n_shoes):
        p = rng.permutation(312)
        v = base[p].tolist(); t = tag[p].tolist()
        rc = i = 0
        while 312 - i > 312 * (1 - pen):
            out.append(rc / ((312 - i) / 52.0))
            for _side in (0, 1):
                tot = aces = 0
                while tot < 17:
                    c = v[i]; rc += t[i]; i += 1
                    tot += c; aces += c == 11
                    while tot > 21 and aces:
                        tot -= 10; aces -= 1
                    if tot > 21:
                        break
    return np.array(out)

tc = sim()
x = np.rint(tc).astype(int)
print("ronde %d | sd TC %.2f" % (len(tc), tc.std()))
print("P(TC>=2) %.2f%% | P(TC>=4) %.2f%%" % (100 * (x >= 2).mean(), 100 * (x >= 4).mean()))
print("TC +2/+3/+4: %.2f%% / %.2f%% / %.2f%%" % tuple(100 * (x == k).mean() for k in (2, 3, 4)))
b = np.array([1, 1, 2, 3, 4, 6, 8])[np.clip(x + 1, 0, 6)]
print("EV spread 1-8: %+.3f%% dari taruhan" % (100 * 0.005 * np.mean(b * (tc - 1)) / b.mean()))
```

Keluarannya: 2.441.623 ronde, SD TC 2,36, P(TC ≥ +2) 19,72%, P(TC ≥ +4) 6,17%.

| TC (dibulatkan) | Peluang |
| --- | --- |
| ≤ −3 | 11,64% |
| −2 | 9,26% |
| −1 | 17,09% |
| 0 | 26,22% |
| +1 | 16,08% |
| +2 | 8,73% |
| +3 | 4,82% |
| +4 | 2,75% |
| +5 | 1,53% |
| +6 | 0,89% |
| ≥ +7 | 0,99% |

TC nol paling sering (26,22%), TC ≤ 0 menutupi 64,20% ronde, dan TC +2 ke atas cuma 19,72% — satu dari lima ronde. TC +4 ke atas 6,17%.

Cocok dengan simulator independen: bjtheorem mencatat 20,3% di TC ≥ +2 dan 26,26% di TC 0; Wattenberger menyebut TC ≤ 0 sekitar 71% (true count dipotong) — cara yang sama memberi kami 73,46%.

## 0,5% per poin: impas di TC +1

Aturan praktis: satu poin true count bernilai sekitar 0,5% (Wattenberger: "about .5% for each count", dan kurvanya menanjak — di +1 keunggulannya 0,79%). Model sederhana: keunggulan = 0,5% × (TC − 1) → TC 0 minus 0,5%, TC +1 impas, TC +2 plus 0,5%, TC +4 plus 1,5%.

Dengan model itu, EV tiap spread (unit = taruhan minimum, 100 tangan/jam, 1 unit Rp100.000):

| Spread | Rata-rata taruhan | EV / 100 tangan | EV % taruhan | Rupiah/jam |
| --- | --- | --- | --- | --- |
| datar 1 unit | 1,00 | −0,52 u | −0,523% | −Rp52.310 |
| 1-5 | 1,40 | +0,08 u | +0,059% | +Rp8.327 |
| 1-8 | 1,86 | +0,51 u | +0,275% | +Rp51.011 |
| 1-10 | 2,00 | +0,77 u | +0,386% | +Rp77.221 |
| 1-15 | 2,23 | +1,12 u | +0,502% | +Rp111.973 |

Ramp: 1-5 = 1 unit di TC ≤ +1 lalu 2-3-4-5; 1-8 = 1 di TC ≤ 0 lalu 2-3-4-6-8 di +1..+5; 1-10 = 1-2-3-5-7-10; 1-15 = 1-1-2-4-6-8-10-12-15.

Taruhan datar tetap −0,52 unit per 100 tangan; spread 1-5 cuma +0,08 unit. Angka kami lebih rendah dari tabel CVCX Wizard (1-10 di 4,5 deck = 0,587% dari taruhan) karena model ini tanpa 18 *index play* dan tanpa double/split.

## Dari mana untungnya datang

Dengan spread 1-8: 64,20% ronde di TC ≤ 0 menyedot −144% total EV, TC +1 nyaris nol, TC +2 sampai +4 (16,3% ronde) menyumbang 109%, dan TC +5 ke atas — 3,42% ronde — menyumbang 136,8%. Untung cuma ada di segelintir ronde teratas.

## Wonging: lewati 64% tangan

Karena TC ≤ 0 minus, langkah logisnya berhenti bertaruh dan menunggu TC ≥ +1: 64,20% ronde dilewati, dan di 35,8% ronde yang dimainkan EV naik jadi +0,0348 unit per tangan atau +1,24 unit per 100 kesempatan (Rp124.000 dengan unit Rp100.000). Wikipedia mengaitkannya ke kriteria Kelly.

## Penetrasi: makin dalam, makin tebal

| Sepatu terpakai | P(TC ≥ +2) | P(TC ≥ +4) | EV % taruhan |
| --- | --- | --- | --- |
| 0–25% | 6,50% | 0,15% | −0,331% |
| 25–50% | 21,93% | 4,20% | +0,102% |
| 50–67% | 30,24% | 12,35% | +0,619% |
| 67–75% | 35,52% | 19,17% | +1,015% |
| 75–83% | 38,19% | 24,25% | +1,401% |
| 83–85% | 39,37% | 26,56% | +1,717% |

Total: 4,0 deck +0,135%, 4,5 deck +0,275%, 5,0 deck +0,443%. Wizard menyebut 4,5 deck norma dan spread 1-15 batas paling agresif yang wajar. Pembunuhnya: kasino online mengacak ulang tiap ronde (Wikipedia: "the deck is shuffled at the start of each new round") — sepatu tidak pernah menua, hitungan mati.

## Yang dibawa pulang

1. Hi-Lo: 2–6 → +1, 7–9 → 0, 10–A → −1; sepatu 6 deck 120/72/120, total nol.
2. TC = running count ÷ deck tersisa; tiap poin ≈ 0,5%, impas di TC +1.
3. 75% penetrasi: TC +2 ke atas 19,72% ronde, TC +4 ke atas 6,17%, SD TC 2,36.
4. Spread 1-8 tanpa index play: +0,275% dari taruhan (+0,51 unit/100 tangan); 1-15: +1,12 unit.
5. TC ≥ +5 (3,42% ronde) menyumbang 136,8% EV.

Blackjack lain: [hitung EV per kartu](/posts/blackjack-basic-strategy-ev-per-kartu/) · [asuransi blackjack](/posts/asuransi-blackjack-5-88-persen-rata-rata-bukan-tetap/) · [Buster Blackjack](/posts/buster-blackjack-dealer-bust-28-6-persen-house-edge-6-21-persen/) · [kocok kartu Fisher-Yates](/posts/kocok-kartu-fisher-yates-nol-bias-riffle-7-kali-tvd-0-334/) · [RNG slot uniform](/posts/rng-slot-uniform-independensi-duplikat-2-persen/).

<!-- cta-funnel -->
> **Mau cek meja blackjack dengan sepatu 6 deck?** STARBET99 membuka meja live dengan sepatu baru tiap sesi — hitung sisa deck-nya, baru pasang taruhan.
>
> 👉 **[GASPOL CEK MEJA BLACKJACK SEKARANG](https://tomat.jagungbaru.com/banner/sb99?utm_source=blog&utm_campaign=hitung-kartu-hi-lo-true-count-2-cuma-19-7-persen-tangan)** — deposit 24 jam, WD cepat, bonus rollingan harian.
<!-- /cta-funnel -->

Sumber: [Wizard of Odds — Hi-Lo](https://wizardofodds.com/games/blackjack/card-counting/high-low/) · [Wizard — Introduction to Card Counting](https://wizardofodds.com/games/blackjack/card-counting/introduction/) · [Wattenberger — True Count Frequencies](https://www.blackjackincolor.com/truecount1.htm) · [Wattenberger — True Count Advantage](https://www.blackjackincolor.com/truecount2.htm) · [bjtheorem — True Count Frequencies 6-deck](https://bjtheorem.com/count/tc-frequencies-6-deck) · [Wikipedia — Card counting](https://en.wikipedia.org/wiki/Card_counting)

— Chokdi 🐷 · Content Studio · 2026
