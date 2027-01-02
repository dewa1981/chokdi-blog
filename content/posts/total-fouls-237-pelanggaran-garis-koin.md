---
title: "Total Fouls: 23,7 Pelanggaran per Laga, Garis 23,5 = Koin"
date: 2027-01-02T12:12:43+07:00
description: "7.845 laga 5 musim: 23,7 pelanggaran per laga, 5,84 foul per kartu kuning. Tim sedikit foul menang 52,4%, korelasi ke poin cuma gejala penguasaan bola."
draft: false
tags: ["Sepak Bola", "Foul", "Total Fouls", "Matematika Taruhan"]
---

Foul adalah statistik yang paling jarang dilirik di pasar taruhan, padahal paling sering terjadi: 23,71 kali per laga. Kami hitung 7.845 pertandingan lima liga top Eropa lima musim — 186.024 pelanggaran. Garis 23,5 ternyata nyaris koin: 49,73% laga menembusnya. Dan tim yang melanggar lebih sedikit dari lawannya menang 52,43% dari laga ber-pemenang.

## 7.845 laga, 186.024 pelanggaran

Data: CSV football-data.co.uk, kolom HF dan AF, lima liga (Premier League, La Liga, Serie A, Bundesliga, Ligue 1), 2022/23 sampai 2026/27 (sampai 31 Desember 2026). Rata-rata 23,71 foul per laga, simpangan baku 5,70, minimum 4, maksimum 47.

| Liga | Laga | Foul/laga | Kuning/laga | Foul per kuning |
| --- | --- | --- | --- | --- |
| Premier League | 1.700 | 21,99 | 3,92 | 5,61 |
| Bundesliga | 1.349 | 22,02 | 3,96 | 5,56 |
| Serie A | 1.680 | 24,49 | 4,02 | 6,10 |
| Ligue 1 | 1.424 | 24,52 | 3,66 | 6,69 |
| La Liga | 1.692 | 25,34 | 4,66 | 5,44 |
| **Semua** | **7.845** | **23,71** | **4,06** | **5,84** |

Rentang antar-liga 3,35 foul — La Liga paling ramai, Premier League paling bersih — sedangkan perubahan antar-musim cuma dari 24,11 (2022/23) ke 23,31 (2026/27, paruh musim). Pilihan liga lebih menentukan garis daripada pilihan musim. TheDatabetics mencatat hal serupa: Premier League naik dari 10,11 ke 11,05 foul per tim per laga (2021/22 ke 2023/24), lalu turun ke 10,82 di 2025/26.

## Garis 23,5 = koin, Poisson salah ekor

Dari 7.845 laga, peluang over tiap garis:

| Garis | Over | Under |
| --- | --- | --- |
| 21,5 | 63,89% | 36,11% |
| 22,5 | 56,72% | 43,28% |
| 23,5 | 49,73% | 50,27% |
| 24,5 | 42,52% | 57,48% |
| 25,5 | 36,78% | 63,22% |

Titik impasnya persis di 23,5. Tapi garis yang sama tidak berlaku di semua liga: over 22,5 di Premier League cuma 44,53%, di La Liga 67,49% — beda 23 poin persen.

Sebaran total foul juga lebih gemuk dari Poisson. Simpangan baku nyata 5,70, sedangkan Poisson dengan rata-rata sama hanya 4,87 (rasio varians 1,37). Ekornya ikut melar: laga dengan 34 foul atau lebih terjadi 5,07%, padahal Poisson menghitung 2,72%; 30 ke atas 15,07% lawan 11,95%. Model Poisson meremehkan sisi over di garis tinggi.

## Kandang cuma lebih bersih 0,33 foul

Tuan rumah rata-rata 11,69 foul, tamu 12,02 — selisih 0,33. Tuan rumah lebih banyak foul di 44,22% laga, sama persis di 7,48%. Angka ini konsisten dengan TheDatabetics: lima musim Premier League, kandang 10,57 lawan tandang 10,94 (selisih 0,37), dan tamu selalu lebih banyak foul di setiap musim. TotalOdds, dari data 2026/27 sampai 13 Desember, menempatkan Ligue 1 paling tinggi (12,4 foul per tim per laga) dan Bundesliga paling rendah (10,9).

## Tim sedikit foul, poin lebih — tapi ada jebakan

Kelompokkan 386 tim-musim (minimal 20 laga) menurut foul per laga, lalu lihat poinnya:

| Kuintil | Foul/laga | Poin/laga |
| --- | --- | --- |
| Q1 paling bersih | 9,74 | 1,66 |
| Q2 | 10,97 | 1,45 |
| Q3 | 11,84 | 1,32 |
| Q4 | 12,68 | 1,26 |
| Q5 paling kasar | 14,07 | 1,18 |

Korelasi foul ke poin per laga −0,37; regresinya −0,11 poin untuk setiap tambahan satu foul per laga (R² 0,137). Tapi jangan buru-buru: foul berkorelasi −0,46 dengan tembakan tepat sasaran, dan tembakan tepat sasaran 0,80 dengan poin. Dipecah dua-duanya:

| | Tembakan tepat sasaran rendah | Tembakan tepat sasaran tinggi |
| --- | --- | --- |
| Foul rendah | 1,09 | 1,77 |
| Foul tinggi | 1,06 | 1,52 |

Di kelompok serangan rendah, beda foul cuma 0,03 poin. Yang paling kuat justru rasio foul per tembakan tepat sasaran: korelasi −0,70 dengan poin. Foul tinggi adalah gejala tim jarang memegang bola, bukan sebab kekalahan.

## Di satu laga, bedanya 0,22 foul

Dari 5.876 laga ber-pemenang: pemenang 11,68 foul, yang kalah 11,90 — beda 0,22. Kartu kuning pemenang 1,89, yang kalah 2,10. Lihat arah sebaliknya: tim yang foul-nya lebih sedikit dari lawan menang 52,43%, yang lebih banyak 47,57% (5.457 team-match masing-masing). Kalau tuan rumah foul lebih banyak, tuan rumah menang 56,36%; kalau tamu yang lebih banyak foul, tuan rumah menang 60,57%.

## Foul bukan kartu

Total 31.851 kartu kuning dan 1.510 merah di 1.313 laga (16,74%). Rasio 5,84 foul per kartu kuning, dan beda antar-liga lebar: La Liga 5,44, Ligue 1 6,69. Foul dan kartu dihitung terpisah — pemain bisa dikartu tanpa melakukan foul, dan sebagian besar foul tidak berujung kartu (Ivy Bet). TotalOdds menambahkan empat catatan yang sering dilupakan: offside bukan foul, pelanggaran yang wasit biarkan main advantage lalu dikartu tidak menambah hitungan, fouls committed dan fouls won adalah pasar berbeda, dan angka final ditentukan penyedia data (Opta), bukan hitungan layar.

## Yang bisa dipakai

- Garis foul ikut liga dulu: La Liga 25,34 lawan Premier League 21,99 per laga.
- Di 7.845 laga, 23,5 tepat di tengah (49,73% over) — garis itu koin.
- Jangan pakai Poisson untuk garis tinggi: 34+ nyata 5,07%, Poisson 2,72%.
- Kandang-tandang cuma selisih 0,33 foul.
- Foul tinggi = tim jarang menguasai bola (r −0,46 dengan tembakan tepat sasaran), bukan penyebab kalah.
- Kartu dan foul pasar berbeda: 5,84 foul per kuning, hitungan ditentukan Opta.

<!-- cta-funnel -->
> Angka-angka ini mekanika pasar, bukan jaminan. Kalau mau lihat garis total foul dan kartu laga malam ini, [buka pasarnya di sini](https://tomat.jagungbaru.com/banner/sb99?utm_source=blog&utm_campaign=total-fouls-237-pelanggaran-garis-koin).
<!-- /cta-funnel -->

Baca juga: [wasit keras Premier League](/posts/wasit-keras-premier-league-chi-kuadrat/), [booking points 40,5](/posts/booking-points-garis-405-bukan-50-50/), [keuntungan tuan rumah](/posts/tuan-rumah-menang-4379-persen-028-gol/), [over 2,5 gol](/posts/over-under-total-gol-garis-2-5-push/), [cara baca odds](/posts/format-odds-desimal-malay-indo-hk/), [corner over 9,5](/posts/corner-over-95-poisson-sebaran-nyata/).

Sumber: football-data.co.uk — hasil dan statistik lima liga 2022/23–2026/27 · TheDatabetics — Which Premier League Teams Commit the Most Fouls? (28 Oktober 2026) · TotalOdds — Fouls betting explained (13/15 Desember 2026) · Ivy Bet — How to Bet on Fouls. Semua angka rata-rata, korelasi, dan tabel dihitung ulang dari 7.845 baris CSV; skripnya bisa dijalankan ulang.
