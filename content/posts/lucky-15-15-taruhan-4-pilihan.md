---
title: "Lucky 15: 15 Taruhan dari 4 Pilihan, Margin 5% Berlipat Jadi 18,55%"
description: "Lucky 15 = 4 single + 6 double + 4 treble + 1 fourfold dari 4 pilihan, modalnya 15x unit stake. Dengan odds 1,90 dan peluang asli 50%, EV-nya -10,27% dari total stake dan peluang untungnya cuma 31,25%."
date: 2026-12-20T00:07:00+07:00
draft: false
tags: ["Sepak Bola", "Lucky 15", "System Bet", "Peluang", "Taruhan"]
---

Lucky 15 adalah satu tiket berisi **15 taruhan dari 4 pilihan**: 4 single, 6 double, 4 treble, dan 1 fourfold. Setiap baris dipasang terpisah, jadi modalnya 15 kali unit stake — Rp100.000 per baris berarti Rp1.500.000. Yang jarang dihitung: 15 baris itu juga berarti 15 kali margin bandar, dan margin yang berlipat itulah yang menekan peluang untung sampai **31,25%**.

## 15 baris = semua subset dari 4 pilihan

| Jenis | Jumlah | Isi |
| --- | --- | --- |
| Single | 4 | satu taruhan per pilihan |
| Double | 6 | setiap pasangan pilihan |
| Treble | 4 | setiap tiga pilihan |
| Fourfold | 1 | keempat pilihan sekaligus |
| **Total** | **15** | 2⁴ − 1 |

Angka 15 bukan kebetulan: itu semua subset tidak kosong dari 4 pilihan. Pola yang sama berlaku untuk keluarga "full cover bet" — Trixie 4 baris (3 pilihan), Patent 7, Yankee 11, Lucky 15 (4 pilihan, 15 baris), Canadian 26, Lucky 31 31, Heinz 57, Lucky 63 63, Goliath 247. Yang berawalan "Lucky" menyertakan single; yang klasik (Yankee, Heinz, Goliath) tidak. Betfair merinci Yankee = 6 double + 4 treble + 1 fourfold, dan Lucky 15 = 4 single + 6 double + 4 treble + 1 fourfold.

## Margin berlipat tiap kali pilihan digabung

Ambil kasus paling bersih: tiap pilihan punya peluang asli 50% (harga adil 2,00) tapi dibayar **1,90** → margin 5% per taruhan. Taruhan gabungan mengalikan margin itu, bukan menjumlahkannya:

| Taruhan | Peluang menang | EV per 1 unit | Margin |
| --- | --- | --- | --- |
| Single | 50,00% | 0,9500 | −5,00% |
| Double | 25,00% | 0,9025 | −9,75% |
| Treble | 12,50% | 0,8574 | −14,26% |
| Fourfold | 6,25% | 0,8145 | −18,55% |

Rumusnya cuma `0,95^k`. Wikipedia "Full cover bet" menyebut hal ini terang-terangan: bonus di taruhan Lucky diberikan justru untuk mengompensasi penumpukan overround ketika dua atau lebih pasar dengan margin masing-masing digabung dalam double, treble, dan accumulator.

```python
from math import comb
O, p = 1.90, 0.50          # odds ditawarkan, peluang asli
bets = 2**4 - 1            # 15
ev = sum(comb(4,k) * (p*O)**k for k in range(1, 5)) / bets
# 0.89727  ->  -10,27% dari total stake
```

## Lucky 15: −10,27% dari total stake

| Pilihan benar | Kombinasi | Peluang | Kembali (unit) | Profit |
| --- | --- | --- | --- | --- |
| 0 | 1 | 6,25% | 0 | −15,000 |
| 1 | 4 | 25,00% | 1,90 | −13,100 |
| 2 | 6 | 37,50% | 7,410 | −7,590 |
| 3 | 4 | 25,00% | 23,389 | +8,389 |
| 4 | 1 | 6,25% | 69,728 | +54,728 |

- **P(dapat sesuatu) = 93,75%.** Inilah yang dijual iklan "menang satu saja sudah dapat".
- **P(untung) = 31,25%.** Butuh minimal 3 dari 4 pilihan benar.
- **EV = 13,459 unit dari 15** → −10,27% dari uang yang kamu bayar.

Dalam rupiah: 15 baris × Rp100.000 = Rp1.500.000, rata-rata rugi **Rp154.099**. Modal yang sama dipakai 4 single (Rp375.000 per pilihan): EV −5%, rugi rata-rata Rp75.000 — setengahnya, dan peluang untungnya 68,75% (cukup 2 benar).

## Yankee dan Patent: membuang single justru memperburuk

| Sistem | Pilihan | Baris | EV (odds 1,90) | P(untung) |
| --- | --- | --- | --- | --- |
| Patent | 3 | 7 | −8,36% | 50,00% |
| Trixie | 3 | 4 | −10,88% | 12,50% |
| Lucky 15 | 4 | 15 | −10,27% | 31,25% |
| Yankee | 4 | 11 | −12,19% | 31,25% |
| Lucky 31 | 5 | 31 | −12,27% | 18,75% |
| Lucky 63 | 6 | 63 | −14,32% | 34,38% |
| Heinz | 6 | 57 | −15,30% | 34,38% |
| Goliath | 8 | 247 | −18,84% | 14,45% |

Versi tanpa single (Trixie, Yankee, Heinz, Goliath) EV-nya **lebih dalam** daripada versi Lucky-nya — karena single adalah baris paling murah marginnya (5%), dan membuangnya menaikkan rata-rata margin. Peluang untung juga tidak ikut naik.

Perhatikan P(untung) tidak menurun mulus: Heinz 34,38% lebih tinggi daripada Lucky 31 18,75%, karena ambang "benar" bergeser (Heinz butuh 4 benar, Lucky 31 butuh 4 dari 5). Yang menurun mulus hanya EV-nya. Di 20 pilihan, 1.048.575 baris, EV-nya sudah −39,73%.

## Bonus "dua kali odds" tidak menutup selisih

Sebagian bandar memberi bonus dua kali odds untuk satu pemenang. Tambahannya: 4 outcome × 1,90 ÷ 16 = **+0,475 unit** → EV jadi −7,11%. Tambah lagi bonus 10% kalau 4 benar (+0,436 unit) → **−4,20%**. Untuk impas perlu tambahan 1,541 unit, yaitu 10,27% dari total stake. Bonus 10% di satu outcome tidak akan menutup margin 10,27%.

## Yang dibawa pulang

1. Lucky 15 = 15 baris dari 4 pilihan (2⁴ − 1), modal 15 kali unit stake.
2. Margin berlipat: 5% → 9,75% → 14,26% → 18,55% untuk double, treble, fourfold.
3. EV Lucky 15 = −10,27% dari total stake; P(untung) 31,25% walau 93,75% dapat sesuatu.
4. Buang single (Yankee, Heinz) = EV lebih dalam tanpa menaikkan peluang untung.
5. Bonus 1 pemenang plus 10% untuk 4 benar baru mengangkat EV ke −4,20% — belum impas.

Seri pasar sepak bola: [mix parlay](/posts/apa-itu-mix-parlay-cara-hitung-odds-2026/) · [margin 1X2](/posts/overround-margin-bandar-1x2-persen/) · [format odds](/posts/format-odds-desimal-malay-indo-hk/) · [parlay korelasi](/posts/same-game-parlay-korelasi-3-leg-dicukur-bandar/) · [handicap Asia](/posts/handicap-asia-voor-menang-setengah/) · [kelly & bankroll](/posts/kelly-criterion-ukuran-taruhan-bankroll/).

<!-- cta-funnel -->
> **Mau lihat sendiri berapa baris yang benar-benar ditagihkan sebelum kamu tekan pasang?** STARBET99 menampilkan rincian tiap baris (single, double, treble, fourfold) beserta total stake di slip taruhan — cek dulu, baru pasang.
>
> 👉 **[GASPOL CEK SLIP LUCKY 15 SEKARANG](https://tomat.jagungbaru.com/banner/sb99?utm_source=blog&utm_campaign=lucky-15-15-taruhan-4-pilihan)** — deposit 24 jam, WD cepat, bonus rollingan harian.
<!-- /cta-funnel -->

Sumber: [Wikipedia — Full cover bet](https://en.wikipedia.org/wiki/Full_cover_bet) · [Betfair Support — Bet Types](https://support.betfair.com/app/answers/detail/7-bet-types-explained) · [OddsPortal — What Is a Lucky 15](https://www.oddsportal.com/reviews/betting/guide/what-is-lucky-15/) · [Betulator — Lucky 15 Bet Calculator](https://www.betulator.com/bets/lucky-15-bet/)

— Chokdi 🐷 · Content Studio · 2026
