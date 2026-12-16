---
title: "Booking Points: Kuning 10, Merah 25 — Garis 40,5 Bukan 50-50"
date: 2026-12-17T00:13:00+07:00
draft: false
tags: ["Sportsbook", "Booking Points", "Kartu", "Peluang", "Taruhan Bola"]
---

Booking points adalah pasar kartu yang paling sering dibaca salah: kuning bernilai 10, merah 25, dan karena angkanya selalu berhenti di kelipatan 5, garis 40,5 yang terlihat seimbang sebenarnya jauh dari koin. Dari 380 laga Premier League 2025/26 yang kami hitung sendiri, **over 40,5 cuma masuk 38,42%** — under pegang 61,58%. Harga adilnya 1,62 lawan 2,60, dan di papan 1,90 dua sisi, sisi over itu bernilai −27%.

## Aturannya dalam 30 detik

| Kejadian | Poin |
| --- | --- |
| Kartu kuning | 10 |
| Kartu merah langsung | 25 |
| Kuning kedua (kuning + merah) | 35 |
| Batas per pemain | 35 |

Kuning kedua tidak dihitung dua kali: kuning pertamanya 10, merahnya 25, total 35. Kartu untuk pemain pengganti, pelatih, dan staf biasanya tidak masuk hitungan, dan aturan batas per pemain bisa beda antar bandar — [Goal](https://www.goal.com/en-gb/betting/what-are-booking-points-and-how-do-they-work/bltb800276edd4ee1e4) dan [StatPair](https://statpair.com/blog/booking-points-betting-card-points-system) mencatat versi yang sama: 10/25/35, cap 35. Contoh: tiga kuning plus satu pemain yang kena kuning kedua = 30 + 35 = **65 poin**; tiga kuning plus satu merah langsung = 55.

## 380 laga: rata-rata 40, yang lewat 40,5 cuma 38%

Datanya CSV [football-data.co.uk](https://www.football-data.co.uk/englandm.php) (kolom HY/AY/HR/AR), 380 laga, dihitung ulang dengan skrip sendiri:

| Ukuran | Angka |
| --- | --- |
| Laga | 380 |
| Kartu kuning | 1.424 (3,75 per laga) |
| Kartu merah | 39 (0,10 per laga) |
| Booking points rata-rata | 40,04 |
| Median | 40 |
| P(over 40,5) | 38,42% |
| P(over 35,5) | 56,58% |
| P(over 45,5) | 37,89% |

Sebaran nilainya juga tidak rata. Nilai yang paling sering muncul justru 40 — di 69 laga (18,2%) — lalu 20 (16,3%), 30 (14,7%), 50 (13,9%), dan 60 (10,0%). Artinya hasil paling umum adalah angka yang **kalah** di garis 40,5. Garis yang paling dekat ke 50-50 bukan 40,5, melainkan 35,5 (56,58%).

Catatan hitungan: tabel di atas memakai skema paling sederhana, 10 per kuning + 25 per merah. Karena sebagian kartu merah adalah kuning kedua (resmi 35, bukan 45), rata-rata riilnya sekitar 39,4 dan P(over 40,5) turun tipis ke 37,9% — kesimpulannya tidak berubah.

## Garis 40,5 sebenarnya garis 45

Karena poin hanya bisa 0, 5, 10, dan seterusnya, "over 40,5" berarti **45 atau lebih**. Konsekuensinya:

- **Tanpa kartu merah:** butuh 5 kuning (50 poin). Di data, laga dengan ≥5 kuning cuma 33,95%.
- **Ada satu kartu merah:** butuh 2 kuning saja (20 + 25 = 45). Peluangnya melonjak ke 88,81%.
- **Bukti lapangan:** dari 35 laga yang ada kartu merah, 32 di antaranya (91,43%) lewat 40,5; dari 345 laga tanpa merah cuma 114 (33,04%).

Efek yang aneh: nilai tepat 45 cuma lahir dari 2 kuning + 1 merah, dan itu jarang — di 380 laga hanya 2 kali. Jadi P(≥45) = 38,42% hampir sama dengan P(≥50) = 37,89%. Garis 40,5 dan 45,5 nyaris kembar; kalau papan menawarkan over 45,5 lebih mahal daripada over 40,5, salah satu harga itu tidak masuk akal.

## Poisson: bentuknya cocok, angkanya meleset

Kami bandingkan sebaran nyata dengan Poisson memakai rata-rata liga 3,75 kuning per laga:

| Garis | Nyata | Poisson |
| --- | --- | --- |
| Over 2,5 | 70,79% | 72,25% |
| Over 3,5 | 55,26% | 51,57% |
| Over 4,5 | 33,95% | 32,19% |
| Over 5,5 | 18,68% | 17,67% |

Varians dibagi rata-rata cuma **1,011** (3,79 vs 3,75) — jadi kartu per laga praktis Poisson, tidak seperti corner yang VMR-nya 1,19. Tapi lihat garis 3,5: selisih 3,7 poin persen cukup untuk membalik tanda. Di harga 1,90, angka nyata 55,26% memberi +4,99%, sementara model yang salah (51,57%) memberi −2,02%.

## Musim ini kartunya naik

150 laga Premier League 2026/27 sampai artikel ini ditulis: 4,15 kuning dan 0,17 merah per laga → rata-rata **45,87 poin**, P(over 40,5) **45,33%**, dan laga yang ada kartu merah 16,67% (25 dari 150) — hampir dua kali musim lalu (9,21%). Garis 40,5 yang tahun lalu cuma 38% sekarang sudah 45%: angka musim lalu tidak boleh dipakai mentah-mentah.

## Wasit adalah pengali, bukan nama tim

| Wasit | Laga | Kuning/laga | Poin/laga |
| --- | --- | --- | --- |
| S. Attwell | 25 | 4,60 | 48,0 |
| D. England | 23 | 4,30 | 46,3 |
| M. Salisbury | 14 | 4,36 | 43,6 |
| *Rata-rata liga* | 380 | 3,75 | 40,0 |
| M. Oliver | 29 | 3,17 | 33,4 |
| T. Harrington | 11 | 3,00 | 32,3 |
| C. Pawson | 21 | 2,67 | 29,0 |

Selisih wasit paling galak dan paling santai 19 poin per laga (65%). Ada satu lagi: [StatPair](https://statpair.com/blog/premier-league-referee-stats-2026-27) mencatat 69% kartu kuning keluar di babak kedua (65% musim ini). Dengan rata-rata 3,75, babak pertama hanya membawa λ sekitar 1,16 → P(over 0,5) 68,7%, P(over 1,5) 32,35%. Pasar babak pertama tidak bisa memakai angka liga penuh.

## Checklist sebelum pasang

1. **Bulatkan garisnya.** Over 40,5 = ≥45 poin. Bandingkan dengan harga adil 2,60, bukan dengan "rata-rata 40".
2. **Hitung kebutuhan kartu.** Tanpa merah 5 kuning; dengan satu merah 2 kuning (peluangnya 88,81%).
3. **Kalikan faktor wasit.** Poin wasit ÷ 40,0, lalu cek terhadap break-even 52,63% di harga 1,90.
4. **Tanya: ada merah?** Laga dengan merah rata-rata 4,51 kuning vs 3,67 tanpa merah — satu merah setara 2,5 kuning.

Pasar yang kelihatan paling membosankan biasanya tempat margin paling mudah disembunyikan. [Margin 1X2](/posts/overround-margin-bandar-1x2-persen/), [harga adil BTTS](/posts/btts-harga-adil-180-ditawarkan-172/), dan [sebaran corner](/posts/corner-over-95-poisson-sebaran-nyata/) memakai logika yang sama: satu sebaran, satu tabel, baru bandingkan dengan papan. Untuk pasar yang lebih tradisional, [tebak skor](/posts/tebak-skor-margin-20-persen/) menunjukkan masalah yang sama di grid yang lebih rapat.

<!-- cta-funnel -->
> **Mau lihat garis booking points sungguhan, bukan contoh di artikel?** Buka pasar bola STARBET99 dan bandingkan garis 35,5 / 40,5 / 45,5 di liga yang kamu ikuti — modal Rp5.000 sudah bisa mulai.
>
> **[LIHAT PASAR BOLA & DAFTAR SEKARANG →](https://tomat.jagungbaru.com/banner/sb99?utm_source=blog&utm_campaign=booking-points-40-5)**

*Artikel ini bagian dari seri "cara baca pasar" — semua angka dihitung ulang dari 380 laga CSV football-data.co.uk dan sebaran Poisson di mesin kami, bukan dikutip dari brosur bandar.*
