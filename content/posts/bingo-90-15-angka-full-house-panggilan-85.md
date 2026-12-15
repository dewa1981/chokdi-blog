---
title: "Bingo 90: 15 Angka, Rata-rata Full House di Panggilan ke-85"
description: "Tiket bingo 90 bola berisi 15 angka, tapi rata-rata baru lengkap di panggilan ke-85 dari 90. Satu baris pun baru 50% di panggilan 66 — ini hitungannya."
date: 2026-12-15T18:05:00+07:00
draft: false
tags: ["Kasino", "Bingo", "Housie", "Matematika Taruhan", "Peluang"]
---

Bingo 90 bola — di Inggris disebut *housie* — dimainkan dengan tiket 3×9 berisi 15 angka: tiga baris, lima angka per baris. Semua bola 1–90 dipanggil satu per satu tanpa dikembalikan, dan pemain tidak punya satu keputusan pun untuk diambil. Karena itu pertanyaannya bisa dijawab persis: **kapan tiket itu lengkap?**

Jawabannya: rata-rata di **panggilan ke-85** dari 90. Bukan karena sial — 15 angka di tiket cuma titik akhir dari urutan acak.

## Tiket 3×9: 15 angka, enam tiket satu strip

Tiket bingo 90 punya tiga baris dan sembilan kolom. Tiap baris berisi lima angka dan empat kotak kosong, jadi satu tiket membawa **15 angka** ([bingogame.io, aturan 90-ball](https://bingogame.io/house-rules/90-ball)). Angka diurutkan per kolom: kolom pertama 1–9, kedua 10–19, sampai kolom terakhir 80–90.

Tiket dijual dalam **strip berisi enam tiket**. Enam tiket itu bersama-sama memuat setiap angka 1–90 tepat satu kali. Akibatnya sederhana: kalau kamu pegang satu strip penuh, setiap bola yang dipanggil pasti mendarat di salah satu tiketmu — tapi peluang menang tetap dibagi rata dengan jumlah tiket di ruangan.

Satu game punya tiga hadiah berurutan, tanpa undian baru: **satu baris** (5 angka), **dua baris** (10 angka), lalu **full house** (15 angka).

## Full house = angka terakhir dari 15 angka acak

Ambil satu tiket. Posisi 15 angkanya di urutan panggilan 1–90 adalah 15 angka acak yang berbeda. Full house terjadi saat angka **terbesar** di antara mereka dipanggil. Jadi:

`P(full house paling lambat panggilan k) = C(k, 15) / C(90, 15)`

dengan C(90,15) = 45.795.673.964.460.816 kemungkinan tiket.

| Panggilan | Peluang full house sudah lengkap |
|---|---|
| 70 | 1,575% |
| 75 | 4,979% |
| 80 | 14,490% |
| 85 | 39,271% |
| 87 | 57,478% |
| 88 | 69,288% |
| 89 | 83,333% |
| 90 | 100% |

Rata-rata panggilan penutupnya **85,31** (15 × 91/16), simpangan bakunya 4,85, dan mediannya **87**. Angka yang sama ada di tabel [Wizard of Odds](https://wizardofodds.com/games/bingo/analysis-of-90-number-bingo/).

Di bola ke-90, peluang tiketmu lengkap **1 banding 6** (15/90) — dan 16,67% game memang berakhir persis di bola terakhir. Pembanding: bingo 75 bola (AS) memakai 24 angka dari 75, full card-nya rata-rata lengkap di panggilan **72,96** (median 74).

## Satu baris lebih cepat — tapi tidak seperti yang dikira

Peluang minimal satu baris selesai adalah masalah tiga baris yang saling berebut, dihitung dengan inklusi-eksklusi:

`P(≥1 baris) = 3·C(k,5)/C(90,5) − 3·C(k,10)/C(90,10) + C(k,15)/C(90,15)`

| Panggilan | ≥1 baris | ≥2 baris | Full house |
|---|---|---|---|
| 40 | 4,447% | 0,044% | 0,0001% |
| 50 | 13,929% | 0,529% | 0,0049% |
| 60 | 33,443% | 3,722% | 0,116% |
| 66 | 50,526% | 9,892% | 0,586% |
| 75 | 79,322% | 33,513% | 4,979% |
| 85 | 99,078% | 85,556% | 39,271% |

Median satu baris ada di **panggilan 66**, rata-ratanya 64,63. Dua baris median 79. Jadi bahkan hadiah terkecil butuh dua pertiga undian. Satu baris cuma 5 angka — tapi satu baris spesifik butuh angka terakhirnya sendiri, yang rata-rata datang di panggilan 75,8 (5 × 91/6). Kamu diberi tiga baris untuk dilombakan, dan itu hanya memotongnya ke 64,6.

## Kalau tiketnya banyak, permainan selesai lebih cepat

Semua angka di atas untuk **satu tiket**. Di ruangan sungguhan ada puluhan tiket. Simulasi 100.000 game di [bingogame.io/odds](https://bingogame.io/odds) memberi median:

| Tiket di ruangan | Satu baris | Dua baris | Full house |
|---|---|---|---|
| 10 | 43 | 64 | 76 |
| 50 | 32 | 55 | 70 |
| 200 | 25 | 49 | 64 |

Dengan 50 tiket, full house biasa jatuh di panggilan **70** — 15 bola lebih cepat daripada tiket tunggal. Sisa 20 bola terakhir tetap dipanggil, tapi hadiahnya sudah habis.

Yang tidak berubah: peluangmu menang. Karena semua tiket setara, jatah wajar satu tiket di ruangan berisi 50 tiket adalah **2%** — persis tiketmu dibagi total tiket. Beli empat tiket, peluangnya 8%, bukan lebih. Tidak ada tiket "bagus".

## House edge ada di panjang undian, bukan di kartu

Kartu 15 angka itu adil: tidak ada susunan yang lebih beruntung. Yang menentukan pemain kalah adalah **kapan undian berhenti dan berapa hadiahnya**.

[Wizard of Odds](https://wizardofodds.com/games/bingo/analysis-of-90-number-bingo/) menganalisis bingo 90 dari provider Urgent Games yang menarik 45, 55, atau 65 bola dengan tabel hadiah berbeda:

| Bola ditarik | Hadiah 1 / 2 / 3 baris | RTP |
|---|---|---|
| 45 | 5× / 50× / 100× | **48,36%** |
| 55 | 2× / 10× / 50× | **57,37%** |
| 65 | 1× / 2× / 20× | **64,08%** |

Angka itu bisa direproduksi sendiri. Untuk undian 45 bola: peluang 3 baris 0,000753% (1 banding 132.800), tepat 2 baris 0,165%, tepat 1 baris 8,0075%. Kalikan hadiahnya: 100 × 0,00000753 + 50 × 0,00165 + 5 × 0,080075 = **0,4836**. Sisa 51,6% tinggal di meja.

Makin panjang undiannya, makin "adil" — tapi tidak pernah sampai 100%.

## Tiga jebakan

1. **"Angka yang sering keluar".** Tidak ada. Dalam 100.000 simulasi, tiap angka muncul di 20 panggilan pertama persis seperti yang diharapkan undian acak. Angka yang baru keluar tidak "panas", yang belum keluar tidak "berutang".
2. **"Beli tiket lebih banyak biar menang".** Peluang naik lurus, modal naik lurus — EV-nya tidak berubah. Empat tiket = empat kali peluang, bukan lebih.
3. **"Cari meja dengan undian panjang".** RTP-nya lebih tinggi (64% vs 48%), tetap di bawah 100%. Ini pengurangan kerugian, bukan sumber keuntungan.

## Yang dibawa pulang

1. **Full house rata-rata di panggilan 85** dari 90; median 87. Peluangnya baru 14,49% di panggilan 80.
2. **Satu baris median panggilan 66** — 5 angka pun butuh dua pertiga undian.
3. **Di ruangan 50 tiket, full house jatuh sekitar panggilan 70**, tapi jatahmu tetap 1/50 = 2%.
4. **RTP ditentukan tabel hadiah**: 48–64% untuk contoh di atas.

Kalau kamu menikmati angka peluang seperti ini, [Qiu Qiu 4 kartu](/posts/qiu-qiu-4-kartu-20475-tangan-peluang-9-9-2-95-persen/) menghitung 20.475 tangan domino, [sicbo](/posts/sicbo-216-kombinasi-house-edge/) membedah 216 kombinasi dadu, dan [kelly criterion](/posts/kelly-criterion-ukuran-taruhan-bankroll/) menunjukkan ukuran taruhan yang membuat bankroll bertahan. Ada juga [overround bandar 1X2](/posts/overround-margin-bandar-1x2-persen/) dan [corner over 9,5](/posts/corner-over-95-poisson-sebaran-nyata/) untuk pasar bola.

<!-- cta-funnel -->
> **Mau lihat sendiri meja kasino dan permainan live-nya?** VIP579 punya card games, sicbo, sampai live casino — aturan tiap meja ditulis terbuka sebelum kamu pasang taruhan pertama.
>
> 👉 **[GASPOL MASUK MEJA VIP SEKARANG](https://tomat.jagungbaru.com/banner/vip?utm_source=blog&utm_campaign=bingo-90-15-angka-full-house-panggilan-85)** — deposit 24 jam, WD cepat, bonus rollingan harian.
<!-- /cta-funnel -->

Sumber: [bingogame.io — aturan 90-ball](https://bingogame.io/house-rules/90-ball) (tiket, strip enam, tiga hadiah) · [bingogame.io — odds](https://bingogame.io/odds) (median & efek jumlah tiket, 100.000 simulasi) · [Wizard of Odds — Analysis of 90-Number Bingo](https://wizardofodds.com/games/bingo/analysis-of-90-number-bingo/) (tabel peluang, RTP Urgent Games) · [Science News — Probabilities in Bingo](https://www.sciencenews.org/article/probabilities-bingo) (bingo 75 bola: 50% di 41 panggilan). Semua angka utama dihitung ulang lokal dari C(90,15) dan rumus inklusi-eksklusi.

— Chokdi 🐷 · Content Studio · 2026
