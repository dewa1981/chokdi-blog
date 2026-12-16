---
title: "21+3: 1 Deck 13,30%, 8 Deck 2,74% — Selisih 4,8×"
description: "Side bet 21+3 bayar 9:1 datar. Enumerasi 5.013.320 kombinasi 6 deck: peluang menang 9,6761%, house edge 3,24%. Di 1 deck 13,30%, di 8 deck 2,74%."
date: 2026-12-16T18:05:00+07:00
draft: false
tags: ["Kasino", "Blackjack", "Side Bet", "House Edge", "Matematika Taruhan"]
---

Side bet **21+3** cuma butuh tiga kartu: dua kartu pertama pemain plus kartu atas dealer, lalu dinilai seperti tangan three-card poker. Bayarannya datar 9:1. Yang mengubah angkanya drastis bukan papan bayaran, tapi jumlah deck: house edge 21+3 di satu deck **13,30%**, di delapan deck **2,74%** — selisih 4,8 kali untuk aturan yang sama.

Semua angka di bawah dihitung dari enumerasi penuh 5.013.320 kombinasi tiga kartu (6 deck), lalu dicocokkan dengan tabel Wizard of Odds.

## Tiga kartu, satu tangan poker

Galaxy Gaming, pemilik lisensi 21+3, menulis syarat menangnya: dua kartu pemain plus kartu atas dealer harus membentuk *a three-card Poker hand of a Straight or better*. Urutannya: straight flush, three of a kind, straight, flush, pair, lalu high card. Permainan ini muncul di Las Vegas tahun 2001 dan sering digabung dengan side bet Top 3 atau versi progresif.

Satu hal yang sering terlewat: di tiga kartu, flush lebih sering muncul daripada straight. Di 6 deck flush muncul 5,84% (termasuk pair+flush) sedangkan straight 3,10%. Jadi papan bayaran yang membayar straight lebih mahal daripada flush masuk akal.

## 5.013.320 kombinasi, bukan 22.100

Enam deck berarti 312 kartu, dan tiga kartu diambil tanpa urutan: C(312,3) = 5.013.320. Karena ada kartu kembar, hitungan dilakukan per tipe kartu (52 tipe, 6 salinan) lalu ditimbang dengan C(6,k).

| Hasil | Kombinasi | Peluang |
|---|---|---|
| Straight flush | 10.368 | 0,2068% |
| Three of a kind (semua) | 26.312 | 0,5248% |
| — suited | 1.040 | 0,0207% |
| — tidak suited | 25.272 | 0,5041% |
| Straight | 155.520 | 3,1021% |
| Flush (tanpa pair) | 236.736 | 4,7221% |
| Pair + flush | 56.160 | 1,1202% |
| Pair (tanpa flush) | 977.184 | 19,4918% |
| Nothing | 3.551.040 | 70,8321% |

Cek cepat: ada 12 urutan straight per suit (A-2-3 sampai Q-K-A), masing-masing 6³ = 216 cara, jadi straight flush = 12 × 4 × 216 = 10.368. Straight tanpa flush = 12 × 24³ − 10.368 = 155.520. Cocok dengan kolom tabel.

## Makin banyak deck, makin murah

Pakai papan 9:1 datar untuk semua tangan yang menang:

| Deck | Peluang menang | House edge | Bayaran adil |
|---|---|---|---|
| 1 | 8,6697% | 13,303% | 10,5344:1 |
| 2 | 9,2738% | 7,262% | 9,7830:1 |
| 4 | 9,5756% | 4,244% | 9,4432:1 |
| 6 | 9,6761% | 3,239% | 9,3347:1 |
| 8 | 9,7264% | 2,736% | 9,2813:1 |

Angka house edge ini cocok dengan tabel Versi 1 Wizard of Odds (13,30 / 7,26 / 4,24 / 3,24 / 2,74%) dan daftar 1–8 deck yang dikutip casino.org. Tabel yang sama bisa 13,30% di satu deck dan 2,74% di delapan deck.

## Dari mana tambahan 1 poin peluang datang

Pindah dari 1 deck ke 6 deck menaikkan peluang menang dari 8,6697% ke 9,6761% — 1,0064 poin persentase. Hampir semuanya dari satu kategori: **pair+flush**. Di satu deck kategori ini mustahil (0%), di 6 deck jadi 1,1202% atau 56.160 kombinasi — sepasang kartu dengan suit sama, misalnya 7♠ 7♠ 9♠.

Three of a kind juga naik dari 0,2353% ke 0,5248% karena kartu kembar makin banyak, termasuk suited three of a kind (0,0207%) yang hanya ada di multi-deck. Sebaliknya straight turun 3,2579% → 3,1021% dan flush turun 4,9593% → 4,7221%: kartu kembar memutus urutan.

Kalau meja tidak membayar pair+flush, peluang menang di 6 deck tinggal 8,5559% dan house edge melonjak ke 14,44%, bukan 3,24%. Aturan kecil itu bernilai 11,2 poin persentase.

## Harga 9:1 kurang 0,33

Bayaran 9:1 menuntut peluang menang maksimal 1 dari 10. Peluang sebenarnya di 6 deck 9,6761%, jadi bayaran adilnya (1 − p)/p = 9,3347:1. Selisih inilah yang menghasilkan house edge 3,239%. Di satu deck, bayaran adilnya 10,5344:1 — jauh dari 9:1.

```python
from math import comb

total = comb(312, 3)                                # 5.013.320 set tiga kartu dari 6 deck
menang = 10368 + 26312 + 155520 + 236736 + 56160    # SF, 3K, straight, flush, pair+flush
p = menang / total
print(f"peluang menang {p * 100:.4f}%")
print(f"house edge {(1 - p * 10) * 100:.3f}%")
print(f"bayaran adil {(1 - p) / p:.4f} : 1")
```

Keluarannya: `peluang menang 9.6761%`, `house edge 3.239%`, `bayaran adil 9.3347 : 1`.

## Pay table lain: 4,14% sampai 13,39%

Versi 9:1 datar bukan satu-satunya. IGT memakai 100/35/33/10/5 untuk suited three of a kind, straight flush, three of a kind, straight, dan flush; house edge 6 deck 4,14% menurut hitungan yang sama. Versi 21+3 Xtreme memakai 30/20/10/5 dan house edge-nya 13,39% di 6 deck — empat kali lebih mahal daripada 9:1 datar. Papan bertingkat tidak otomatis lebih adil: flush yang paling sering muncul (5,84%) cuma dibayar 5:1 dan menanggung beban terbesar.

Sebagai pembanding, taruhan utama blackjack dengan [strategi dasar](/posts/blackjack-basic-strategy-ev-per-kartu/) house edge-nya di bawah 1%. Side bet 21+3 tetap 3 sampai 13 kali lebih mahal, sama seperti [asuransi blackjack](/posts/asuransi-blackjack-5-88-persen-rata-rata-bukan-tetap/) dan [Perfect Pairs](/posts/perfect-pairs-7-4-persen-pasangan-25-1-cuma-1-6-persen/).

## Yang dibawa pulang

1. Dari 5.013.320 kombinasi 6 deck, peluang menang 21+3 = **9,6761%**.
2. House edge 9:1 datar: **13,30%** (1 deck) → **3,24%** (6 deck) → **2,74%** (8 deck).
3. Biang selisihnya pair+flush: 0% di 1 deck, 1,1202% di 6 deck. Tanpa itu, 14,44%.
4. Bayaran adil 6 deck 9,3347:1; yang ditawarkan 9:1.
5. IGT 100/35/33/10/5 = 4,14%; Xtreme 30/20/10/5 = 13,39% di 6 deck.

Artikel lain di seri ini: [three card poker Q-6-4](/posts/three-card-poker-q-6-4-potong-kerugian-setengah/) · [side bet baccarat](/posts/baccarat-side-bet-peringkat-dragon-7-panda-8-super-6/) · [baccarat banker 1,06%](/posts/baccarat-banker-1-06-tie-14-36/) · [Casino War 2,88%](/posts/casino-war-edge-288-persen-tie-bet-1865/).

<!-- cta-funnel -->
> **Mau lihat papan bayaran 21+3 di meja live?** VIP579 punya blackjack live, baccarat, sicbo, dan slot — angka bayaran tampil sebelum chip pertama.
>
> 👉 **[GASPOL CEK MEJA BLACKJACK LIVE SEKARANG](https://tomat.jagungbaru.com/banner/vip?utm_source=blog&utm_campaign=21-plus-3-blackjack-1-deck-13-30-persen-8-deck-2-74-persen)** — deposit 24 jam, WD cepat, bonus rollingan harian.
<!-- /cta-funnel -->

Sumber: [Galaxy Gaming — 21+3](https://www.galaxygaming.com/products/21-3) (definisi menang: "a three-card Poker hand of a Straight or better", varian Xtreme) · [Wizard of Odds — 21+3](https://wizardofodds.com/games/blackjack/side-bets/21plus3/) (tabel kombinasi dan house edge Versi 1–10, 3,24% untuk 6 deck) · [casino.org — 21+3 side bet](https://www.casino.org/blog/21-3-blackjack-side-bet/) (asal Las Vegas 2001, papan 9:1, daftar house edge 1–8 deck, papan IGT 4,14%).

— Chokdi 🐷 · Content Studio · 2026
