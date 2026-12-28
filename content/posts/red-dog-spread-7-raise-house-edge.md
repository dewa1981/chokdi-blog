---
title: "Red Dog: Tanpa Raise House Edge 7,97%, dengan Raise 2,80%"
description: "Dua kartu ujung, satu kartu tengah. Enumerasi 97.032 pasangan kartu: house edge Red Dog 2,798% — tapi 7,968% kalau kamu tidak pernah menaikkan taruhan."
date: 2026-12-28T12:05:00+07:00
draft: false
tags: ["Red Dog", "In Between", "Acey Deucey", "House Edge", "Edukasi Judi"]
---

Red Dog — disebut juga in-between atau acey-deucey — cuma memakai tiga kartu: dua kartu dibuka, satu kartu ketiga harus mendarat di antaranya. Terdengar sederhana; yang tidak sederhana adalah tabel bayarannya. Saya hitung ulang 97.032 pasangan kartu pertama dari sepatu enam deck; hasilnya cocok sel per sel dengan tabel Wizard of Odds: house edge 2,798% — tapi hanya kalau pemain memakai haknya menaikkan taruhan. Tanpa itu, angkanya 7,968%.

## Aturan 30 detik

Kartu dinilai seperti poker, As selalu tinggi, motif tidak penting. Pemain pasang taruhan, bandar membuka dua kartu. Tiga kemungkinan:

- Dua kartu berurutan (4 dan 5) → push, taruhan kembali.
- Dua kartu sama (6 dan 6) → satu kartu ketiga dibuka; kalau nilainya sama lagi, pemain dibayar 11:1; kalau tidak, push.
- Selain itu, bandar mengumumkan spread — jumlah nilai kartu di antara keduanya. Pemain boleh menaikkan taruhan sampai sebesar taruhan awal, lalu kartu ketiga dibuka. Kalau kartu ketiga jatuh di antara dua kartu ujung, pemain menang sesuai tabel; kalau sama atau di luar, taruhan hilang.

| Spread | Bayaran |
| --- | --- |
| 1 kartu | 5:1 |
| 2 kartu | 4:1 |
| 3 kartu | 2:1 |
| 4 kartu atau lebih | 1:1 |

## Peluangnya naik 7,74 poin per kartu

Kuncinya satu baris: dengan sepatu d deck, peluang menang untuk spread s adalah 4ds/(52d−2). Di enam deck, tiap tambahan satu spread menambah 24 kartu baik dari 310 kartu tersisa, jadi 7,742% × s — spread 1 cuma 7,74%, spread 11 sudah 85,16%. Karena bayaran 1:1 berlaku untuk spread 4 sampai 11, satu harga itu menutupi peluang yang berbeda hampir tiga kali lipat.

| Spread | Peluang menang | Dibayar | EV per unit |
| --- | --- | --- | --- |
| 1 | 7,742% | 5:1 | −53,55% |
| 2 | 15,484% | 4:1 | −22,58% |
| 3 | 23,226% | 2:1 | −30,32% |
| 4 | 30,968% | 1:1 | −38,06% |
| 5 | 38,710% | 1:1 | −22,58% |
| 6 | 46,452% | 1:1 | −7,10% |
| 7 | 54,194% | 1:1 | +8,39% |
| 8 | 61,935% | 1:1 | +23,87% |
| 9 | 69,677% | 1:1 | +39,35% |
| 10 | 77,419% | 1:1 | +54,84% |
| 11 | 85,161% | 1:1 | +70,32% |

Titik impas bayaran 1:1 ada di peluang 50%, yaitu spread 6,458 — jadi spread 6 masih −7,10% dan spread 7 sudah +8,39%. Harga adil untuk spread 1 sebenarnya 11,92:1, dibayar 5:1; untuk spread 3 adil 3,31:1, dibayar 2:1.

## Satu keputusan bernilai 5,17 poin

Pemain melihat spread sebelum menambah taruhan — mirip double down di blackjack. Karena hanya spread 7 ke atas yang EV-nya positif, itulah yang menyelamatkan pemain. Tanpa pernah raise, house edge 7,968%. Raise hanya di spread 7 atau lebih: 2,798%. Naikkan di semua spread: 21,709% — setiap tambahan di spread 1–6 cuma membeli kerugian.

Peluang mendapat spread 7+ hanya 17,809% tangan, sekitar 1 dari 5,6. Karena taruhan rata-rata jadi 1,1781 unit, element of risk yang dipakai Wizard turun ke 2,375%, dan simpangan baku hasilnya 1,60 unit per tangan. Kontribusinya rapi: spread 1–6 menyumbang −18,912 poin persen, spread 7–11 +10,340, dan aturan pasangan +5,773 — jumlahnya −2,798.

## Makin banyak deck, makin ramah

Arahnya berlawanan dengan blackjack: tambah deck justru menurunkan house edge.

| Deck | House edge | Element of risk | Peluang raise |
| --- | --- | --- | --- |
| 1 | 3,155% | 2,672% | 18,100% |
| 2 | 3,077% | 2,609% | 17,924% |
| 4 | 2,884% | 2,447% | 17,837% |
| 6 | 2,798% | 2,375% | 17,809% |
| 8 | 2,751% | 2,335% | 17,794% |

Sumbernya aturan pasangan 11:1. Di satu deck kartu yang cocok tinggal 2 dari 50, jadi bayaran itu bernilai 12 × 4% − 1 = −52%. Di enam deck tersisa 22 dari 310 (7,0968%) → −14,84%; di delapan deck 30 dari 414 (7,2464%) → −13,04%. Makin banyak deck, aturan pasangan makin murah hati.

## Seperlima tangan tidak ada keputusan

Sebelum kartu ketiga, 21,1175% tangan sudah selesai tanpa keputusan: 14,2468% kartu berurutan dan 7,3955% pasangan — yang 92,9% di antaranya juga push. Sisa 0,5248% adalah satu-satunya jalan ke bayaran 11:1, kira-kira 1 dari 190 tangan. Jadi dari 100 tangan: 21 push, 18 menawarkan raise, sisanya kalah atau menang di satu angka tetap.

## Satu kartu yang diatur berbeda

Satu detail tidak seragam antar yurisdiksi. Aturan resmi Washington State Gambling Commission menulis kalau kartu ketiga sama dengan salah satu kartu ujung, tangan dianggap push — bukan kalah seperti di halaman Wizard of Odds dan Wikipedia. Ubah satu baris itu, hitungannya berbalik: tiap spread dapat tambahan 14,8387 poin, EV spread 6 jadi +7,74%, ambang raise turun ke spread 6, dan house edge enam deck berubah menjadi keunggulan pemain +12,02%. Dokumen itu tidak memberi contoh angka spread untuk kartu 4 dan 10, jadi 12,02% berlaku kalau bucket bayarannya sama; yang pasti, satu baris *push* memindahkan permainan ini dari rumah ke pemain — baca aturan meja sebelum duduk.

## Checklist meja

- Raise hanya di spread 7 atau lebih; di 1–6 tambahan taruhan cuma menambah kerugian.
- Bayaran 1:1 untuk spread 4–11 berarti satu harga untuk peluang 30,97% sampai 85,16%.
- 21,12% tangan push; 0,52% jalan ke 11:1.
- Delapan deck lebih ramah dari satu deck (2,751% vs 3,155%).
- Versi aturan WSGC: ambang naik turun ke spread 6 dan angkanya berbalik ke pemain.

Baca juga: [baccarat banker vs player](/posts/baccarat-banker-vs-player-house-edge/) · [roulette dan martingale](/posts/roulette-house-edge-martingale/) · [craps pass line vs any 7](/posts/craps-house-edge-pass-line-vs-any-7/) · [sicbo 216 kombinasi](/posts/sicbo-216-kombinasi-house-edge/) · [kelly criterion](/posts/kelly-criterion-ukuran-taruhan-bankroll/) · [blackjack basic strategy](/posts/blackjack-basic-strategy-ev-per-kartu/).

<!-- cta-funnel -->
> **Mau coba meja kartu lain yang tabelnya lebih jujur?** VIP579 punya meja baccarat, roulette, sicbo, dan permainan kartu — semua dalam satu akun.
>
> 👉 **[GASPOL MAIN SEKARANG](https://tomat.jagungbaru.com/banner/vip?utm_source=blog&utm_campaign=red-dog-spread-7-raise-house-edge)** — deposit 24 jam, WD cepat, bonus rollingan harian.
<!-- /cta-funnel -->

Sumber: [Wizard of Odds — Red Dog](https://wizardofodds.com/games/red-dog/) · [Wikipedia — Red dog (card game)](https://en.wikipedia.org/wiki/Red_dog_(card_game)) · [Washington State Gambling Commission — Red Dog Poker Game Rules (PDF)](https://wsgc.wa.gov/sites/default/files/2023-11/112_red-dog.pdf)

— Chokdi 🐷 · Content Studio · 2026
