---
title: "Corner Over 9,5: Poisson Bilang 54,2%, Sebaran Nyata 53,2%"
date: 2026-12-14T18:13:00+07:00
draft: false
tags: ["Sportsbook", "Corner", "Peluang", "Taruhan Bola"]
---

Total corner 9,5 adalah garis paling ramai di pasar tendangan sudut: liga-liga top rata-rata cuma menghasilkan sekitar 10 corner per laga, jadi 9,5 terasa seperti koin yang seimbang. Di harga 1,90 lawan 1,90 memang begitu — 50 lawan 50, ditambah margin 5,26% yang dibayar penumpang. Yang sering terlewat: model Poisson yang dipakai menghitung harga adil **melebih-lebihkan** peluang over di λ=10. Angkanya 54,2%, padahal sebaran corner yang sebenarnya hanya memberi 53,2% — dan nilai +2,99% di harga 1,90 menyusut jadi +0,99%.

## Yang dihitung pasar: corner yang diambil, 90 menit

Sebelum menghitung apa pun, pastikan pasarnya memang pasar yang kamu kira:

- **90 menit plus injury time**, bukan 120 menit. Perpanjangan babak dan adu penalti tidak dihitung — aturan yang sama tertulis di [Betfair 90 Minute Rule](https://support.betfair.com/app/answers/detail/10264-football---90-minute-rule/) dan [Betano](https://support.betano.co/hc/en-us/articles/35864910862877-How-are-corner-bets-settled).
- **Hanya corner yang diambil** yang masuk hitungan. Corner yang diberikan wasit tapi tak sempat dieksekusi karena peluit tidak dihitung ([abvtips](https://abvtips.com/blog/corners-betting-explained/)).
- Corner yang diulang (*retaken*) dihitung **sekali**. Pasar turunannya — team corners, handicap corner, race to X, babak pertama — memakai definisi dasar yang sama, dan laga yang dihentikan sebelum 90 menit umumnya batal.

## Poisson: satu angka untuk seluruh tabel

Kalau jumlah corner dimodelkan Poisson dengan rata-rata λ, peluang over 9,5 adalah 1 − P(X ≤ 9). Hasilnya untuk beberapa λ:

| λ | P(over 9,5) | Harga adil | P(over 10,5) | Harga adil |
|---|---|---|---|---|
| 9,0 | 41,26% | 2,42 | 29,40% | 3,40 |
| 9,5 | 47,82% | 2,09 | 35,47% | 2,82 |
| 10,0 | 54,21% | 1,85 | 41,70% | 2,40 |
| 10,5 | 60,29% | 1,66 | 47,93% | 2,09 |
| 11,0 | 65,95% | 1,52 | 54,01% | 1,85 |

Baris 9,0 / 10,0 / 11,0 cocok dengan tabel publik abvtips (41,3% / 54,2% / 65,9%) — jadi ini bukan model karangan sendiri. Dua angka penting dari tabel: garis 9,5 benar-benar 50-50 kalau **λ = 9,67**, dan pada harga 1,90 titik impasnya 52,63% yang berarti **λ = 9,88**. Dengan kata lain, papan 1,90/1,90 di garis 9,5 menyiratkan total sekitar 9,9 corner.

## Margin 5,26% ada di harga, bukan di garis

Dua sisi di 1,90 memberi overround 1/1,90 + 1/1,90 = **105,26%**. Karena simetris, peluang tersirat tiap sisi tepat 50%, dan nilai harapan satu taruhan = 0,50 × 1,90 − 1 = **−5,00%**. Break-even-nya 52,63%: di bawah itu, harga 1,90 selalu merugikan.

| λ | Peluang over 9,5 | EV di odds 1,90 |
|---|---|---|
| 9,0 | 41,26% | −21,61% |
| 9,5 | 47,82% | −9,15% |
| 10,0 | 54,21% | +2,99% |
| 10,5 | 60,29% | +14,54% |
| 11,0 | 65,95% | +25,30% |

Jadi kalau λ-mu 10, over 9,5 di harga 1,90 tampak bernilai +2,99%. Tapi angka itu hanya berlaku kalau λ-mu tepat: geser λ ke 9,5, nilainya langsung −9,15%. Dalam rupiah, 100 taruhan @Rp100.000 dengan peluang 50% punya EV −Rp500.000 dan simpangan baku Rp950.000 — peluang kamu selesai untung cuma **29,93%**, bukan 50%.

## Corner lebih lebar dari Poisson: rasio 1,1856

Ini bagian yang paling sering dilewati. Studi atas **20.190 laga** Hong Kong Jockey Club (1 Agustus 2016 – 10 Juni 2021, 90 liga dan kompetisi) mengukur rasio varian terhadap rata-rata: untuk total gol **1,0396** (setara Poisson), untuk corner **1,1856** — overdispersi yang oleh penulisnya disebut *fairly significant* ([arXiv 2112.13001](https://arxiv.org/html/2112.13001v3)). Sebabnya bukan angka keberuntungan: corner melahirkan corner — clearance di garis gawang menghasilkan corner berikutnya, jadi kejadiannya berkelompok, bukan independen.

Ilustrasi koreksinya dengan negatif binomial (r = μ / 0,1856; paper-nya sendiri memakai compound Poisson geometric-Poisson — arah koreksinya sama):

| μ | Poisson | Negatif binomial | Selisih | P(≤5) P → NB | P(≥15) P → NB |
|---|---|---|---|---|---|
| 9 | 41,26% | 41,23% | −0,03 pp | 11,57% → 13,72% | 4,15% → 5,60% |
| 10 | 54,21% | 53,15% | −1,05 pp | 6,71% → 8,44% | 8,35% → 10,13% |
| 11 | 65,95% | 64,13% | −1,82 pp | 3,75% → 5,02% | 14,60% → 16,41% |

Koreksinya bukan kosmetik: di μ=10, P(over 9,5) turun dari 54,21% ke **53,15%**, dan EV di 1,90 turun dari +2,99% ke **+0,99%**. Titik impasnya μ = **9,96** — jadi keyakinan λ=10 hanya menyisakan 0,99%, dan selisih 0,05 poin saja sudah menghapusnya. Yang berubah paling banyak justru ekor: P(≤5) naik 1,26× (6,71% → 8,44%) dan P(≥15) naik 1,21× (8,35% → 10,13%). Di μ=9, P(≥15) bahkan 1,35× — di situlah taruhan "under 9,5" bisa kalah oleh satu ledakan corner.

## λ bukan angka liga

Liga Inggris 2026/27 mencatat 4,8 corner per tim per laga dari 140 laga → total 9,6; musim 2025/26 5,0 → 10,0 ([statz.ai](https://statz.ai/competitions/premier-league/corners)). Tapi sebaran antartim jauh lebih lebar: Manchester City 6,3, Fulham 5,5, Bournemouth 5,0, Aston Villa 4,9, Hull 4,2, Coventry 3,7 — dan Sunderland cuma 1,4 dalam lima laga terakhir. Musim sebelumnya: Newcastle 6,05, Chelsea 5,95, Arsenal 5,68, Wolves 3,39 ([statmuse](https://www.statmuse.com/fc/ask/premier-league-2026-average-corners-per-game-by-club-stats)).

Artinya rentang total dua tim bisa 7,4 sampai 12,6 corner — jauh lebih lebar daripada margin 5,26% yang kamu bayar. Memakai angka liga untuk semua laga adalah jalan pintas termahal. Studi HKJC juga menemukan korelasi corner dengan jumlah tembakan hanya **9,68%** dan dengan tembakan tepat sasaran **17,37%** — "tim yang banyak menembak" bukan jaminan banyak corner.

## Empat jebakan

1. **λ liga untuk semua laga.** 9,5 hanya cocok untuk laga dengan total sekitar 9,7; dua tim yang gemar crossing bisa 11+, dua tim yang bermain rapat bisa 8.
2. **Poisson tanpa koreksi overdispersion.** Di λ=10, selisih 1,05 poin persen mengubah EV 1,90 dari +2,99% ke +0,99%, dan titik impasnya μ=9,96.
3. **Garis bulat punya push.** Di garis 10 (refund kalau tepat 10), P(X=9) dan P(X=10) sama-sama **12,51%** pada λ=10 — harga 1,90 di garis bulat tidak bisa dibandingkan langsung dengan 1,90 di 9,5.
4. **Laju rata-rata untuk in-play.** 9,6 corner / 90 menit = 0,1067 per menit; kalau menit 70 sudah ada 8 corner, sisa λ = 2,13 → total 10,13. Itu pun mengabaikan lonjakan corner di menit akhir, yaitu overdispersion yang sama.

## Checklist sebelum pasang

1. Baca aturan settlement: hanya corner yang diambil, 90 menit plus injury time.
2. Turunkan λ dari dua tim (pisahkan kandang/tandang), bukan dari rata-rata liga.
3. Koreksi sebarannya: VMR 1,1856 → negatif binomial, ekor lebih tebal.
4. Bandingkan dengan break-even 52,63% di odds 1,90, lalu hitung ulang untuk garis bulat.

Pasar yang kelihatan paling seimbang justru tempat margin paling mudah disembunyikan. [Garis over/under 2,5](/posts/over-under-total-gol-garis-2-5-push/), [harga adil BTTS](/posts/btts-harga-adil-180-ditawarkan-172/), dan [margin tebak skor](/posts/tebak-skor-margin-20-persen/) memakai logika yang sama: satu model, satu tabel, lalu bandingkan dengan papan.

<!-- cta-funnel -->
> **Mau lihat harga total corner sungguhan, bukan contoh di artikel?** Buka pasar bola STARBET99 dan bandingkan garis 8,5 / 9,5 / 10,5 di liga yang kamu ikuti — modal Rp5.000 sudah bisa mulai.
>
> **[LIHAT PASAR BOLA & DAFTAR SEKARANG →](https://tomat.jagungbaru.com/banner/sb99?utm_source=blog&utm_campaign=corner-over-95-poisson)**

*Artikel ini bagian dari seri "cara baca pasar" — semua angka dihitung ulang dari distribusi Poisson dan negatif binomial di mesin kami, bukan dikutip dari brosur bandar.*
