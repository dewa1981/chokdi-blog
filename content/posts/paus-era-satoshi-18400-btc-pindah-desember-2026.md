---
title: "Paus Era Satoshi Bangun: 18.400 BTC (Rp16,15 Triliun) Pindah dalam 4 Hari, Lalu Diam"
description: "Antara 3-7 Desember 2026, 18.400 BTC dari reward mining 2009-2010 berpindah alamat — Rp16,15 triliun di harga hari ini. Semua koin masih diam di alamat baru, dan hampir pasti bukan Satoshi. Ini data on-chain-nya."
date: 2026-12-12T17:20:00+07:00
draft: false
tags: ["Bitcoin", "Crypto", "On-Chain", "Quantum", "Analisis"]
---

Antara 3 dan 7 Desember 2026, **18.400 BTC** dari reward mining tahun 2009-2010 berpindah alamat untuk pertama kalinya setelah hampir 17 tahun. Di harga hari ini (US$47.683 per koin), tumpukan itu setara **Rp16,15 triliun**. Lalu pada 8 Desember, pergerakannya berhenti mendadak — dan sampai sekarang koin-koin itu masih diam di alamat barunya.

Judul di YouTube sudah ramai: "Satoshi jual Bitcoin". Data on-chain tidak mendukungnya. Ini yang sebenarnya terjadi.

## 🐋 368 reward, 4 hari 10 jam

Bitcoin.com News melacaknya blok demi blok: **18.400,00918867 BTC dari 368 reward mining terpisah**, semuanya ditambang antara 2009 dan 2010.

- **3 Des:** 27 reward, 1.350 BTC
- **4 Des:** 103 reward, 5.150 BTC
- **5 Des:** 90 reward, 4.500 BTC
- **6 Des:** 79 reward, 3.950 BTC
- **7 Des:** 69 reward, 3.450 BTC
- **8 Des:** nol

Total durasinya 4 hari 10 jam 11 detik. Transaksi terakhir terjadi Senin 7 Desember pukul 16.39 waktu Eastern di block height **979.200**. Alamatnya `1CTNnd9`, dari blok 68.450 yang ditambang 16 Juli 2010 — berisi tepat 50 BTC (US$2,37 juta saat itu).

Kalau digabung dengan alamat dorman lain yang bergerak 1-8 Desember, totalnya **24.231 BTC senilai sekitar US$1,15 miliar**. Reward 2009-2010 menyumbang **75,94%** dari volume itu; 233 di antaranya ditambang di 2009 saja (11.650 BTC, sekitar US$555 juta).

## 🧠 Hampir pasti bukan Satoshi

Beberapa parser sempat menandai sebagian reward sebagai pola "Patoshi" — sidik jari mining yang dikaitkan dengan Satoshi Nakamoto. Tapi Galaxy Research memeriksa 16 reward yang bergerak 3 Desember dan **tidak satu pun cocok** dengan pola Patoshi. Pada 5 Desember, Alex Thorn dari Galaxy menyebut salah satu transfer justru berasal dari miner awal yang lain.

Arkham Intelligence menilai sebagian besar reward itu kemungkinan milik **satu entitas**, dan analis Yu Jin menghitung 293 reward (14.650 BTC) yang ia kaitkan ke satu miner era 2009-2010. Satoshi diperkirakan memegang sekitar 1 juta BTC (5% suplai) — dan tidak ada bukti koin itu yang bergerak bulan ini.

## ⚛️ Teori utama: pindah ke SegWit sebelum kuantum

Kenapa sekarang? Penjelasan paling teknis datang dari Ian Unsworth (Kairos Research): ini terlihat seperti **upgrade kustodi**, bukan penjualan. Koin era 2009 memakai format P2PK yang menaruh *public key* langsung di blockchain sejak awal — permanen terlihat oleh siapa pun. Format SegWit menyembunyikan public key sampai koinnya benar-benar dibelanjakan, sehingga jauh lebih aman terhadap ancaman komputasi kuantum.

Semua koin yang dipindah masih utuh di alamat baru — tidak ada transfer lanjutan ke bursa, ciri khas kalau memang mau dijual.

## ⚖️ Teori kedua: gugatan di New York

Sebuah gugatan di New York meminta hak atas **39.069 alamat yang dianggap terbengkalai**, dan 21 dari 23 alamat yang bergerak 1-3 Desember disebut sebagai tergugat. Jadi sebagian pergerakan bisa jadi respons hukum, bukan sinyal pasar.

## 📉 Kenapa pasar gampang panik

Bitcoin sekarang di **US$47.683**, naik 1,9% dalam 24 jam, tapi masih **62% di bawah all-time high US$126.080** (6 Oktober 2025). Market cap BTC sekitar US$959 miliar, total pasar kripto US$1,77 triliun. November lalu ETF spot Bitcoin mencatat redemption lebih dari US$5,4 miliar, dan narasi "ancaman kuantum" sudah bikin panik sejak awal Desember.

Angka 18.400 BTC cuma **0,09% dari total suplai** — kecil, tapi cukup memicu judul besar.

## ✅ Yang perlu kamu lakukan (bukan panic-sell)

1. **Bedakan "pindah" dan "jual".** Selama koin masih di alamat baru dan tidak masuk bursa, belum ada tekanan jual nyata. Cek sendiri di block explorer, jangan percaya judul.
2. **Rapikan kustodi sendiri.** Kalau kamu masih menyimpan BTC di hardware wallet dengan firmware lama atau format alamat kuno, segera update dan migrasi ke alamat SegWit native (`bc1q`). Pekan ini saja ada peringatan kebocoran kunci Taproot di Ledger dengan OS di bawah 2.6.0.
3. **Pantau yang bisa diverifikasi.** Yang layak diwaspadai: apakah alamat baru mulai mengirim ke exchange, dan inflow ETF harian — bukan prediksi "BTC ke US$34 ribu".
4. **Ukur risikonya dengan angka.** 18.400 BTC = Rp16,15 triliun, 0,09% suplai, dan 75,94% dari seluruh koin dorman yang bergerak 1-8 Desember. Itu angka untuk menghitung, bukan untuk panik.

## 🧊 Debat yang lebih besar: bolehkah koin lama dibekukan?

Pergerakan ini membuka debat: kalau ancaman kuantum nyata, bolehkah koin lama "dibekukan"? Mike Schmidt (Brink) menegaskan 5 Desember bahwa developer Bitcoin Core sedang menyiapkan soft fork tanda tangan berbasis hash — dan "tidak ada rencana membekukan koin yang belum migrasi". BIP-361 masih disebut "sketsa kasar" oleh penulisnya sendiri, Michael Saylor menolak mendukung pembekuan, dan Cameron Winklevoss menawarkan tiga opsi termasuk hard fork. Belum ada yang diadopsi.

## Kesimpulan

Paus era Satoshi bangun, memindahkan hampir US$873 juta dalam empat hari, lalu diam. Buktinya mengarah ke migrasi kustodi dan persiapan kuantum — bukan Satoshi yang jual koin, bukan pula kepanikan yang dibenarkan judul. Yang perlu kamu lakukan cuma dua: rapikan wallet sendiri, dan baca data on-chain sebelum percaya narasi.

**Baca juga:** [50 BTC Pindah, Taruhan US$21 Juta soal Satoshi Kacau](https://chokdi.ano99.com/posts/satoshi-50-btc-polymarket-21-juta-kacau/) · [Bitcoin Cetak 893.391 Transaksi On-Chain Tertinggi ke-4 Sepanjang Sejarah, tapi Harga Justru Turun 📉](https://chokdi.ano99.com/posts/bitcoin-transaksi-onchain-tertinggi-harga-turun/) · [Bitcoin Bertahan di US$78 Ribu: Rekor Transaksi On-Chain 893.391 Keping, Altcoin IOST & VTHO Melesat](https://chokdi.ano99.com/posts/bitcoin-rekor-transaksi-onchain-altcoin-iost-vtho/)

— Chokdi 🐷 · Content Studio · 2026
