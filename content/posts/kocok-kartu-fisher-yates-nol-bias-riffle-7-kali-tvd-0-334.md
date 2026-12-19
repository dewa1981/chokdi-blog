---
title: "Kocok Kartu: Fisher-Yates Nol Bias, Riffle 7 Kali TVD 0,334"
description: "Fisher-Yates lolos chi-square 121, naive swap 30.203, sort comparator 600.346. Riffle ke-7 di 52 kartu baru TVD 0,334 — semuanya dihitung ulang."
date: 2026-12-19T18:05:00+07:00
draft: false
tags: ["Kasino", "Shuffle", "RNG", "Kartu", "Matematika"]
---

Setiap ronde kartu — blackjack, poker, baccarat — dimulai dari langkah yang hampir tak pernah diperiksa pemain: mengocok. Di meja darat itu tangan atau mesin; di kasino online itu Fisher-Yates plus generator angka. Dua-duanya bisa salah tanpa kelihatan mata: urutannya tampak acak, padahal peluang tiap susunan tidak sama. Tiga algoritma kocok diuji dengan 5 kartu, lalu riffle dihitung persis sampai kartu ke-52.

## Tiga cara mengocok, satu yang benar

Fisher-Yates versi modern (Durstenfeld 1964, dipopulerkan Knuth) berjalan dari belakang: untuk i dari n−1 turun ke 1, pilih j acak di 0..i lalu tukar. Rentang j menyusut bersama sisa kartu — n × (n−1) × … × 2 jalur, dan n! habis dibagi bilangan itu, jadi tiap permutasi dapat 1/n!.

Versi naif cuma beda satu hal: j diambil dari **seluruh** deck di setiap putaran. Untuk 3 kartu ada 3³ = 27 jalur untuk 6 kemungkinan — 27 tidak habis dibagi 6, jadi ada susunan yang dapat 5 jalur dan ada yang cuma 4. Pembanding acak di `sort()` lebih parah lagi; Wikipedia menyebutnya "very likely to produce highly non-uniform distributions".

## Fisher-Yates: 600.000 kocokan, chi-square 121

Ujinya: 5 kartu (120 permutasi), 600.000 pengulangan, harapan 5.000 per permutasi. Fisher-Yates keluar dengan chi-square 121,1 pada df 119 — di bawah ambang kritis 1% (161), chi-square/df 1,02. Paling jarang 4.784 (0,96× harapan), paling sering 5.160 (1,03×). Tidak ada yang aneh — memang tidak seharusnya ada.

## Naive swap: chi-square 30.203

Algoritma yang sama diuji ke naive swap: chi-square **30.203** pada df 119 — 254 kali derajat bebasnya. Susunan paling jarang 3.022 (0,60×), paling sering 9.040 (1,81×): beda tiga kali lipat walau tak satu kartu pun terlihat aneh.

Enumerasi persis untuk 3 kartu (27 jalur) cocok dengan angka Wikipedia: [1,2,3], [3,1,2], [3,2,1] masing-masing 4/27 (14,81%), tiga sisanya 5/27 (18,52%) — padahal seragam berarti 16,67%.

Yang licin: kalau cuma posisi satu kartu diamati, biasnya hilang — kartu pertama mendarat di posisi 0 sebanyak 3.840 dari 200.000 (1,92% = 1/52), sebaran 52 posisinya chi-square 66,5 (df 51): lolos. Sama seperti [RNG slot](/posts/rng-slot-uniform-independensi-duplikat-2-persen/), yang rusak bukan ratanya angka, tapi hubungan antar-angka.

## Sort comparator: 11 kali lipat di Node

Pola `sort(() => Math.random() - 0.5)` diuji di Node 22 (V8), 5 kartu, 300.000 kali: chi-square **600.346** pada df 119. Permutasi tersering muncul 28.002 kali (11,20× harapan), terjarang 552 (0,22×). Untuk 3 kartu: 012 37,37% · 210 31,27% · 102 12,55% · tiga sisanya sekitar 6,26%.

## Riffle: rumus Bayer-Diaconis

Kalau kocokan tangan dimodelkan sebagai cut lalu interleave acak (model Gilbert–Shannon–Reeds), setelah k riffle peluang permutasi π adalah Q_k(π) = C(2^k + 52 − r, 52) / 2^(52k), dengan r = jumlah rising sequence. Banyaknya permutasi ber-r adalah bilangan Eulerian (Bayer & Diaconis, 1992).

| k riffle | TVD ke seragam |
| --- | --- |
| 4 | 1,0000 |
| 5 | 0,9237 |
| 6 | 0,6135 |
| 7 | 0,3341 |
| 8 | 0,1672 |
| 9 | 0,0854 |
| 10 | 0,0429 |

TVD 0 = persis seragam, 1 = tidak beririsan. Kode di bawah menghitungnya; 7 → 0,334 cocok dengan Wikipedia.

```python
from math import comb, factorial

def eulerian(n):
    A = [1]
    for size in range(1, n + 1):
        new = [0] * size
        for m in range(size):
            kiri = A[m - 1] if m else 0
            kanan = A[m] if m < len(A) else 0
            new[m] = (m + 1) * kanan + (size - m) * kiri
        A = new
    return A

def tvd_riffle(k, n=52):
    nf = factorial(n)
    total = 0.0
    for m, cnt in enumerate(eulerian(n)):
        top = 2**k + n - (m + 1)
        q = comb(top, n) / 2**(k * n) if top >= n else 0.0
        total += cnt * abs(q - 1 / nf)
    return total / 2

print([round(tvd_riffle(k), 4) for k in (5, 6, 7, 8)])
```

Keluarannya: `[0.9237, 0.6135, 0.3341, 0.1672]`.

## Satu riffle: 5,6 × 10⁻⁵¹ persen dari semua deck

52! = 8,07 × 10⁶⁷ kemungkinan urutan. Satu riffle hanya bisa menghasilkan permutasi dengan r ≤ 2, jumlahnya 2⁵² = 4.503.599.627.370.496 — sekitar 5,6 × 10⁻⁵¹ persen dari seluruh ruang. Dua riffle 2,5 × 10⁻³⁵ persen, tiga 1,1 × 10⁻¹⁹ persen. Permutasi identitas 53 kali lebih mungkin daripada permutasi lain setelah satu riffle.

## Buat meja dan mesin

Di meja live, satu sampai tiga riffle masih menyisakan struktur: kartu tetangga cenderung tetap bertetangga. Angka yang jadi kebiasaan adalah tujuh — 6 masih 0,61, 7 turun ke 0,33, 8 ke 0,17. Continuous shuffler lain urusan: sisa deck kembali tiap ronde, riwayatnya hilang. Di online, Fisher-Yates dengan RNG kriptografis; kalau mau bisa diaudit pemain, [provably fair](/posts/provably-fair-crash-hash-chain/) menyimpan jejak hash-nya.

## Yang dibawa pulang

1. Fisher-Yates chi-square 121 (df 119) → lolos; naive swap 30.203 → bocor 254×, 27 jalur vs 6 hasil.
2. Riffle: TVD 0,3341 di kocokan ke-7, turun ke 0,1672 di ke-8.

Baca juga: [hit rate slot](/posts/hit-rate-slot-peluang-pulang-untung/) · [volatilitas slot](/posts/volatilitas-slot-rtp-sama-drawdown-beda/).

<!-- cta-funnel -->
> **Mau lihat meja kartu live dengan urutan dari shuffler bersertifikat?** STARBET99 punya live casino, blackjack, baccarat, sampai slot.
>
> 👉 **[GASPOL CEK MEJA LIVE SEKARANG](https://tomat.jagungbaru.com/banner/sb99?utm_source=blog&utm_campaign=kocok-kartu-fisher-yates-riffle-tvd)** — deposit 24 jam, WD cepat, bonus rollingan harian.
<!-- /cta-funnel -->

Sumber: [Wikipedia — Fisher–Yates shuffle](https://en.wikipedia.org/wiki/Fisher%E2%80%93Yates_shuffle) · [Wikipedia — Gilbert–Shannon–Reeds model](https://en.wikipedia.org/wiki/Gilbert%E2%80%93Shannon%E2%80%93Reeds_model) · [Bayer & Diaconis (1992)](https://projecteuclid.org/journals/annals-of-applied-probability/volume-2/issue-2/Trailing-the-Dovetail-Shuffle-to-Its-Lair/10.1214/aoap/1177005705.full) · [Coding Horror — The Danger of Naïveté](https://blog.codinghorror.com/the-danger-of-naivete/)

— Chokdi 🐷 · Content Studio · 2026
