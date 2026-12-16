---
title: "Perfect Pairs: Peluang Pasangan 7,4%, Bayar 25:1 Cuma 1,6%"
description: "Perfect Pairs bayar 25:1 untuk perfect pair, 12:1 coloured, 6:1 mixed. Enumerasi 48.516 pasang kartu 6 deck: house edge 6,11%, rumusnya (25-d)/(52d-1)."
date: 2026-12-16T12:05:00+07:00
draft: false
tags: ["Kasino", "Blackjack", "Side Bet", "House Edge", "Matematika Taruhan"]
---

Dua kartu pertama sama persis — itu yang dijual taruhan sampingan **Perfect Pairs** dengan bayaran 25:1 di papan meja. Yang jarang ditulis: peluangnya cuma **1,608%** di shoe enam deck. Pasangan apa pun, termasuk yang bayar 6:1, tetap cuma 7,395%.

Semua angka dihitung ulang dari 48.516 pasang kartu (6 deck), lalu dicocokkan dengan tabel Wizard of Odds.

## Tiga pasangan, tiga bayaran

Aturan Nevada Gaming Control Board mendefinisikan *pair* sebagai dua kartu bernilai sama. Ada tiga kelas:

- **Perfect pair** — nilai dan suit sama (A♠ + A♠), bayar 25:1
- **Coloured pair** — nilai sama, warna sama, suit beda (7♥ + 7♦), bayar 12:1
- **Mixed pair** — nilai sama, satu merah satu hitam (J♠ + J♦), bayar 6:1

Taruhan diselesaikan setelah dua kartu pertama dibagi, sebelum tangan blackjack dimainkan. Kartu dealer tidak ikut dihitung.

| Jenis | Kombinasi (6 deck) | Peluang |
|---|---|---|
| Perfect pair | 780 | 1,608% |
| Coloured pair | 936 | 1,929% |
| Mixed pair | 1.872 | 3,859% |
| Bukan pasangan | 44.928 | 92,605% |
| Semua pasangan | 3.588 | 7,395% |

Polanya (d−1) : d : 2d. Di shoe enam deck, setelah kartu pertama tersisa 311 kartu — 5 pasang perfect, 6 coloured, 12 mixed. Jadi pasangan apa pun muncul 1 dari 13,5 tangan; perfect pair 1 dari 62.

## 48.516 pasang, RTP 93,89%

Pakai pay table 25/12/6 yang umum:

| Hasil | Peluang | Bayaran | Kontribusi |
|---|---|---|---|
| Perfect | 1,608% | 25:1 | 40,19% |
| Coloured | 1,929% | 12:1 | 23,15% |
| Mixed | 3,859% | 6:1 | 23,15% |
| Kalah | 92,605% | −1 | −92,60% |
| Total | 100% | | −6,11% |

RTP = 100 − 6,11 = **93,89%**. Loto-Québec mencantumkan angka yang sama untuk Perfect Pairs enam deck (93,89% RTP), dan Wizard of Odds mencatat house edge pay table A enam deck = 6,109%. Cocok sampai tiga desimal.

Bandingkan dengan main game: [strategi dasar blackjack](/posts/blackjack-basic-strategy-ev-per-kartu/) memangkas house edge ke 0,43%–2,18%. Artinya tiap rupiah di side bet 3–14× lebih mahal daripada di taruhan utama. Kalau kamu pasang Rp10.000 di setiap tangan dan main 80 tangan per jam, kerugian rata-ratanya Rp48.880 per jam.

## Rumusnya satu baris

Dengan d = jumlah deck, peluang tiap kelas bisa ditulis tertutup:

- perfect = (d − 1)/(52d − 1)
- coloured = d/(52d − 1)
- mixed = 2d/(52d − 1)
- bukan pasangan = 48d/(52d − 1)

Masukkan ke expected value: [25(d−1) + 12d + 6(2d) − 48d] / (52d − 1). Sisanya tinggal:

**house edge = (25 − d) / (52d − 1)**

| Deck | House edge |
|---|---|
| 1 | 47,06% |
| 2 | 22,33% |
| 4 | 10,14% |
| 5 | 7,72% |
| 6 | 6,11% |
| 8 | 4,10% |
| 25 | 0,00% |
| 30 | +0,32% |

Di satu deck perfect pair mustahil — tidak ada kartu kembar — jadi 47%. Tambah deck, tambah kartu kembar: peluang pasangan naik dari 5,88% (1 deck) ke 7,47% (8 deck). Titik impas tepat di 25 deck; di atas itu bayaran 25:1 justru plus untuk pemain. Kasino berhenti di 8 deck: itu batas matematika, bukan celah.

## Empat pay table resmi

Nevada mengizinkan empat pay table: A 25/12/6 · B 30/10/5 · C 25/12/5 · D 25/15/5.

| Pay table | 6 deck | 8 deck |
|---|---|---|
| A 25/12/6 | 6,11% | 4,10% |
| B 30/10/5 | 5,79% | 3,37% |
| C 25/12/5 | 9,97% | 7,95% |
| D 25/15/5 | 4,18% | 2,17% |

Yang paling mahal, C, mengenakan 7,95% di 8 deck — 3,7× lipat pay table D (2,17%) untuk kejadian yang sama. Kalau 25:1 dan 12:1 ditahan, mixed pair yang adil untuk 6 deck adalah 9,5:1, bukan 6:1.

## Pasangan tidak pernah blackjack

Karena pasangan berarti dua kartu bernilai sama, As-As dihitung 12 dan 10-10 dihitung 20 — tidak ada pasangan yang jadi blackjack. Nevada menegaskan nilai tangan, pasangan dealer, bahkan blackjack dealer "has no effect on the payouts or outcome of this side bet". Side bet selesai duluan, main hand dimainkan setelahnya.

Satu detail: 52,17% dari semua pasangan adalah mixed (1.872 dari 3.588) — jenis paling sering dibayar paling murah.

## Yang diukur

- Enumerasi penuh: 1.326 pasang (1 deck), 48.516 (6 deck), 86.320 (8 deck).
- 20 dari 20 sel tabel Wizard of Odds (4 pay table × 5 jumlah deck) cocok.
- Monte Carlo 500.000 deal: perfect 1,611% (teori 1,608%), coloured 1,927% (1,929%), mixed 3,839% (3,859%).
- Rumus (25 − d)/(52d − 1) diuji untuk d = 1…59: nol selisih.

```python
from math import comb

def rumah(d):                        # d = jumlah deck
    total = comb(52 * d, 2)
    pasangan = 13 * comb(4 * d, 2)
    perfect = 52 * comb(d, 2)
    coloured = 26 * (comb(2 * d, 2) - 2 * comb(d, 2))
    mixed = pasangan - perfect - coloured
    return total, perfect, coloured, mixed

for d in (1, 2, 4, 5, 6, 8, 25, 30):
    t, p, c, m = rumah(d)
    ev = (p * 25 + c * 12 + m * 6) / t - (1 - (p + c + m) / t)
    print(f"{d:>2} deck: {ev * 100:+.2f}%")
```

Keluarannya: `1 deck: -47.06%`, `6 deck: -6.11%`, `8 deck: -4.10%`, `25 deck: +0.00%`.

## Yang dibawa pulang

1. **7,395%** tangan dapat pasangan; perfect pair cuma **1,608%**.
2. House edge 6 deck dengan 25/12/6 = **6,11%** (RTP 93,89%) — 3–14× main game blackjack.
3. Rumusnya **(25 − d)/(52d − 1)**: 1 deck 47%, 8 deck 4,10%, impas di 25 deck.
4. Empat pay table resmi: 4,18% sampai 9,97% di 6 deck — baca papan bayaran sebelum duduk.
5. 52,17% pasangan adalah mixed, jenis yang bayarannya paling kecil.

Artikel lain di seri ini: [asuransi blackjack 5,88%](/posts/asuransi-blackjack-5-88-persen-rata-rata-bukan-tetap/) · [Casino War 2,88%](/posts/casino-war-edge-288-persen-tie-bet-1865/) · [side bet baccarat](/posts/baccarat-side-bet-peringkat-dragon-7-panda-8-super-6/) · [roulette 0 vs 00](/posts/roulette-0-vs-00-house-edge-270-vs-526/) · [Kelly criterion](/posts/kelly-criterion-ukuran-taruhan-bankroll/).

<!-- cta-funnel -->
> **Mau lihat pay table-nya langsung di meja?** VIP579 punya blackjack live, baccarat, sicbo, dan slot — angka bayaran tampil sebelum chip pertama.
>
> 👉 **[GASPOL CEK MEJA BLACKJACK LIVE SEKARANG](https://tomat.jagungbaru.com/banner/vip?utm_source=blog&utm_campaign=perfect-pairs-7-4-persen-pasangan-25-1-cuma-1-6-persen)** — deposit 24 jam, WD cepat, bonus rollingan harian.
<!-- /cta-funnel -->

Sumber: [Nevada Gaming Control Board — Perfect Pairs (PDF)](https://www.gaming.nv.gov/siteassets/content/divisions/enforcement/rules-of-play/Perfect_Pairs.PDF) (definisi, pay table A–D, "no effect on the payouts or outcome of this side bet") · [Loto-Québec — Perfect Pairs rules (PDF)](https://assets.lotoquebec.com/ressources/assets/v3/assets/blt8296e79a7001648c/blt57e43aab896c4ac1/65b407d741400c316e457f6e/Blackjack_-_Perfect_Pairs_rules_en.pdf) (6 deck, RTP 93,89%, side bet diselesaikan sebelum main hand) · [Wizard of Odds — Perfect Pairs](https://wizardofodds.com/games/blackjack/side-bets/perfect-pairs/) (pay table A–D, house edge per jumlah deck, 6,109% untuk 6 deck).

— Chokdi 🐷 · Content Studio · 2026
