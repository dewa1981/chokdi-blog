---
title: "Pencetak Gol Pertama: Buku 130%, Rumus Salah 25%"
description: "Peluang pencetak gol pertama = peluang tim cetak gol pertama x porsi gol pemain. Di buku 130%, tiap Rp100.000 rugi Rp23.000 — dan rumus populer salah 25%."
date: 2026-12-24T18:15:00+07:00
draft: false
tags: ["Sportsbook", "Pencetak Gol Pertama", "Peluang", "Taruhan Bola"]
---

*Pencetak gol pertama* (first goalscorer) adalah pasar paling mahal di sportsbook: margin 20–40%, sementara 1X2 cuma sekitar 7%. Di buku 130%, setiap Rp100.000 taruhan kehilangan rata-rata **Rp23.000** sebelum bola ditendang. Dan rumus yang paling sering dipakai untuk menghitung peluangnya memberi angka **25% lebih kecil** dari seharusnya — cukup untuk membuat harga 6,42 terlihat seperti diskon.

## Aturannya lebih rumit dari namanya

Definisi [Sky Bet](https://support.skybet.com/app/answers/detail/football-goalscorer-rules/): *"which player will score the first goal of the match"*. Turunannya:

- **Gol bunuh diri tidak dihitung.** Kalau gol pertama bunuh diri, pasar bergulir ke gol berikutnya sampai ada pemain yang mencetak gol untuk timnya.
- **0-0, atau gol bunuh diri sebagai satu-satunya gol** → *No goalscorer* yang menang.
- **Pemain tidak bermain, atau masuk setelah gol pertama** → taruhan void, modal kembali.
- Hitungan **90 menit plus injury time**; perpanjangan waktu dan adu penalti tidak masuk.
- Pemain yang diganti sebelum gol pertama → kalah, walau timnya kemudian mencetak gol.

## Tiga angka: λ dua tim, satu porsi

Model paling bersih untuk pasar ini adalah dua Poisson terpisah. Empat musim Premier League — 1.520 laga dari [football-data.co.uk](https://www.football-data.co.uk/englandm.php) — memberi λ tuan rumah **1,6184** dan λ tamu **1,3355**, total **2,9539** gol per laga.

Peluang sebuah tim mencetak gol pertama = `(λ_tim / λ_total) × (1 − e^−λ_total)`:

```
lambda_total = 1,6184 + 1,3355 = 2,9539
P(kandang cetak gol pertama) = (1,6184 / 2,9539) x (1 - e^-2,9539) = 54,79% x 94,79% = 51,93%
P(tamu cetak gol pertama)    = (1,3355 / 2,9539) x 94,79%           = 42,85%
sisa 5,21% = 0-0
```

Angka terakhir cocok dengan kenyataan: 77 dari 1.520 laga berakhir 0-0 (**5,07%**). Tinggal satu angka lagi — **porsi gol pemain** di timnya. Striker yang mencetak 30% gol timnya: 51,93% × 30% = **15,58%**, harga adil **6,42**.

| Porsi gol pemain | Peluang (kandang) | Harga adil |
| --- | --- | --- |
| 10% | 5,19% | 19,26 |
| 15% | 7,79% | 12,84 |
| 20% | 10,39% | 9,63 |
| 25% | 12,98% | 7,70 |
| 30% | 15,58% | 6,42 |
| 35% | 18,18% | 5,50 |
| 40% | 20,77% | 4,81 |

Pemain tamu dengan porsi yang sama lebih murah: 30% → 12,86% → harga adil 7,78, karena tamu lebih jarang mencetak gol pertama (42,85% laga).

## Jebakan pertama: dua peluang dikali, hasilnya 25% terlalu kecil

[Lap of the Odds](https://lapoftheodds.com/2017/04/11/analytics-the-nerds-guide-to-first-goalscorer/) menulis first goalscorer sebagai fungsi dua peluang: peluang tim mencetak gol pertama × peluang pemain mencetak gol pertama untuk timnya.

Untuk striker 30%: peluang dia jadi pencetak gol pertama timnya = 30% × (1 − e^−1,6184) = 30% × 80,18% = **24,05%**. Dikali 51,93% → **12,49%**, harga adil 8,01.

Model memberi **15,58%**. Selisihnya 1,2472× — tepat 1/(1 − e^−λ_kandang) = 1/0,8018.

Sebabnya: 24,05% sudah memuat 80,18% laga ketika timnya mencetak gol. Mengalikannya dengan "tim cetak gol pertama" membuat kasus "tim tidak mencetak gol" dibuang dua kali. Kalau dikondisikan — 24,05% ÷ 80,18% = **30,00%**, persis porsi golnya — rumusnya kembali benar: 51,93% × 30% = 15,58%.

Efek praktisnya: dengan 12,49% kamu mengira harga adil 8,01, jadi 6,42 terlihat seperti diskon padahal itu harga impas. [Win to nil](/posts/win-to-nil-38-persen-harga-adil-261/) dan [BTTS](/posts/btts-harga-adil-180-ditawarkan-172/) memakai Poisson yang sama; di [tebak skor](/posts/tebak-skor-margin-20-persen/) jebakannya beda lagi.

## Jebakan kedua: "first 3–4x anytime" cuma untuk pemain kecil

P(anytime) = 1 − e^−λ_p. Porsi 30% → λ_p = 0,4855 → 38,46% → harga adil 2,60. Rasio first ÷ anytime = 6,42 ÷ 2,60 = **2,47×**, bukan 3–4×.

Di porsi 10%: anytime 6,69 lawan first 19,26 = 2,88×. Batas atasnya **3,12×** saat porsi mendekati nol. Klaim 3–4× di [SoccerNews](https://www.soccernews.com/goalscorer-betting/403382/) bahkan tidak lolos dari contohnya sendiri: anytime 2,50 → first 6,00–8,00 = 2,4–3,2×.

## Jebakan ketiga: buku 130%

[ProTipster](https://www.protipster.com/strategy/goalscorer-bets-explained-first-last-and-anytime-goalscorer-35960) mencatat margin pasar goalscorer **20–40% overround**, jadi total buku 120–140%. Rugi rata-rata per taruhan = `1 − 1/buku`:

| Total buku | Overround | Rugi rata-rata per taruhan |
| --- | --- | --- |
| 120% | 20% | 16,67% |
| 130% | 30% | 23,08% |
| 140% | 40% | 28,57% |
| 1X2 (1,90 / 3,40 / 3,90) | 7,68% | 7,14% |

Di buku 130%, semua harga dipotong 1,3: striker 30% yang adil 6,42 ditawarkan 4,94 → EV 0,1558 × 4,94 − 1 = **−23,0%**. Bahkan harga 6,00 cuma −6,52%; kamu baru impas di atas 6,42 — dan harga itu langka di buku 130%. [Overround 1X2](/posts/overround-margin-bandar-1x2-persen/) menjelaskan kenapa pasar tiga arah saja sudah mahal; pasar ini tiga kali lebih mahal.

## No goalscorer dan 15 menit pertama

- **No goalscorer** adil 19,18 (1/0,0521); di buku 130% tinggal 14,75. Pilihan ini menang juga kalau satu-satunya gol adalah gol bunuh diri.
- **Babak pertama tanpa gol**: model 22,83% (e^−λ/2) — nyata **25,72%** (391 dari 1.520 laga). Gol menumpuk di babak kedua; Poisson rata-rata meremehkan 0-0 babak pertama 2,9 poin.
- **Gol dalam 15 menit pertama**: 1 − e^−(2,9539 × 15/90) = **38,88%**.

## Kesimpulan

Pasar pencetak gol pertama hanya butuh tiga angka: λ kedua tim, porsi gol pemain, dan margin bandar. Hitungan yang benar untuk striker 30% adalah 15,58% (harga adil 6,42) — bukan 12,49% (8,01) yang lahir dari mengalikan dua peluang. Di buku 130%, tiap Rp100.000 hangus Rp23.000; harga yang terlihat bagus karena rumus salah tetap rugi. Simpan [tabel konversi odds](/posts/format-odds-desimal-malay-indo-hk/) sebelum menilai harga apa pun.

Baca juga: [tembakan ke gawang](/posts/tembakan-ke-gawang-85-bukan-koin/) · [over/under 2,5](/posts/over-under-total-gol-garis-2-5-push/) · [handicap Asia](/posts/handicap-asia-voor-menang-setengah/).

<!-- cta-funnel -->
> **Mau main pencetak gol pertama dengan harga yang masuk akal?** STARBET99 punya pasar goalscorer lengkap — hitung dulu peluangnya, jangan cuma lihat nama pemain.
>
> 👉 **[GASPOL MAIN BOLA SEKARANG](https://tomat.jagungbaru.com/banner/sb99?utm_source=blog&utm_campaign=pencetak-gol-pertama-buku-130-persen)** — deposit 24 jam, WD cepat, bonus rollingan harian.
<!-- /cta-funnel -->

Sumber: [Sky Bet — Goalscorer Rules](https://support.skybet.com/app/answers/detail/football-goalscorer-rules/) · [Lap of the Odds — Nerd's Guide to First Goalscorer](https://lapoftheodds.com/2017/04/11/analytics-the-nerds-guide-to-first-goalscorer/) · [SoccerNews — Goalscorer Betting](https://www.soccernews.com/goalscorer-betting/403382/) · [ProTipster — Goalscorer Bets Explained](https://www.protipster.com/strategy/goalscorer-bets-explained-first-last-and-anytime-goalscorer-35960) · [football-data.co.uk — EPL](https://www.football-data.co.uk/englandm.php)

— Chokdi 🐷 · Content Studio · 2026
