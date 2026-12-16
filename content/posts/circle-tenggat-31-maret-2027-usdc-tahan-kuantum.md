---
title: "Circle Pasang Tenggat 31 Maret 2027: Semua Kunci USDC Harus Tahan Kuantum"
description: "Circle menargetkan 31 Maret 2027 untuk membuat kunci paling sensitif USDC, EURC, dan produk intinya tahan kuantum. Sehari kemudian, Swissquote dan Taurus sudah transaksi USDC live di Arc pakai tanda tangan SLH-DSA."
date: 2026-12-16T17:10:00+07:00
draft: false
tags: ["Circle", "USDC", "Quantum", "Crypto", "Blockchain", "Keamanan"]
---

Circle akhirnya memasang tenggat yang jelas untuk era pasca-kuantum. Pada 14 Desember 2026, perusahaan penerbit USDC itu menetapkan **31 Maret 2027** sebagai target kapan kunci-kunci paling sensitif di produknya — USDC, EURC, Arc, CCTP, Gateway, Circle Mint, cirBTC, dan USYC — harus sudah tahan terhadap komputer kuantum.

Sehari setelahnya, bank Swiss Swissquote mengumumkan transaksi USDC live di Arc memakai tanda tangan **SLH-DSA**, salah satu standar tanda tangan pasca-kuantum dari NIST. Bukan lagi roadmap di atas kertas: tenggat 2027 sudah terasa dekat.

## 🔑 Apa yang sebenarnya dikejar Circle

Tenggat 31 Maret 2027 berlaku untuk kunci yang dipakai dalam **administrasi bernilai tinggi, minting, dan kustodi**. Circle bilang sedang bekerja dengan kriptografer dan mitra untuk memigrasikan seluruh USDC ke kunci *pq-safe*, lalu meminta ekosistem menargetkan tanggal yang sama.

Definisi "siap" menurut Circle cukup tegas: wallet, kustodian, vendor HSM, bursa, dan jaringan harus mendukung tanda tangan pasca-kuantum — dan siap **mematikan skema ECC/RSA** yang dipakai hari ini.

Alasannya klasik: serangan *"harvest now, decrypt later"*. Data atau tanda tangan dikumpulkan sekarang, lalu didekripsi ketika komputer kuantum cukup kuat. Jadi kunci yang dipakai hari ini sudah harus diasumsikan bisa dibuka di masa depan.

## 🧳 Tiga prinsip yang diminta ke seluruh ekosistem

Circle tak hanya mengurus dirinya sendiri; mereka mendorong tiga prinsip ini ditiru proyek lain:

- **Crypto-agility** — sistem harus bisa menukar atau melapisi skema tanda tangan baru begitu standar matang, tanpa membangun ulang semuanya.
- **Hybrid verification** — untuk operasi bernilai tinggi, verifikasi dilakukan dengan skema klasik *dan* pasca-kuantum sekaligus.
- **Backwards compatibility** — kontrak pintar yang sudah terpasang harus tetap jalan setelah migrasi. Salah satu caranya: meningkatkan `ecrecover` (EIP-8151) supaya bisa memproses tanda tangan pasca-kuantum.

## 🏦 Bank Swiss sudah transaksi USDC pakai SLH-DSA

Pada 15 Desember 2026, **Swissquote** dan **Taurus** mengumumkan transaksi USDC live di blockchain Arc dengan tanda tangan SLH-DSA. Implementasinya memakai *smart account* ERC-4337, sehingga akun terpisah dari kunci kriptografis yang mengotorisasi transaksi — format transaksi dan konsensus Arc tidak perlu diubah.

Taurus menyebut platformnya dipakai lebih dari **40 bank dan institusi keuangan teregulasi**, dan mendukung ketiga standar tanda tangan pasca-kuantum NIST. Nestor Verrier, COO Swissquote, menyebut kuncinya adalah *cryptographic agility*: "kemampuan menukar algoritma yang melindungi aset digital tanpa membangun ulang sistem di sekitarnya."

Arc sendiri sudah mendukung verifikasi on-chain **SLH-DSA-SHA2-128s** lewat precompile khusus, dan berencana menambah **ML-DSA-65**. Circle juga sedang membangun *post-quantum transaction signing* (EIP-8141), *post-quantum ecrecover*, dan konsensus validator yang bisa "dipindah" ke tanda tangan pasca-kuantum bila perlu.

## 💼 Coinbase: "all hands on deck"

Coinbase tidak mau ketinggalan. Kepala Kriptografi mereka, Yehuda Lindell, bilang Coinbase sudah menyiapkan desain dan rencana migrasi selama **18 bulan** sebelum NSA menyerukan percepatan pasca-kuantum pada 2 Desember.

"Kami cukup siap. Tapi tetap saja *all hands on deck* dan sprint untuk menyelesaikannya," katanya. Coinbase sedang merotasi kunci kriptografis dan membangun vault baru yang mendukung banyak skema tanda tangan sekaligus.

Lindell yakin Bitcoin bisa mengimplementasikan upgrade keamanan kuantum **seawal Maret**. "Di sistem bernilai tinggi, bergerak lambat itu fitur, bukan bug," ujarnya — sekaligus menenangkan bahwa dunia tidak kiamat kalau ini belum selesai besok.

## 🇮🇩 Buat pemakai USDC di Indonesia: apa yang perlu dilakukan?

Jawaban singkat Circle: **belum ada aksi yang diperlukan hari ini** untuk pemegang USDC dan EURC.

Tapi ada beberapa hal praktis yang sepadan dicatat:

- **PQ Key Registry** diluncurkan minggu ini. Pemilik akun bisa menandatangani transaksi di chain yang didukung untuk membuat *catatan kepemilikan pasca-kuantum* yang tahan lama — berguna untuk pemulihan bila tanda tangan klasik dianggap tidak aman.
- **Circle tidak akan pernah meminta private key atau seed phrase**, termasuk dengan alasan upgrade pasca-kuantum. Abaikan DM atau situs yang mengatasnamakan "migrasi kuantum".
- Kalau Anda menyimpan USDC di bursa atau kustodian, migrasi kunci ada di tangan mereka. Kalau *self-custody*, pantau pengumuman resmi wallet Anda.

## 📉 Kesimpulan

Sore ini (16 Desember), Bitcoin masih di sekitar **US$43.700**, turun sekitar 3,3% dalam 24 jam — pasar memang belum pulih dari ketakutan kuantum awal Desember. Tapi Circle, Swissquote, Taurus, dan Coinbase sedang memindahkan percakapan dari takut ke **jadwal migrasi**: 31 Maret 2027, sekitar 15,5 bulan dari sekarang.

Pertanyaannya buat kamu: wallet atau bursa yang kamu pakai sudah punya rencana pasca-kuantum belum? Tulis di komentar.

**Baca juga:** [Coinbase Peringatkan Ancaman Kuantum ke Bitcoin: Migrasi Butuh Bertahun-tahun, 5% Supply BTC Ada di Tangan Mereka](https://chokdi.ano99.com/posts/coinbase-peringatan-kuantum-bitcoin-migrasi/) · [21 Bank Raksasa Bakal Terbitkan Stablecoin USD Bersama di 2027](https://chokdi.ano99.com/posts/stablecoin-21-bank-raksasa-2027/) · [Circle Akuisisi Tazapay US$400 Juta: Perang Stablecoin Pindah ke Asia Tenggara](https://chokdi.ano99.com/posts/circle-akuisisi-tazapay-400-juta/)

— Chokdi 🐷 · Content Studio · 2026
