---
title: "Wasit Keras Premier League: 3,49 vs 4,42 Kartu, Belum Terbukti"
date: 2027-01-01T18:10:00+07:00
description: "1.700 laga Premier League 5 musim: wasit paling keras 4,42 kartu kuning per laga, paling santai 3,49. Chi² 23,6 di bawah ambang 28,9 — selisih itu belum terbukti."
draft: false
tags: ["Sepak Bola", "Wasit", "Kartu", "Matematika Taruhan"]
---

Wasit adalah variabel yang paling sering dijual di pasar kartu. StatPair menyebutnya "the most overlooked input in cards and fouls betting" dan menghitung wasit paling keras Premier League 2025/26 memberi 71% lebih banyak kartu kuning daripada yang paling santai. Kami uji klaim itu pada 1.700 laga Premier League lima musim — 36 wasit, 6.668 kartu kuning. Hasilnya: rentang 3,49 sampai 4,42 kartu per laga belum bisa dibedakan dari kebetulan (chi² 23,6; ambang 5% 28,9).

## Klaim: wasit adalah pengali

Versi yang beredar: tiap wasit punya "kepribadian kartu" yang menetap, jadi angka historisnya bisa dikalikan ke garis laga. Tabelnya biasa terlihat begini — Stuart Attwell 4,68 kartu kuning per laga di 2025/26, Craig Pawson 2,74, selisih 71%. PredictStats mencatat 4,7 lawan 2,7 dari 21–25 laga. Angka itu benar sebagai rata-rata satu musim. Pertanyaan yang belum dijawab: apakah selisihnya bertahan ketika wasit yang sama diuji di laga lain?

Hitungan kami untuk 2025/26 sedikit beda (Attwell 4,60; Pawson 2,67) karena sumber dan cara hitungnya beda — kesimpulannya tidak.

## 1.700 laga, rata-rata 3,92 kartu

Data: CSV football-data.co.uk, kolom Referee, HY, AY, HR, AR — lima musim Premier League, 2022/23 sampai 2026/27 (sampai 31 Desember 2026), 1.700 laga, 36 wasit.

| Musim | Laga | Kuning/laga | Merah/laga |
| --- | --- | --- | --- |
| 2022/23 | 380 | 3,59 | 0,07 |
| 2023/24 | 380 | 4,17 | 0,15 |
| 2024/25 | 380 | 4,05 | 0,14 |
| 2025/26 | 380 | 3,75 | 0,10 |
| 2026/27\* | 180 | 4,20 | 0,18 |
| **Semua** | **1.700** | **3,92** | **0,12** |

\*Sampai 31 Desember 2026. Simpangan baku per laga 2,05 kartu — kartu kuning nyaris Poisson, seperti yang kami pakai di artikel booking points.

## 17 wasit, 50 laga atau lebih

| Wasit | Laga | Kuning/laga | z |
| --- | --- | --- | --- |
| J Brooks | 80 | 4,42 | +2,17 |
| P Bankes | 86 | 4,20 | +1,25 |
| S Hooper | 99 | 4,18 | +1,25 |
| R Jones | 98 | 4,12 | +0,95 |
| D England | 83 | 4,12 | +0,88 |
| T Harrington | 53 | 3,75 | −0,61 |
| A Madley | 100 | 3,73 | −0,94 |
| C Pawson | 93 | 3,70 | −1,04 |
| P Tierney | 76 | 3,66 | −1,11 |
| M Oliver | 119 | 3,49 | −2,30 |

z = (rata-rata wasit − 3,92) ÷ (2,05 ÷ akar jumlah laga). Dua ekstrem: J Brooks +2,17, M Oliver −2,30. Kalau semua wasit sebenarnya sama, peluang menemukan satu nama dengan |z| di atas 2,3 di antara 17 orang sekitar 31% — jadi ini belum apa-apa.

## Chi² 23,6 di bawah ambang 28,9

Uji yang tepat untuk "apakah ada wasit yang beda" adalah chi-kuadrat: jumlahkan (rata-rata wasit − rata-rata liga)² × jumlah laga, lalu bagi dengan varians 4,21. Untuk 19 wasit dengan 40 laga atau lebih (1.580 laga): 23,2 — dan 23,6 setelah rata-rata musim disesuaikan. Dua-duanya 18 derajat kebebasan; ambang 5% 28,87, p sekitar 0,17. Belum cukup bukti.

Bacaan yang lebih jujur: sebaran rata-rata 19 wasit itu 0,254 kartu, sedangkan derau murni (2,05 ÷ akar laga) sudah 0,234. Kalau memang ada beda asli antar wasit, ukurannya sekitar 0,1 kartu per laga — 2,5% dari rata-rata, terlalu kecil untuk menutup margin.

## Belah dua: yang keras di awal tidak keras di akhir

Uji kedua lebih mudah dicerna. Ambil 19 wasit dengan ≥40 laga, belah laga mereka dua paruh menurut urutan waktu, lalu korelasikan rata-rata paruh pertama dengan paruh kedua: r = 0,05. Belah menurut musim (2022/23–2023/24 lawan sisanya): r = 0,05 dari 18 wasit. Mendekati nol.

Uji ketiga out-of-sample: wasit yang paruh pertamanya di atas 3,92 kartu dilabeli "keras", sisanya "santai", lalu lihat paruh keduanya.

| Kelompok dari paruh 1 | Laga paruh 2 | Over 40,5 poin |
| --- | --- | --- |
| "Keras" (≥3,92) | 336 | 41,4% |
| "Santai" (<3,92) | 459 | 42,0% |

Selisih 0,7 poin persen dan arahnya terbalik. Label wasit dari 40+ laga tidak memprediksi apa pun.

## 25 laga tidak cukup untuk menilai wasit

Kenapa tabel 2025/26 terlihat dramatis? Sampelnya kecil. Dengan simpangan 2,05 kartu per laga, rata-rata 25 laga punya selang kepercayaan 90% ±0,68 kartu: Attwell 4,68 artinya 4,0 sampai 5,4. Di 80 laga: ±0,38 (±0,45 di 95%). Untuk mengunci angka seorang wasit dalam ±0,2 kartu butuh 405 laga — sekitar 16 musim. Situs statistik wasit pun menulis hal yang sama dengan kata lain: satu musim seorang wasit adalah sampel kecil, dan untuk 53 laga Andy Madley rentang 90% rata-rata sebenarnya 3,2–4,3 kartu.

## Yang nyata: bias kandang, bukan nama wasit

Yang konsisten di data ini bukan nama wasit, tapi sisi lapangan. Dari 6.668 kartu kuning, tuan rumah menerima 45,86% (1,80 lawan 2,12 per laga). Uji heterogenitasnya: chi² 21,2 (18 df, p = 0,27) — bias ini sama untuk semua wasit. Literatur menunjukkan arah yang sama: Reade, Schreyer & Singleton (Economic Inquiry, 2022) membandingkan 160 laga tanpa penonton dengan 33.000+ laga lain — wasit memberi kartu kuning ke pemain tamu lebih jarang, selisihnya lebih dari sepertiga kartu per laga atau satu kartu per 22 pelanggaran; kemenangan tuan rumah turun dari 46% ke 36%.

## Empat hal untuk dipakai

- Jangan kalikan "faktor wasit" dari tabel 25 laga — selang kepercayaannya ±0,68 kartu.
- Kalau mau pakai angka wasit: minimal dua musim (60–80 laga) dan tulis selangnya.
- Yang lebih stabil: sisi lapangan. Tuan rumah menerima 45,86% kartu kuning.
- Bisa diuji ulang: CSV football-data.co.uk (Referee, HY, AY, HR, AR) dan 20 baris awk.

<!-- cta-funnel -->
> Selisih antar wasit belum terbukti, tapi garis kartu tetap dibuka tiap hari — dan di situlah margin bekerja. Kalau mau lihat sendiri garis booking points dan kartu laga pekan ini, [buka pasarnya di sini](https://tomat.jagungbaru.com/banner/sb99?utm_source=blog&utm_campaign=wasit-keras-premier-league-chi-kuadrat).
<!-- /cta-funnel -->

Baca juga: [booking points garis 40,5](/posts/booking-points-garis-405-bukan-50-50/), [tuan rumah menang 43,79%](/posts/tuan-rumah-menang-4379-persen-028-gol/), [overround 1X2](/posts/overround-margin-bandar-1x2-persen/), [offside VAR toleransi 5 cm](/posts/offside-var-toleransi-5-cm-satu-frame/), [corner over 9,5](/posts/corner-over-95-poisson-sebaran-nyata/), [handicap Asia](/posts/handicap-asia-voor-menang-setengah/).

Sumber: football-data.co.uk (5 musim Premier League, 1.700 laga, kolom Referee/HY/AY/HR/AR, diunduh 1 Jan 2027) · StatPair — Premier League Referee Stats 2026/27 · PredictStats — Premier League referee stats 2025/26 · Nikolitsopoulos — referee cards, profil Andy Madley · Reade, Schreyer & Singleton (2022) — Eliminating supportive crowds reduces referee bias, Economic Inquiry 60(3).
