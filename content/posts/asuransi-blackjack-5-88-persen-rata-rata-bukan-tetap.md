---
title: "Asuransi Blackjack: 5,88% Itu Rata-rata, Bukan Angka Tetap"
description: "House edge asuransi blackjack 5,88% itu rata-rata. Dari 1.275 tangan: tanpa kartu 10 edge 2,04%, satu kartu 10 jadi 8,16%, dua kartu 10 jadi 14,29%."
date: 2026-12-16T00:05:00+07:00
draft: false
tags: ["Kasino", "Blackjack", "Asuransi", "House Edge", "Matematika Taruhan"]
---

Dealer membuka kartu **As** dan menawarkan satu taruhan lagi: *asuransi* — bayar 2:1 kalau kartu tertutupnya bernilai sepuluh. Angka **house edge 5,88%** sering dikutip untuk taruhan ini, padahal itu cuma rata-rata dari semua tangan.

Pegang kartu 10 di tangan, angkanya bukan 5,88%. Tanpa kartu 10, juga bukan. Ini hitungannya.

## 2:1 butuh 1 dari 3, yang tersedia 16 dari 51

Taruhan asuransi 1 unit bayar 2 unit kalau hole card adalah 10, J, Q, atau K. Dengan peluang menang p, expected value-nya:

`EV = 2p − (1 − p) = 3p − 1`

EV nol saat p = 1/3 alias **33,33%**. Di satu deck, setelah As terbuka tersisa 51 kartu dengan 16 kartu bernilai sepuluh: p = 16/51 = **31,37%**. EV = 3(0,3137) − 1 = **−5,88%**.

Jarak 31,37% ke 33,33% cuma 1,96 poin persen, tapi di situlah seluruh house edge-nya. Cocok dengan blackjackinfo: 5,9% untuk satu deck, 7,4% untuk enam deck.

## Kartu di tanganmu menggeser 5,88% jadi 2,04% atau 14,29%

Setiap kartu 10 di tanganmu mengurangi satu kartu 10 yang masih bisa jadi hole card. Enumerasi 1.275 tangan dua kartu dari 51 kartu sisa (satu As sudah terbuka) memberi tabel ini:

| Kartu 10 di tangan | Tangan | Bagian | p(dealer blackjack) | House edge asuransi |
|---|---|---|---|---|
| 0 | 595 | 46,67% | 32,65% | −2,04% |
| 1 | 560 | 43,92% | 30,61% | −8,16% |
| 2 | 120 | 9,41% | 28,57% | −14,29% |
| Semua tangan | 1.275 | 100% | 31,37% | −5,88% |

Tanpa kartu 10, house edge cuma −2,04% — masih minus, tapi tiga kali lebih ringan dari angka brosur. Pegang satu kartu 10 (43,92% tangan) dan edge-nya jadi −8,16%; pegang dua (9,41%) jadi −14,29%. Artinya **53,33% tangan lebih buruk dari rata-rata**: angka 5,88% hanya berlaku kalau kamu tidak melihat dua kartumu.

Di shoe enam deck arahnya sama: 47,72% tangan tanpa kartu 10 → −6,80%; 42,82% satu kartu 10 → −7,77%; 9,46% dua kartu 10 → −8,74%.

## Makin banyak deck, makin jauh dari titik impas

| Deck | p(dealer blackjack) | House edge |
|---|---|---|
| 1 | 31,37% | −5,88% |
| 2 | 31,07% | −6,80% |
| 4 | 30,92% | −7,25% |
| 6 | 30,87% | −7,40% |
| 8 | 30,84% | −7,47% |

Densitas kartu 10 di shoe penuh selalu 16/52 = 30,77%. Satu deck memberi p 16/51 karena satu kartu sudah keluar; menambah deck mendorong p mendekati 30,77% dan menjauhkannya dari 33,33%. blackjackinfo menulis angka enam deck lain lagi: 96 dari 311 kartu tak terlihat adalah sepuluh, 1 banding 3,24.

## Even money: asuransi dengan nama lain

Kamu blackjack (As + kartu 10), dealer buka As, dan kasino menawarkan **even money** — bayaran 1:1 langsung. Hitungannya: satu kartu 10 sudah di tanganmu, jadi p = 15/49 = 30,61% (satu deck). Main terus: (1 − 0,3061) × 1,5 = **1,0408 unit**. Even money: **1,0000 unit**. Selisihnya 0,0408 unit, atau **4,08% taruhan awal** — dan itu persis setengah dari 8,16% di baris "1 kartu 10" tabel atas, karena taruhan asuransi dibatasi setengah taruhan awal. Di enam deck biayanya 3,88%.

## Kapan asuransi benar-benar plus

EV di atas nol hanya kalau p > 1/3: sisa shoe harus berisi lebih dari sepertiga kartu bernilai sepuluh. Di shoe penuh angkanya 30,77%, jadi secara default selalu minus. Wikipedia merumuskan ambang yang sama: dealer punya blackjack "less than one-third of the time", dan asuransi menguntungkan "whenever the hole card has more than a one in three chance of being a ten".

Untuk penghitung kartu Hi-Lo, ambang itu diterjemahkan jadi **true count +3** — peringkat pertama Illustrious 18 di Wizard of Odds: "The player should take insurance if the True Count is +3 or greater." Tanpa menghitung kartu, ambang itu tidak pernah tercapai.

## Yang diukur

Semua angka dihitung ulang lokal: enumerasi 1.275 tangan (1 deck) dan 48.205 tangan (6 deck); brute force 62.475 kombinasi (2 kartu pemain + hole card) memberi p = 31,3725%, identik dengan 16/51; Monte Carlo 500.000 kocokan memberi 31,440% ± 0,066 poin persen.

```python
from math import comb

T, NT = 16, 35                 # 51 kartu sisa setelah satu As keluar
for k in (0, 1, 2):            # kartu bernilai 10 di tangan pemain
    tangan = comb(NT, 2 - k) * comb(T, k)
    p = (T - k) / 49
    print(k, tangan, f"{p:.4f}", f"{3 * p - 1:+.4f}")
```

Keluarannya: `0 595 0.3265 -0.0204` · `1 560 0.3061 -0.0816` · `2 120 0.2857 -0.1429`.

## Yang dibawa pulang

1. **5,88% itu rata-rata** 1.275 tangan; tanpa kartu 10 edge-nya −2,04%, dengan satu kartu 10 −8,16%.
2. **53,33% tangan lebih buruk** dari angka brosur karena memuat minimal satu kartu 10.
3. **Even money = asuransi**: biayanya 4,08% taruhan (1 deck) atau 3,88% (6 deck), dari EV 1,0408 vs 1,0000.
4. **Titik impas p = 1/3**; shoe penuh 30,77%, jadi hanya plus kalau hitungan kartu menunjukkan true count +3.
5. **Ditawarkan 1 dari 13 tangan** — As di kartu atas muncul 7,69% kali.

Artikel lain di seri ini: [strategi dasar blackjack](/posts/blackjack-basic-strategy-ev-per-kartu/) · [baccarat banker 1,06%](/posts/baccarat-banker-1-06-tie-14-36/) · [roulette 0 vs 00](/posts/roulette-0-vs-00-house-edge-270-vs-526/) · [kelly criterion](/posts/kelly-criterion-ukuran-taruhan-bankroll/) · [bingo 90](/posts/bingo-90-15-angka-full-house-panggilan-85/).

<!-- cta-funnel -->
> **Mau lihat meja blackjack live dengan aturan yang ditulis terbuka?** VIP579 punya meja live dealer, baccarat, sicbo, sampai slot — batas taruhan dan bayaran tampil sebelum kamu pasang chip pertama.
>
> 👉 **[GASPOL DUDUK DI MEJA LIVE SEKARANG](https://tomat.jagungbaru.com/banner/vip?utm_source=blog&utm_campaign=asuransi-blackjack-5-88-persen-rata-rata-bukan-tetap)** — deposit 24 jam, WD cepat, bonus rollingan harian.
<!-- /cta-funnel -->

Sumber: [Wikipedia — Blackjack](https://en.wikipedia.org/wiki/Blackjack) (bagian *Insurance*) · [Wizard of Odds — Blackjack basics](https://wizardofodds.com/games/blackjack/basics/) (bayar 2:1, maksimal setengah taruhan awal) · [Wizard of Odds — High-Low card counting](https://wizardofodds.com/games/blackjack/card-counting/high-low/) (Illustrious 18: Insurance +3) · [blackjackinfo — Blackjack rules](https://www.blackjackinfo.com/blackjack-rules/) (96 dari 311 kartu = 1 banding 3,24; 7,4% enam deck, 5,9% satu deck; even money = asuransi).

— Chokdi 🐷 · Content Studio · 2026
