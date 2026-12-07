---
title: "BTTS: Harga Adil 'Kedua Tim Cetak Gol' 1,80, Ditawarkan 1,72"
date: 2026-12-07T18:14:00+07:00
draft: false
tags: ["Sportsbook", "BTTS", "Peluang", "Taruhan Bola"]
---

Pasar BTTS (*both teams to score* / kedua tim cetak gol) kelihatan paling gampang di papan: cuma Yes atau No, tanpa handicap, tanpa urusan skor tepat. Justru karena kelihatan gampang, harganya jarang diperiksa. Padahal dengan dua angka gol yang wajar — 1,6 untuk tuan rumah dan 1,1 untuk tamu — **harga adil BTTS Yes adalah 1,80**. Kalau yang ditawarkan 1,72, kamu sudah membayar margin 5,76% sebelum bola ditendang, dan nilai harapannya **−4,35% per taruhan**.

## Aturan mainnya dulu: 90 menit, bukan 120

Sebelum menghitung apa pun, pastikan pasar yang kamu buka memang pasar yang kamu kira:

- BTTS menang kalau **kedua tim mencetak minimal satu gol dalam 90 menit plus injury time**. Perpanjangan babak dan adu penalti tidak dihitung, dan aturan ini tertulis di panduan [SBO.net](https://www.sbo.net/strategy/both-teams-to-score/) maupun [BettingStats](https://bettingstats.org/blog/result-and-both-teams-to-score-betting-explained).
- Gol bunuh diri tetap dihitung untuk tim yang dikreditkan golnya, jadi 1-1 hasil *own goal* tetap "Yes".
- 1-0, 2-0, 0-1, dan 0-0 semuanya "No"; 1-1, 2-1, dan 3-2 "Yes".
- Dasar terjadinya BTTS ditentukan liga, bukan feeling. Hitungan lima musim (2021-22 sampai 2025-26) atas 1.900 laga Liga Inggris memberi **55,3%**, dan 1.530 laga Bundesliga memberi **60,1%** — angka yang dipublikasikan [Sports Betting Ontario](https://sportsbettinginontario.ca/both-teams-to-score/).

## Harga adil lahir dari dua angka, bukan dari feeling

Kalau gol tuan rumah dan gol tamu dimodelkan sebagai dua Poisson yang berdiri sendiri, peluang BTTS cuma soal dua rata-rata gol:

**P(BTTS) = (1 − e^−λtuan rumah) × (1 − e^−λtamu)**

Untuk 1,6 dan 1,1 hasilnya (1 − 0,2019) × (1 − 0,3329) = **53,24%**, atau harga adil **1,878**. Angka ini sama dengan contoh yang dihitung BettingStats untuk pasangan λ yang sama (53,2%).

| λ tuan rumah | λ tamu | Peluang BTTS Yes | Harga adil |
|---|---|---|---|
| 1,60 | 1,10 | 53,24% | 1,878 |
| 1,30 | 1,30 | 52,92% | 1,890 |
| 2,20 | 0,70 | 44,76% | 2,234 |
| 2,00 | 1,60 | 69,01% | 1,449 |
| 1,90 | 1,90 | 72,32% | 1,383 |
| 0,90 | 0,90 | 35,22% | 2,840 |

Perhatikan baris keempat dan kelima: dua tim yang sama-sama kuat justru membuat BTTS **sering** terjadi (72,32%), sehingga harganya turun ke 1,383 — bukan naik. Sebaliknya, laga dua tim bertahan (0,9/0,9) cuma 35,22%, harga adil 2,84. Jadi "dua tim besar" bukan alasan otomatis BTTS mahal.

## Koreksi skor rendah: 53,24% jadi 55,61%

Model independen punya satu lubang: ia menganggap gol tuan rumah dan gol tamu tidak saling memengaruhi. Di lapangan, skor rendah punya koreksi Dixon-Coles yang menggeser empat sel: 0-0 dari 6,72% ke **7,90%**, 1-0 dari 10,75% ke **9,57%**, 0-1 dari 7,39% ke **6,21%**, dan 1-1 dari 11,83% ke **13,01%** — masing-masing ±1,18 poin persen, persis tabel yang dipublikasikan [ImpliedScore](https://impliedscore.com/maher-dixon-coles-football-models/).

Efek nettonya ke BTTS: 0-0 dan 1-0/0-1 saling meniadakan, tinggal tambahan dari 1-1, sehingga peluangnya naik **2,37 poin** menjadi **55,61%** (harga adil **1,798**). Bandingkan dengan angka lapangan Liga Inggris **55,3%** (harga adil 1,808): tiga sumber berbeda — model, koreksi, dan lima musim hasil nyata — bertemu dalam selisih **0,31 poin**. Artinya modelnya bukan masalah. Harganya yang perlu diperiksa.

## Dari 1,80 ke 1,72: di mana margin 5,76% lahir

Pasar dua arah selalu menjumlah melebihi 100%, dan selisih itulah ongkos kamu:

| Harga Yes | Harga No | Total implied | Margin |
|---|---|---|---|
| 1,80 | 2,00 | 105,56% | 5,56% |
| 1,72 | 2,10 | 105,76% | 5,76% |
| 1,66 | 2,20 | 105,70% | 5,70% |
| 1,62 | 2,35 | 104,28% | 4,28% |
| 1,90 | 1,90 | 105,26% | 5,26% |

Di harga 1,72, titik impasnya adalah **58,14%** — sementara model sudah dikoreksi cuma memberi **55,61%**. Selisih 2,53 poin itu langsung jadi nilai harapan negatif:

- pakai model independen (53,24%): **−8,42%**, atau rugi Rp8.421 per taruhan Rp100.000;
- pakai angka koreksi (55,61%): **−4,35%** (Rp4.352);
- pakai angka lapangan Liga Inggris (55,3%): **−4,88%** (Rp4.884).

Ini bukan teori. Pengukuran 13 sportsbook di Ontario atas 10 laga Liga Inggris (21–23 November 2026) menemukan margin pasar BTTS bergerak dari **3,94% di Pinnacle sampai 9,04% di BET99**, dan di satu operator margin BTTS-nya **tiga kali** margin pasar 1X2 di laga yang sama. Dengan margin sebesar itu, keberuntungan bukan strategi: pada odds 1,72, peluang kamu selesai untung setelah 50 taruhan hanya **24,39%**, setelah 200 taruhan **8,26%**, dan setelah 800 taruhan **0,28%**.

## "No" bukan taruhan 0-0

Kesalahan kedua yang paling sering: menganggap BTTS No sama dengan bertaruh 0-0. Isi sebenarnya dari 46,76% peluang "No" untuk λ 1,6/1,1 adalah:

| Skor | Peluang | Porsi dari semua "No" |
|---|---|---|
| 0-0 | 6,72% | 14,37% |
| 1-0 | 10,75% | 23,00% |
| 0-1 | 7,39% | 15,81% |
| 2-0 | 8,60% | 18,40% |

Jadi hampir **41,4% dari "No" adalah clean sheet 1-0 atau 2-0** — taruhan bahwa tim favorit tidak kebobolan, bukan taruhan bahwa tidak ada gol sama sekali. Konsekuensinya, BTTS No berkorelasi dengan Under 2,5 dan dengan kemenangan *to nil*; memakainya sebagai "asuransi" di parlay yang penuh laga berbau gol justru menumpuk risiko yang sama, bukan menyebarnya.

## BTTS + Over 2,5 bukan dua koin terpisah

Gabungkan BTTS Yes dengan Over 2,5 di laga yang sama, lalu hitung dari grid skor: peluangnya **41,42%** (harga adil **2,4145**). Kalau kamu mengalikan dua peluang pasar seperti koin independen, hasilnya hanya 26,96% — **selisih 14,45 poin persen**. Karena itu, kalau ada yang menawarkan gabungan "BTTS & Over 2,5" di harga 2,10, harga itu menyiratkan 47,62% padahal kenyataannya 41,42%, dan nilai harapannya sudah **−13,03%** sebelum kamu klik pasang.

## Checklist empat baris sebelum pasang

1. Baca aturan settlement: 90 menit atau termasuk perpanjangan?
2. Turunkan λ kedua tim, hitung (1 − e^−λh)(1 − e^−λa), lalu koreksi skor rendah.
3. Bandingkan harga pasar dengan harga adil — bukan dengan firasat.
4. Periksa isi "No": clean sheet favorit, atau benar-benar tanpa gol?

Pasar yang kelihatan sederhana justru tempat margin paling mudah disembunyikan. [Cara membaca garis over/under 2,5](/posts/over-under-total-gol-garis-2-5-push/), [handicap Asia voor](/posts/handicap-asia-voor-menang-setengah/), dan [margin tebak skor 20%](/posts/tebak-skor-margin-20-persen/) memakai logika yang sama: satu model gol, satu grid skor, lalu bandingkan dengan papan. Kalau mau melihat bagaimana sembilan kombinasi HT/FT dibentuk dari grid yang sama, ada di [artikel HT/FT](/posts/ht-ft-sembilan-kombinasi-margin-20-persen/).

<!-- cta-funnel -->
> **Mau lihat harga BTTS sungguhan, bukan contoh di artikel?** Buka pasar bola STARBET99 dan bandingkan sendiri harga Yes/No di liga yang kamu ikuti — modal Rp5.000 sudah bisa mulai.
>
> **[LIHAT PASAR BOLA & DAFTAR SEKARANG →](https://tomat.jagungbaru.com/banner/sb99?utm_source=blog&utm_campaign=btts-harga-adil)**

*Artikel ini bagian dari seri "cara baca pasar" — semua angka dihitung ulang dari grid Poisson dan koreksi Dixon-Coles di mesin kami, bukan dikutip dari brosur bandar.*
