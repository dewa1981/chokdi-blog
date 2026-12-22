---
title: "Roda Roulette Bias: Untung 20% Baru Ketahuan di 17.460 Spin"
description: "Kantong 1/30 sudah memberi EV +20%, tapi uji chi-square butuh 17.460 spin untuk 80% yakin. Tabel daya uji, 37 peluang kaget, dan bias sektor tetangga."
date: 2026-12-22T18:05:00+07:00
draft: false
tags: ["Roulette", "Peluang", "Matematika", "Chi-Square", "Bias"]
---

Tahun 1881 Joseph Jagger duduk berminggu-minggu di Monte-Carlo, mencatat angka tiap roda, lalu bertaruh hanya di roda yang catatannya tidak seimbang. Wikipedia menulis ia membawa pulang lebih dari 2 juta franc. Yang jarang dibahas: perlu sebulan mencatat sebelum uangnya masuk.

Pertanyaan yang sama berlaku sekarang. Kalau rodanya bias — misalnya satu kantong muncul 1 dari 30 — berapa spin sampai bisa yakin?

## Dua ambang yang cuma beda 0,075 poin

Roda Eropa punya 37 kantong. Taruhan satu angka membayar 35 banding 1, jadi EV-nya `36p − 1` dengan p = peluang kantong kena. Di roda adil p = 1/37 = 2,7027% dan EV-nya −2,70% — sama seperti Wizard of Odds: "a single number pays 35 to 1. With one zero the house edge is cut to 1/37, or 2.70%".

Titik impasnya bukan 1/37, tapi 1/36 = 2,7778%. Jaraknya cuma 0,075 poin persen. Kantong yang 2,8% lebih sering dari normal sudah membuat taruhan lurus untung.

| Peluang kantong | Setara 1 dari | EV taruhan lurus |
| --- | --- | --- |
| 2,7027% | 37 | −2,70% |
| 2,7778% | 36 | 0,00% |
| 2,8571% | 35 | +2,86% |
| 3,0303% | 33 | +9,09% |
| 3,3333% | 30 | +20,00% |
| 4,0000% | 25 | +44,00% |

## Uji chi-square untuk 37 kantong sekaligus

Cara standarnya uji goodness-of-fit: bandingkan jumlah kena tiap kantong dengan harapan `N/37`. Statistik chi-square Σ (O − E)² / E, derajat bebas 36; batas 5% = 50,998 dan 1% = 58,619. Yang lebih penting daya ujinya — peluang menangkap bias kalau biasnya benar-benar ada. Angka di bawah: simulasi 3.000–4.000 percobaan per sel, dicocokkan dengan noncentral chi-square (selisih ≤1 poin persen).

```python
from scipy.stats import chi2, ncx2
import numpy as np

crit = chi2.isf(0.05, 36)                 # 50,998
p = np.full(37, (1 - 1/30) / 36)
p[0] = 1 / 30                             # satu kantong 1/30
lam = 20000 * (((p - 1/37) ** 2) / (1/37)).sum()
print(round(ncx2.sf(crit, 36, lam), 3))   # 0.868 -> daya 86,8%
```

## Tabel daya uji: 17.460 spin untuk 80%

| Bias | 2.000 | 5.000 | 10.000 | 20.000 | 50.000 | 100.000 | N daya 80% |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 kantong 1/30 | 9,5% | 21,0% | 48,3% | 86,1% | 100% | 100% | 17.460 |
| 1 kantong 1/33 | 6,2% | 8,3% | 11,8% | 26,0% | 64,0% | 97,2% | 64.699 |
| 1 kantong 1/36 (impas) | 4,8% | 5,0% | 5,3% | 5,3% | 6,7% | 8,8% | 1.231.955 |
| sektor 5 kantong 15% | 12,8% | 27,8% | 60,8% | 94,5% | 100% | 100% | 13.967 |
| sektor 5 kantong 16% | 32,6% | 79,5% | 99,3% | 100% | 100% | 100% | 4.992 |

Bacanya: roda +20% (1/30) baru 86% terdeteksi di 20.000 spin, cuma 21% di 5.000. Bias 1/33 — masih +9% untuk pemain — butuh 64.699 spin. Roda yang pas di ambang impas (1/36) praktis tak bisa dibuktikan: 1,23 juta spin.

Satu spin per menit: 17.460 spin = 291 jam, dua belas hari nonstop. EdgeTrack Lab, yang mengaudit roda dari data spin, menyebut ini "a sample-size problem first and a statistics problem second". Aturan kasar mereka: ratusan spin cukup untuk cacat parah, beberapa ribu untuk bias 1-in-30.

## 37 peluang untuk kaget

Masalah kedua: kamu melihat 37 kantong, bukan satu. Di roda adil, kantong tersering di 500 spin punya median 22 kena — harapannya cuma 13,5. "Nomor panas" 1,6× harapan itu normal.

| Spin | Harapan per kantong | Kantong tersering (median) | Persentil 95 max | Ada kantong ≥1,5× harapan |
| --- | --- | --- | --- | --- |
| 200 | 5,4 | 11 | 13 | 99,2% |
| 500 | 13,5 | 22 | 26 | 75,3% |
| 1.000 | 27,0 | 38 | 44 | 22,2% |

Di 200 spin, 99,2% sampel punya kantong ≥1,5× harapan; di 500 spin masih 75%. Menunjuk nomor "panas" begitu belum bukti apa-apa — itu memilih nilai ekstrem setelah melihat data.

## Bias nyata biasanya sektor, bukan satu kantong

Bias mekanis — fret longgar, track aus, meja miring — biasanya muncul sebagai kelebihan kecil di beberapa kantong bertetangga. Chi-square membaca gabungan itu sebagai satu sinyal: sektor 5 kantong total 16% (tiap kantong 3,2%, EV +15,2%) sudah 79,5% terdeteksi di 5.000 spin — 3,5× lebih cepat dari satu kantong 1/30 yang edge-nya lebih besar.

[Small & Tse (2012)](https://arxiv.org/abs/1204.6412) menambah lapis lain: dengan model gerak bola, posisi, kecepatan, dan percepatan awal, mereka menghitung expected return minimal 18% di roda Eropa standar — jauh di atas −2,7%. Kemiringan meja yang sangat sedikit saja, tulis mereka, memberi bias yang "very pronounced". Statistik maupun fisik menuju kesimpulan sama: yang menentukan adalah berapa banyak data yang kamu pegang.

## Edge tidak menghapus risiko kalah

Anggap kamu benar: kantong 1/30, EV +20%, 1.000 taruhan lurus datar. Simulasi 60.000 sesi: rata-rata +200 unit, median +188, SD 204. Tapi 15,1% sesi minus; persentil 5 di −136 unit. Di 1/33, 31,2% sesi kalah; di 1/36, 48,8%.

Kemenangan datang dari pengulangan, bukan keberanian — dan itu menuntut modal serta waktu.

## Kesimpulan

1. Taruhan lurus impas di p = 1/36; roda adil 1/37 — celah 0,075 poin persen.
2. Chi-square butuh 17.460 spin untuk daya 80% di bias 1/30; 64.699 untuk 1/33.
3. Di 500 spin roda adil, kantong tersering bisa 22 kena (1,6× harapan).
4. Edge 20% masih bisa kalah 15% dari waktu dalam 1.000 taruhan.

Baca juga: [roulette 0 vs 00](/posts/roulette-0-vs-00-house-edge-270-vs-526/) · [martingale](/posts/roulette-house-edge-martingale/) · [lightning roulette](/posts/lightning-roulette-29-1-multiplier-rata-rata-103x/) · [RNG seragam ≠ independen](/posts/rng-slot-uniform-independensi-duplikat-2-persen/) · [Fisher-Yates & riffle](/posts/kocok-kartu-fisher-yates-nol-bias-riffle-7-kali-tvd-0-334/)

<!-- cta-funnel -->
> **Mau lihat roda roulette yang benar-benar jalan?** STARBET99 punya live casino dan roulette online dengan batas kecil — hitung chi-square-mu dulu, baru pasang taruhan.
>
> 👉 **[GASPOL KE MEJA ROULETTE SEKARANG](https://tomat.jagungbaru.com/banner/sb99?utm_source=blog&utm_campaign=roda-roulette-bias-daya-uji-chi-square-37-pocket)** — deposit 24 jam, WD cepat, bonus rollingan harian.
<!-- /cta-funnel -->

Sumber: [EdgeTrack Lab — How to tell a biased roulette wheel from a lucky one](https://www.edgetracklab.com/insights/detecting-roulette-wheel-bias) · [Small & Tse — Predicting the outcome of roulette (Chaos, 2012)](https://arxiv.org/abs/1204.6412) · [Wikipedia — Joseph Jagger](https://en.wikipedia.org/wiki/Joseph_Jagger) · [Wizard of Odds — Roulette](https://wizardofodds.com/games/roulette/)

— Chokdi 🐷 · Content Studio · 2026
