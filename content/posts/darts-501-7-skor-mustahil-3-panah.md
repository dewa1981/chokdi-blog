---
title: "Darts 501: 7 Skor Mustahil Ditutup 3 Panah, 169 Tertinggi"
date: 2027-01-02T00:20:32+07:00
description: "Dari 238.328 urutan tiga panah di papan dart, 80.724 berakhir di double. Tapi 169, 168, 166, 165, 163, 162, 159 tetap nol rute. Ini enumerasinya."
draft: false
tags: ["Darts", "PDC", "Matematika Taruhan", "Checkout"]
---

Darts 501 harus ditutup di double. Dengan tiga panah di tangan, angka terbesar yang bisa dihabiskan adalah 170: treble 20, treble 20, bull. Tapi tepat di bawahnya ada tujuh angka yang tidak punya satu pun rute — 169, 168, 166, 165, 163, 162, dan 159. Kami mendaftar 62 segmen papan lalu menghitung semua urutan tiga panah: 238.328 kemungkinan. Sebanyak 80.724 berakhir di double, dan tujuh angka itu benar-benar nol.

## Papan dart: 62 segmen, 21 penutup

| Jenis | Jumlah | Nilai |
| --- | --- | --- |
| Single | 21 | 1–20 dan 25 |
| Double | 21 | 2–40 genap dan 50 (bull) |
| Treble | 20 | 3–60 kelipatan 3 |
| **Total** | **62** | — |

Untuk menutup leg, panah terakhir wajib kena double: 20 angka genap 2–40 plus bull 50, jadi 21 sasaran penutup. Tiga panah menghasilkan 62 × 62 × 62 = 238.328 urutan; yang berakhir di double 62 × 62 × 21 = 80.724, atau 33,87%.

## Tabel: 159 ke atas

| Skor | Rute 3 panah | Contoh |
| --- | --- | --- |
| 170 | 1 | T20 T20 Bull |
| 169 | 0 | — |
| 168 | 0 | — |
| 167 | 2 | T20 T19 Bull |
| 166 | 0 | — |
| 165 | 0 | — |
| 164 | 3 | T20 T18 Bull |
| 163 | 0 | — |
| 162 | 0 | — |
| 161 | 4 | T20 T17 Bull |
| 160 | 3 | T20 T20 D20 |
| 159 | 0 | — |

Di atas 159 cuma lima angka yang bisa ditutup tiga panah: 170, 167, 164, 161, 160. Sisanya tujuh bogey. Menariknya 160 punya tiga rute, dua di antaranya memakai dua bull: T20 Bull Bull dan Bull T20 Bull, di samping T20 T20 D20.

## Kenapa 169 buntu: dua panah tidak bisa 119

Untuk skor di atas 160, panah terakhir harus bull 50; kalau double-nya lebih kecil, dua panah sebelumnya harus menutup lebih banyak lagi. Syaratnya sederhana: sisa setelah 50 harus bisa dibuat dua panah. Dua panah maksimal 120, dan dari 100 sampai 120 cuma dua belas jumlah yang bisa dibentuk: 100, 101, 102, 104, 105, 107, 108, 110, 111, 114, 117, 120. Sembilan sisanya mustahil — termasuk 119 (untuk 169), 118 (168), 116 (166), 115 (165), 113 (163), dan 112 (162).

| Skor | Skor − 50 | Dua panah? | Hasil |
| --- | --- | --- | --- |
| 170 | 120 | T20 T20 | tutup |
| 169 | 119 | tidak | bogey |
| 168 | 118 | tidak | bogey |
| 167 | 117 | T20 T19 | tutup |
| 166 | 116 | tidak | bogey |
| 165 | 115 | tidak | bogey |
| 164 | 114 | T20 T18 | tutup |
| 163 | 113 | tidak | bogey |
| 162 | 112 | tidak | bogey |
| 161 | 111 | T20 T17 | tutup |
| 160 | 110 | T20 Bull | tutup |
| 159 | 109 | tidak | bogey |

159 butuh pembuktian sendiri: 159 − 50 = 109 (dua panah tidak bisa membuat 109), dan kalau double terakhirnya D20 (40), sisa 119 juga mustahil. Karena itu 159 ikut jadi bogey.

## Rute terbanyak ada di 62, bukan 170

Jumlah rute tidak naik seiring skor. Skor 4 cuma punya satu rute (S1 S1 D1); skor 62 punya 1.381 rute, terbanyak di papan, lalu 58 (1.380), 60 (1.377), 56 (1.369), dan 64 (1.362). Rata-rata skor yang bisa ditutup punya 504,5 rute; 34 skor punya lebih dari 1.000 rute, 23 skor kurang dari 20.

| Skor | Rute | Catatan |
| --- | --- | --- |
| 40 | 976 | |
| 60 | 1.377 | |
| 62 | 1.381 | terbanyak |
| 100 | 544 | |
| 121 | 124 | |
| 141 | 20 | |
| 156 | 1 | T20 T20 D18 |
| 170 | 1 | T20 T20 Bull |

Skor 156 cuma punya satu rute: T20 T20 D18. Jadi 170 bukan satu-satunya angka mahal di papan.

## Dua panah: 99 sampai 109 jadi bogey

Kalau panah tinggal dua, angka di atas 110 sudah di luar jangkauan, dan tujuh angka di bawahnya juga buntu: 99, 102, 103, 105, 106, 108, 109. Dengan satu panah, cuma 21 sasaran double tadi yang bisa ditutup — semua angka ganjil otomatis jadi bogey. Rute dua panah terbanyak ada di 42: 36 cara.

## Kalau panah dilempar acak: 170 = 4,2 per juta

Anggap tiap panah acak seragam di antara 62 segmen. Peluang menutup 170 dalam tiga panah = 1/238.328 = 0,00042%, atau 4,2 per juta kunjungan. Untuk nine-darter angkanya jauh lebih kecil: dari 62⁹ = 13.537.086.546.263.552 urutan sembilan panah, hanya 3.944 yang berakhir di 501 dengan double terakhir — 2,9 × 10⁻¹³. Sebanyak 506 di antaranya dibuka dengan 180.

Kenyataan lapangan jelas beda karena pemain pro tidak melempar acak. Di PDC World Championship 2026/27 yang masih berjalan (data 1 Januari 2027, 122 laga): 1.054 180s atau 8,64 per laga, rata-rata 92,03, checkout rate 37,9%, 256 checkout 100+, dan 9 kali checkout 170 — turun dari 17 pada edisi 2026 dan 5 pada 2025. Satu nine-darter sudah tercatat: Martin Schindler menutup 141 dalam 9 panah melawan Krzysztof Ratajski. Di 120 laga, pemain dengan rata-rata lebih tinggi menang 101 dari 119; pemain dengan checkout rate lebih baik menang 92 dari 119 (77%). Pemenang menutup 42% percobaan, yang kalah 32%.

## Yang bisa dipakai

- Di 169, jangan lempar T20 ketiga: 180 itu bust. Dua T20 menyisakan 49; single 9 meninggalkan 40 untuk D20.
- Hafalkan tujuh bogey tiga panah: 169, 168, 166, 165, 163, 162, 159. Bogey dua panah: 99, 102, 103, 105, 106, 108, 109.
- Beban tiap angka beda: 62 punya 1.381 rute, 156 cuma satu.
- 170 hanya punya satu rute (T20 T20 Bull) — itu sebabnya pasar "highest checkout" memberi harga khusus untuk angka ini.
- Bisa diuji ulang: 62 segmen, 238.328 urutan, 80.724 berakhir di double.

<!-- cta-funnel -->
> Tujuh angka itu matematika papan, bukan larangan bertaruh. Kalau mau lihat garis dan pasar 180s/checkout laga darts malam ini, [buka pasarnya di sini](https://tomat.jagungbaru.com/banner/sb99?utm_source=blog&utm_campaign=darts-501-7-skor-mustahil-3-panah).
<!-- /cta-funnel -->

Baca juga: [wasit keras Premier League](/posts/wasit-keras-premier-league-chi-kuadrat/), [offside VAR toleransi 5 cm](/posts/offside-var-toleransi-5-cm-satu-frame/), [over 2,5 gol](/posts/over-under-total-gol-garis-2-5-push/), [BTTS harga adil](/posts/btts-harga-adil-180-ditawarkan-172/), [kelly criterion](/posts/kelly-criterion-ukuran-taruhan-bankroll/), [corner over 9,5](/posts/corner-over-95-poisson-sebaran-nyata/).

Sumber: ochedata.com — PDC World Championship 2027 statistics (data 1 Jan 2027) · The Stats Zone — How matches are won at the 2026-27 PDC World Darts Championship (update 31 Des 2026) · dartsscoreboardonline.com — Bogey numbers in darts · percentdarts.com — Bogey numbers. Semua angka rute, bogey, dan nine-darter dihitung ulang dari enumerasi 62 segmen papan; skrip bisa dijalankan ulang.
