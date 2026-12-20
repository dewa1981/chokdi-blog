---
title: "Waystone: Rencana Baru Bitcoin Lawan Ancaman Quantum — P-521, SHRINCS, Alamat bc1z"
description: "Pieter Wuille dan developer Bitcoin merilis Waystone 17 Desember 2026: tipe output P2MR, tanda tangan P-521/SHRINCS/hybrid, dan Tripwire dicabut setelah ditolak komunitas. Statusnya masih draft — BIP lengkap dijanjikan akhir Januari 2027."
date: 2026-12-20T17:45:00+07:00
draft: false
tags: ["Bitcoin", "Crypto", "Quantum", "Keamanan", "Waystone"]
---

Pada 17 Desember 2026 malam waktu AS, Bitcoin Core developer **Pieter Wuille** (sipa) memposting proposal bernama **Waystone** di forum Delving Bitcoin. Proposal ini revisi dari desain 7 Desember — dan perubahannya besar: mekanisme *Tripwire* yang paling ditolak komunitas dicabut seluruhnya.

Kabar ini penting karena satu alasan. Setelah peringatan post-quantum dari tiga lembaga AS pada 2 Desember (NSA, CISA, ONCD), Bitcoin turun **29% dalam 57 jam** — dari US$58.843 ke US$41.949. Pasar bertanya: apa yang sedang dilakukan Bitcoin? Waystone adalah jawaban teknis pertama yang konkret.

## 🧭 Apa isi Waystone

Waystone menambah tipe output baru bernama **Pay-to-Merkle-Root (P2MR)**, sesuai draft BIP-360. Sederhananya: alamat P2MR mengunci koin ke pohon syarat belanja, dan kunci publik tetap tersembunyi sampai koinnya dibelanjakan. Skripnya memakai aturan dan opcode yang sama dengan Taproot.

Setiap kunci publik membawa satu byte penanda tipe. Pemegang koin bisa memilih tiga skema:

- **P-521** — kurva eliptik yang lebih besar: kunci publik 66 byte, tanda tangan 131 byte. Belum quantum-safe, tapi margin keamanan klasiknya lebih lebar.
- **SHRINCS** — skema tanda tangan berbasis hash (SHA256), draft BIP-363. Ukuran tanda tangannya 548 sampai 5.777 byte.
- **Hybrid** P-521 + SHRINCS — tetap aman selama salah satunya belum jebol.

Masing-masing opsi bisa ditambah kunci **secp256k1** (kurva lama), sehingga pembelanjaan butuh dua tanda tangan. **Tidak ada opsi secp256k1 murni.** Alamat yang diawali **bc1z** berarti "aman kalau secp256k1 melemah", sehingga siapa pun bisa melihat di on-chain berapa koin yang sudah pindah.

Para penulis memilih P-521 karena ini kurva eliptik prime-field terbesar yang terstandar. Mereka melewati ML-DSA dan skema post-quantum standar lain karena "terobosan baru-baru ini di kriptografi lattice". Waystone akan masuk lewat **soft fork**.

## 🔥 Tripwire dicabut, secp256k1 masih jadi debat

Draf 7 Desember (Antoine Poinsot dan sembilan developer lain) memasang *Tripwire*: jalur P-521 bisa dimatikan lewat soft fork berikutnya kalau P-521 terancam, dan wallet wajib menyiapkan cabang cadangan SHRINCS. Kritiknya keras — developer Greg Maxwell menyebut Tripwire non-opt-in sebagai "konsesi yang tidak bisa diterima".

Waystone menghapus kewajiban itu. "Kami menerima banyak pushback, dan migrasi seperti ini tidak bisa jalan tanpa konsensus dan adopsi, jadi kami mencabut bagian itu," tulis para penulis.

Yang belum selesai: larangan secp256k1 murni. James O'Beirne menyebutnya "non-starter", Francis Pouliot tidak mendukung "Waystone apa adanya". Ada juga proposal tandingan **Hashcover** (11 Des) yang tetap membolehkan secp256k1. Artinya status Waystone masih draft: **belum ada nomor BIP, belum ada aktivasi, belum ada aturan protokol yang berubah.**

## 📅 Jadwal & pembanding

- **3 Desember** — sembilan developer inti Bitcoin berjanji menjadikan tanda tangan post-quantum prioritas utama dan menargetkan draf proposal lengkap **akhir Januari 2027**. Di hari yang sama, harga Bitcoin anjlok 15% karena kekhawatiran quantum.
- **2 Desember** — advisory gabungan NSA, CISA, dan ONCD meminta transisi cepat ke kriptografi post-quantum. Delapan perusahaan teknologi mendukung: Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, dan Oracle. Pihak berwenang menegaskan belum ada ancaman langsung.
- **14 Desember** — Grayscale merilis peta "quantum readiness". Lima rantai sudah punya wallet post-quantum live: **NEAR, Algorand, Sui, Stellar, Bittensor**. Bitcoin, Ethereum, dan Solana masih tahap proposal. Salah satu grafiknya menandai sekitar sepertiga suplai Bitcoin sebagai "quantum exposed" — kunci publik yang sudah terlihat di chain.
- **17 Desember** — ARK Invest membahas Waystone di podcast Bitcoin Brainstorm. Mike Schmidt (Brink) menyebut butuh 12 sampai 18 jam dari pengumuman NSA sampai para developer menjadikannya prioritas.

## 💡 Poin praktis buat pemegang kripto di Indonesia

1. **Bedakan advisory dan eksploit.** Tidak ada bukti serangan quantum yang bisa memecahkan secp256k1 saat ini. Yang berubah adalah ekspektasi — dan pasar sudah membayarnya mahal.
2. **Rapikan kebersihan alamat.** Kunci publik yang sudah terekspos (alamat lama, P2PK, alamat yang dipakai berulang) adalah yang paling terpapar. Pakai alamat baru per transaksi, dan jangan asal pindah koin hanya karena judul berita.
3. **Pantau proposal, bukan FUD.** Yang menentukan adalah dukungan konsensus untuk P2MR dan SHRINCS — bukan token yang mengklaim "quantum-proof".
4. **Level harga yang dibicarakan:** US$47.000 (berhasil direbut 19 Des lewat short squeeze setelah US$313 juta posisi short BTC dan ETH terlikuidasi), US$45.000 (support), US$39.000 (skenario bottom Bitfinex Alpha). CME futures buka lagi 21 Des, opsi kedaluwarsa 25 Des.
5. **Kalender developer:** draf BIP akhir Januari 2027. Sebelum itu, semuanya masih wacana di forum.

## Kesimpulan

Waystone bukan penyelamat — upgrade-nya belum aktif dan masih diperdebatkan. Tapi ini sinyal bahwa Bitcoin punya jalur kerja yang konkret: P-521, SHRINCS, atau hybrid, tanpa mematikan koin siapa pun. Untuk pemegang, respons paling mahal tetap panik menjual di bawah US$45 ribu pada hari yang sama saat para developer duduk menulis proposal.

**Catatan:** ini rangkuman data pasar dan dokumen teknis, bukan saran investasi.

**Baca juga:** [Bitcoin Buka Kartu: SHRINCS + P-521, Tanpa secp256k1](https://chokdi.ano99.com/posts/bitcoin-pasca-kuantum-shrincs-p521-buang-secp256k1/) · [Bitcoin US$62.714: Waller Buka Opsi Naik 50 Basis Poin, Pasar Cuma Harga 25](https://chokdi.ano99.com/posts/bitcoin-62-ribu-waller-50-basis-poin-november-2026/) · [Paper Anthropic soal ML-KEM: Kenapa Bitcoin Ikut Anjlok 13% dan Koin PQC Terbang 150%](https://chokdi.ano99.com/posts/paper-anthropic-ml-kem-panic-bitcoin-2026/)

— Chokdi 🐷 · Content Studio · 2026
