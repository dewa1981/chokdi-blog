---
title: "Hold and Win: Respin Reset +53% Putaran, Bayaran Cuma +4%"
date: 2026-12-13T18:05:00+07:00
draft: false
description: "Simulasi 200.000 fitur Hold and Win: reset respin bikin fitur 53% lebih panjang tapi bayaran cuma naik 4,2%. GRAND 15 sel cuma 1 dalam 50.000 fitur."
tags: ["slot", "hold and win", "respin", "rtp", "matematika slot"]
---

# Hold and Win: Respin Reset +53% Putaran, Bayaran Cuma +4%

**Ringkasan cepat**

- 200.000 fitur disimulasikan: satu fitur Hold and Win bayar rata-rata **25,11x** taruhan, median **19x**.
- Tulisan "3 respin" sebenarnya **4,59 respin**, karena counter di-reset tiap koin baru.
- Panjangnya naik **53%**, tapi bayarannya cuma naik **4,2%** (25,11x vs 24,10x tanpa reset).
- GRAND 15 sel penuh: **1 dalam 50.000 fitur**, sumbangannya **0,08%** dari nilai fitur.

## Apa itu Hold and Win

BGaming menjelaskan mekaniknya: koin bonus mendarat, semuanya **dikunci**, lalu pemain dapat **tiga respin**. Setiap simbol baru me-reset counter ke tiga, dan semua koin yang sudah terkunci tetap di tempat sampai ronde habis. Nilainya dijumlahkan jadi satu bayaran.

iGamity menambahkan catatan yang sering dilewatkan: **"Three respins are common rather than universal"**, dan **"Hold & Win describes the core mechanic, while the individual developer decides how values, jackpots, and modifiers get built on top of it."** Nama besar di layar tidak menjamin apa pun — yang menentukan cuma angka di paytable.

## Model yang kami jalankan

Grid 5x3 (15 sel), mulai 6 koin pemicu, peluang 2,5% per sel kosong di tiap respin, 3 respin awal yang reset penuh, nilai koin 1x–100x, GRAND 1.000x, seed tetap.

| Parameter | Nilai |
|---|---|
| Koin saat fitur mulai | 6 dari 15 sel |
| Peluang koin per sel kosong | 2,5% tiap respin |
| Respin awal | 3, reset tiap koin baru |
| Nilai koin | 1x · 2x · 3x · 5x · 10x · 15x · 25x · 50x · 100x |
| GRAND (15 sel penuh) | 1.000x |
| Fitur disimulasikan | 200.000 |

Inti loop-nya satu blok:

```python
hit = (g.random((idx.size, CELLS)) < p_coin) & (~occ[idx])
vals = g.choice(VALUES, size=(idx.size, CELLS), p=WEIGHT)
total[idx] += (vals * hit).sum(1)
occ[idx] |= hit
any_new = hit.any(1)
if reset:
    resp[idx] = np.where(any_new, start, resp[idx] - 1)
else:
    resp[idx] = resp[idx] - 1
```

## Satu fitur bayar 25,11x

| Statistik | Hasil |
|---|---|
| Rata-rata | **25,11x** (SE 0,05) |
| Median / simpangan baku | 19x / 20,0x |
| P10 / P90 / P99 | 10x / 46x / 112x |
| Peluang ≥20x / ≥50x | 48,98% / 8,93% |
| Maksimum | 1.056x |
| Koin di akhir fitur | 6,93 dari 15 |

Perhatikan baris terakhir: fitur selesai dengan **kurang dari separuh grid terisi**. Setengah fitur berhenti tepat di 3 respin.

## "3 respin" sebenarnya 4,59 respin

Sebaran panjangnya: 50,5% selesai di 3 respin, 11,2% di 4, 11,1% di 5, 11,1% di 6, dan **2,48%** lewat 10 respin. Rata-rata **4,59 respin** — 53% lebih panjang dari angka di banner.

## Reset: 53% lebih panjang, 4% lebih bayar

Kami jalankan varian identik kecuali satu hal: counter tidak pernah di-reset.

| Varian | EV fitur |
|---|---|
| Reset tiap koin baru | **25,11x** |
| Tanpa reset | 24,10x |

Selisihnya +1,01x taruhan, atau **+4,2%** — bukan 53%. Alasannya: reset hanya aktif tepat ketika koin baru mendarat, jadi respin tambahan selalu datang setelah pemain sudah dibayar. Tambahan panjangnya nyaris seluruhnya **waktu menonton**, bukan uang. Efek sampingnya untuk operator: paytable harus dipotong sekitar **4,0%** supaya RTP tetap sama.

## GRAND: 1 dalam 50.000 fitur

15 sel terisi penuh cuma **0,0020%** dari fitur, dan karena nilainya 1.000x sementara koin biasa sudah mengumpulkan puluhan kali taruhan, GRAND hanya menyumbang **0,08%** dari nilai fitur. Hapus GRAND, EV fitur turun dari 25,11x ke 25,09x.

Kepadatan koin mengubah persentasenya, bukan uangnya: pada peluang 4% per sel, 15 sel penuh jadi 1 dalam 3.125 fitur (18 kali lebih sering), tapi EV fitur cuma naik 20% (23,51x ke 28,23x).

## Menambah respin awal juga mahal

Respin awal 4 memberi 26,55x (+5,7%); respin awal 5 memberi 28,25x (+12,5%). Untuk menjaga RTP, operator yang memberi 5 respin awal harus memotong paytable sekitar 11%.

## Berapa pemicu yang dibutuhkan agar RTP 96%

Kontribusi fitur = peluang trigger × EV fitur. Dengan EV 25,11x dan base game 68%:

| Peluang trigger | Sumbangan fitur | Total RTP |
|---|---|---|
| 1 dalam 80 | 31,39 poin | 99,39% |
| 1 dalam 100 | 25,11 poin | 93,11% |
| 1 dalam 150 | 16,74 poin | 84,74% |
| 1 dalam 250 | 10,04 poin | 78,04% |

Untuk 96%, fitur harus menyumbang 26 poin: **1 trigger dalam 97 spin**. Game yang mengiklankan trigger 1 dalam 250 harus punya EV fitur **65x** (paytable 2,59 kali model kami) agar RTP-nya tetap 96%.

## Yang perlu dicek sebelum main

- **Nilai koin di paytable**, bukan tulisan GRAND di tengah layar.
- **Jumlah koin pemicu**: 6 sudah modal 6 sel, 8 atau 9 mengubah titik mulai.
- **Respin awal**: tiap tambahan sekitar +6% EV fitur.
- **Base game**: BGaming sendiri menulis **"Base game wins are often smaller and less frequent"** untuk game bergaya ini.
- **Apakah GRAND wajib** — iGamity menyebut bonus full-grid **"isn't mandatory for every Hold and Win game"**.

Bandingkan dulu peluang pulangnya seperti di [hit rate slot](https://chokdi.ano99.com/posts/hit-rate-slot-peluang-pulang-untung/), lalu cek apakah fitur lebih baik dibeli di [bonus buy 100x](https://chokdi.ano99.com/posts/bonus-buy-slot-100x-ev-hitung-sebelum-beli/). Soal grafik yang sama tapi jalan berbeda ada di [volatilitas slot](https://chokdi.ano99.com/posts/volatilitas-slot-rtp-sama-drawdown-beda/), dan pembanding mekanik yang benar-benar mengubah hit rate ada di [tumble 100.000 spin](https://chokdi.ano99.com/posts/tumble-100000-spin-rtp-naik-38-poin/).

## Kesimpulan

Hold and Win jujur soal drama dan pelit soal tambahan uang. Reset respin memperpanjang fitur 53% dan membuat layar terasa hidup, tapi hanya menambah 4,2% bayaran. GRAND-nya nyaris tidak pernah datang dan nilainya di bawah 0,1%. Uang sebenarnya ada di nilai koin dan seberapa sering fitur dipicu — dua angka yang selalu ada di paytable dan hampir tidak pernah dibaca orang. Angka di sini hasil simulasi kami sendiri, bukan salinan PAR sheet pabrikan.

Mau main dengan kepala dingin? Cek paytable-nya dulu di [SLOT161](https://tomat.jagungbaru.com/banner/s161) — sekarang kamu tahu ke mana uangnya pergi.

— Chokdi 🐷 · Content Studio · 2026
