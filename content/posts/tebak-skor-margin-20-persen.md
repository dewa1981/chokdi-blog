---
title: "Tebak Skor: Margin 20 Persen di Balik Odds 7,05"
date: 2026-11-29T18:12:00+07:00
draft: false
tags: ["Sportsbook", "Taruhan", "Matematika"]
---

# Tebak Skor: Margin 20 Persen di Balik Odds 7,05

Odds tebak skor selalu terlihat besar — 7,00 untuk 1-1, 12,00 untuk 0-0 — dan justru di situ jebakannya. Pasar *correct score* punya margin bandar paling gemuk di sportsbook: **15–25%**, sementara 1X2 cuma 4–5%. Artikel ini membedah dari mana harga itu datang dan berapa ongkos sebenarnya untuk satu baris "1-1".

## Harga tebak skor lahir dari dua angka

Bandar tidak menebak skor. Mereka memasang **expected goals (xG)** tiap tim, lalu menghitung peluang tiap jumlah gol pakai distribusi Poisson: `P(k) = (λ^k × e^−λ) / k!`. Peluang skor akhir = peluang gol tuan rumah × peluang gol tamu.

Contoh xG 1,6 untuk tuan rumah dan 1,1 untuk tamu: 1X2-nya **48,96% / 24,89% / 26,15%** — adilnya 2,04 / 4,02 / 3,82. Delapan skor teratas:

| Skor | Peluang asli | Odds adil (1/p) | Ditawarkan (margin 20%) |
|---|---|---|---|
| 1-1 | 11,83% | 8,45 | 7,05 |
| 1-0 | 10,75% | 9,30 | 7,75 |
| 2-1 | 9,46% | 10,57 | 8,81 |
| 2-0 | 8,60% | 11,62 | 9,69 |
| 0-1 | 7,39% | 13,53 | 11,27 |
| 0-0 | 6,72% | 14,88 | 12,40 |
| 1-2 | 6,51% | 15,37 | 12,81 |
| 2-2 | 5,21% | 19,21 | 16,01 |

Lihat baris pertama. 1-1 sebenarnya terjadi **1 dari 8,45** pertandingan (11,83%), tapi dihargai 7,05 — pasar bilang "1 dari 7,05" alias **14,19%**. Selisih 2,36 poin persen itu bukan salah hitung; itu margin yang kamu bayar di baris paling populer sekalipun.

## Kenapa disebut margin 20 persen

Cara mengukur margin: ubah semua odds jadi peluang tersirat (1/odds), lalu jumlahkan. Pasar adil berjumlah 100%. Grid 0-0 sampai 4-4 menutup **97,10%** kemungkinan skor; kalau tiap baris diberi margin 20%, total peluang tersiratnya **116,52%**. Dengan margin 15% jadi 111,67%, dengan 25% jadi 121,38%.

Bandingkan dengan pasar lain — ongkos untuk satu opini yang sama, beda harga:

| Pasar | Overround lazim |
|---|---|
| Asian handicap | 1–3% |
| 1X2 liga besar | 4–5% |
| Over/Under 2,5 | 4–6% |
| BTTS (both teams to score) | 5–8% |
| **Tebak skor** | **15–25%** |

Untuk satu pandangan yang sama — "gol sedikit, tuan rumah menang tipis" — kamu bisa memilih handicap -0,5 dengan ongkos sekitar 3% atau tebak skor 1-0 dengan ongkos 20%: hampir tujuh kali lipat.

## Tiga jebakan yang paling mahal

**1. Skor favorit tetap kalah 88% dari waktu.** 1-1 cuma 11,83%, padahal itu skor paling mungkin. Setelah lima pertandingan, peluang belum pernah kena 1-1 masih **53,29%**. Odds besar bukan kompensasi; itu cermin peluang kecil.

**2. "Skor lainnya" bukan tempat berlindung.** Grid 0-4 hanya menutup 97,10%; sisa **2,90%** (5-0, 4-3, 6-1, dan sejenisnya) masuk keranjang *any other score*. Harga adil keranjang itu 34,50. Kalau di meja kamu ditawarkan 12,00, pasar bilang peluangnya 8,33% padahal aslinya 2,90% — baris itu dijual **2,87 kali** harga adilnya.

**3. Menutup banyak skor tidak menghapus margin.** Rumus dutching: taruhan per skor = total × (1/odds skor itu) ÷ jumlah (1/odds semua skor). Menutup 8 skor teratas dengan modal Rp400.000 (1-1 Rp71.180, 1-0 Rp64.709, 2-1 Rp56.944, 2-0 Rp51.767, 0-1 Rp44.488, 0-0 Rp40.443, 1-2 Rp39.149, 2-2 Rp31.319) membayar **Rp501.487** kalau salah satu kena — odds efektif cuma 1,254. Masalahnya delapan skor itu hanya menutup **66,47%** kemungkinan: **33,53%** modal hangus total, dan EV-nya tetap **−16,67%**, sama seperti bertaruh satu baris.

## Hitungan rupiah: Rp5 juta masuk, Rp4,17 juta kembali

Seratus taruhan Rp50.000 di 1-1 (total Rp5.000.000) dengan odds 7,05: harapan kena 11,83 kali × Rp352.500 = **Rp4,17 juta**. Artinya **−Rp830 ribu (−16,6%)** — dan itu kalau kamu konsisten menebak skor paling mungkin di setiap pertandingan.

Checklist sebelum pasang tebak skor:

- Hitung peluang skor target dari xG dan Poisson, jangan dari feeling.
- Bandingkan odds bandar dengan odds adil (1/peluang). Selisih di atas 10% berarti kamu bayar terlalu mahal.
- Jangan pasang tebak skor plus over/under untuk pandangan yang sama — dua margin untuk satu opini.
- Kalau cuma yakin arah hasil, 1X2 atau handicap jauh lebih murah ongkosnya.

Tebak skor itu pasar paling mahal di sportsbook: cocok untuk taruhan kecil dengan keyakinan spesifik, bukan untuk mengejar "sekali kena bayar semua".

<!-- cta-funnel -->
> Mau lihat sendiri selisih harga tebak skor dan handicap di pertandingan yang sama? Buka **STARBET99**, bandingkan pasar Correct Score dengan Asian Handicap, baru putuskan.
>
> [**CEK PASAR TEBAK SKOR SEKARANG**](https://tomat.jagungbaru.com/banner/sb99?utm_source=blog&utm_campaign=tebak-skor-margin-20-persen)

Baca juga: [Handicap Asia: Voor 0,25 Bikin Menang Setengah](/posts/handicap-asia-voor-menang-setengah/), [Over/Under 2,5: Garis yang Bisa Push](/posts/over-under-total-gol-garis-2-5-push/), dan [Format Odds Desimal, Malay, Indo, HK](/posts/format-odds-desimal-malay-indo-hk/).

— Chokdi 🐷 · Content Studio · 2026
