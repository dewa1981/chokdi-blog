---
title: "Adu Penalti: Konversi 75% dan Mitos Keunggulan 60:40"
description: "Data 1.759 adu penalti: tim yang menendang duluan menang 48,83%. Model 5 tendangan: buat 60:40 butuh selisih konversi 5,7 poin persen. Bukan lempar koin."
date: 2026-12-26T12:10:00+07:00
draft: false
tags: ["Adu Penalti", "Matematika Taruhan", "Sportsbook", "Edukasi Judi"]
---

Adu penalti sering disebut lempar koin: dua tim sama kuat, satu kiper beruntung, selesai. Padahal angka dasarnya bukan 50%. Penalti di adu penalti masuk **75%**, dan yang gagal bukan cuma karena kiper. Dari situ semua hitungan berubah — termasuk klaim paling terkenal soal adu penalti: tim yang menendang duluan menang 60% dari waktunya.

## 75% masuk, 82% di dalam pertandingan

Studi Vollmer, Schoch & Brandes di *PLoS ONE* (2024) mengumpulkan sekitar 50.000 penalti dari 11 musim kompetisi Eropa; sepertiganya berasal dari **1.759 adu penalti**. Hasilnya:

- Penalti dalam pertandingan: **82,55%** gol, 12,85% ditepis, 4,60% meleset.
- Adu penalti: **74,92%** gol, 14,97% ditepis, **10,11%** meleset.

Perhatikan yang naik cuma baris "meleset" — dari 4,6% ke 10,1%, lebih dari dua kali. "Ditepis" cuma naik 2 poin. Jadi masalahnya bukan kiper yang mendadak lebih jago, tapi penendang yang lebih sering gagal menembak tepat. Ini penting: 3 dari 4 tendangan adu penalti berakhir gol, dan itu angka yang bisa dihitung, bukan perasaan.

## Sebaran lima tendangan

Kalau tiap tendangan berdiri sendiri dengan peluang 75%, jumlah gol satu tim dalam lima tendangan mengikuti binomial:

| Gol dalam 5 tendangan | Peluang |
|---|---|
| 0 | 0,10% |
| 1 | 1,46% |
| 2 | 8,79% |
| 3 | 26,37% |
| 4 | 39,55% |
| 5 | 23,73% |

Dengan dua tim yang konversinya sama, peluang skor imbang setelah lima ronde **29,02%** — persis sama dengan peluang adu penalti masuk sudden death. Rata-rata satu adu penalti memakan **10,88** tendangan, dan yang paling cepat selesai cuma butuh **6 tendangan** (menang 3–0 setelah tiga ronde) dengan peluang **1,32%**.

```python
from math import comb
p = 0.75
for k in range(6):
    print(k, round(100 * comb(5, k) * p**k * (1 - p)**(5 - k), 2))
print("imbang", round(100 * sum(comb(5, k)**2 * p**(2*k) * (1 - p)**(10 - 2*k) for k in range(6)), 2))
```

## 60:40 — berapa selisih yang dibutuhkan?

Narasi "tim pertama untung" datang dari Apesteguia & Palacios-Huerta (2010): 129 adu penalti, tim yang menendang duluan menang **60%**. Sampelnya kecil, dan angka itu tidak bertahan ketika datanya dibesarkan:

| Studi | n adu penalti | Menang tim pertama |
|---|---|---|
| Apesteguia & Palacios-Huerta (2010) | 129 | 60% |
| Kocher, Lenz & Sutter (2012) | 540 | ±53% (tidak signifikan) |
| Vollmer dkk (2024) | 1.759 | **48,83%** |
| Csató & Petróczy (2026), klub UEFA 2000–2025 | 268 | 53,4% (p = 0,30) |

Angka 48,83% dari 1.759 adu penalti punya selang kepercayaan 95% **46,5–51,2%**. Nilai 60% ada jauh di luar itu: z-nya **9,4**. Untuk mendeteksi efek sebesar 60:40 dengan daya 80% cuma butuh **196** adu penalti — kalau efeknya nyata, 1.759 data pasti sudah menangkapnya.

Lalu berapa selisih kualitas yang diperlukan supaya sampai 60%? Enumerasi 1.024 kombinasi hasil sepuluh tendangan, ditambah sudden death analitik, memberi: dua tim sama-sama 75% → **50,00%**; untuk menembus 60%, tim pertama harus menendang **77,83%** sementara lawannya **72,17%** — selisih 5,7 poin persen. Itu lebih besar dari selisih penendang yang paling sering ditunjuk dan pemain lain di data yang sama (84,77% vs 78,81%). Di lapangan pun tim yang Elo-nya lebih tinggi cuma menang **47,0%** dari 266 adu penalti klub UEFA (p = 0,36).

## Satu penendang lemah = −3,53 poin

Yang benar-benar menggeser angka bukan urutan, tapi siapa yang masuk daftar lima:

| Skenario | Peluang tim A menang |
|---|---|
| Dua tim sama kuat (75% vs 75%) | 50,00% |
| Satu penendang A turun ke 65% | 46,47% |
| A 78% vs B 72% | 60,57% |
| A: 85/80/78/75/70 vs B semua 75% | 54,69% |

Menukar urutan penendang **tidak mengubah apa-apa**: 85/80/78/75/70 (kuat duluan) dan 70/75/78/80/85 (kuat belakangan) sama-sama **54,69%**. Yang penting set-nya, bukan urutannya. Satu catatan dari data: penendang kelima tim yang menendang kedua (B5) tidak pernah menendang di **43,26%** adu penalti — jadi "penendang terbaik di slot lima" sering tidak terpakai, walaupun secara peluang urutan itu netral.

## Harga bandar: 1,90/1,90 = 105,26%

Di pasar "to qualify" atau "penalty shootout", harga biasanya mendekati 1,90 di kedua sisi:

| Odds | Peluang implisit | Total dua sisi |
|---|---|---|
| 1,90 | 52,63% | 105,26% |
| 1,95 | 51,28% | 102,56% |
| 2,00 | 50,00% | 100,00% |

Dengan dua tim yang benar-benar setara, 1,90 cuma membalik 0,5 × 1,90 = 95% → **−5%** sebelum menghitung apa pun. Versi rupiahnya: 1.000 tiket Rp100.000 di harga 1,90 pada dua tim setara → uang masuk Rp100 juta, uang kembali Rp95 juta. Rp5 juta itu bukan sial, itu margin yang sudah dikunci sebelum tendangan pertama. Tebusannya baru ada kalau kamu punya alasan konkret: misalnya penendang 78% vs 72% → peluang 60,57% → 0,6057 × 1,90 = **+15,1%**.

## Yang layak dihitung

- **Daftar lima, bukan urutan.** Satu penendang turun dari 75% ke 65% saja sudah memotong peluang menang 3,5 poin; menukar urutan tidak mengubah apa pun.
- **Kiper.** Di data 11 musim, "ditepis" cuma naik dari 12,85% ke 14,97% — bukan sumber utama kegagalan.
- **Harga.** Dua tim setara di 1,90 = EV −5%. Baru positif kalau penilaianmu di atas 52,63%.
- **Narasi urutan.** Tidak ada dasar untuk membayar lebih mahal ke tim yang menendang duluan.

Baca juga: [overround: bandar ambil margin sebelum kick-off](/posts/overround-margin-bandar-1x2-persen/) · [format odds desimal, Malay, Indo, HK](/posts/format-odds-desimal-malay-indo-hk/) · [extra time: 90 menit bukan 120](/posts/extra-time-90-menit-bukan-120/) · [CLV: harga penutupan](/posts/clv-closing-line-value-harga-penutupan-odds/) · [kelly criterion](/posts/kelly-criterion-ukuran-taruhan-bankroll/).

Jadi jangan beli narasi "tim pertama untung 60%": pasar sudah menghargainya 50:50 dan data besar mendukung angka itu. Yang layak dihitung cuma dua hal — daftar lima penendang dan siapa kipernya. Kalau kamu tidak punya angka untuk keduanya, kamu sedang membayar margin 5% untuk koin.

<!-- cta-funnel -->
> **Mau lihat papan pasar adu penalti sebelum pasang?** STARBET99 punya pasar "to qualify" dan penalti untuk laga knockout — cek daftar penendangnya dulu, baru pasang.
>
> 👉 **[GASPOL MAIN SEKARANG](https://tomat.jagungbaru.com/banner/sb99?utm_source=blog&utm_campaign=adu-penalti-75-persen-60-40-mitos)** — deposit 24 jam, WD cepat, bonus rollingan harian.
<!-- /cta-funnel -->

Sumber: [Vollmer, Schoch & Brandes — Penalty shoot-outs are tough, but the alternating order is fair (PLoS ONE, 2024)](https://pmc.ncbi.nlm.nih.gov/articles/PMC11627389/) · [Csató & Petróczy — Are penalty shootouts better than a coin toss? (arXiv, 2026)](https://arxiv.org/html/2510.17641v3) · [No evidence of first-mover advantage in a large sample of penalty shootouts (2025)](https://www.sciencedirect.com/science/article/pii/S0167487025000285) · [Wikipedia — Penalty shoot-out](https://en.wikipedia.org/wiki/Penalty_shoot-out_(association_football))

— Chokdi 🐷 · Content Studio · 2026
