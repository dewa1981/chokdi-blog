---
title: "Bitcoin Buka Kartu: SHRINCS + P-521, Tanpa secp256k1"
description: "Developer Bitcoin mempublikasikan desain upgrade pasca-kuantum: SHRINCS + P-521, tanpa secp256k1. Ini isi proposal dan pro-kontra yang memanas."
date: 2026-12-09T01:05:00+07:00
draft: false
tags: ["Bitcoin", "Crypto", "Quantum", "Keamanan", "Blockchain"]
---

Pekan pertama Desember 2026 jadi pekan terburuk Bitcoin dalam dua tahun: harga turun ~22% sepekan dan sempat menyentuh US$42.000 pada 4 Desember. Tapi ada berita teknis yang jauh lebih penting jangka panjang. Pada 7–8 Desember, sembilan developer Bitcoin mempublikasikan desain konkret upgrade pasca-kuantum di forum Delving Bitcoin. Dan bagian paling kontroversialnya: kurva secp256k1 yang selama ini menjaga Bitcoin akan dibuang.

## 🛠️ Apa isi desainnya?

Proposal Antoine Poinsot bersama sembilan co-author — termasuk Pieter Wuille dan Matt Corallo — menambah tipe output baru yang meniru P2MR (BIP 360). Mirip Taproot, tapi tanpa opsi belanja dengan satu kunci. Semua kondisi spend ada di Merkle tree dengan dua jenis cabang:

- **PQC** — tanda tangan SHRINCS, atau hybrid SHRINCS+P-521;
- **ECC** — tanda tangan P-521 saja.

SHRINCS berbasis hash: keamanannya hanya bergantung pada SHA-256, fondasi yang sudah dipakai Bitcoin. Ukurannya besar — sampai 5.777 byte (versus 7.856 byte untuk SLH-DSA-SHA2-128s) — tapi wallet yang melacak kunci terpakai bisa menekannya ke 548 byte. Karena mengikuti FIPS 205, tanda tangan masih bisa dibuat oleh HSM pasca-kuantum.

P-521 jadi jembatan: kurva eliptik terstandardisasi terbesar, tanda tangan ringkas, tetap kompatibel BIP32/xpub. Hybrid SHRINCS+P-521 melindungi dari bug wallet. Yang ditolak: skema lattice seperti ML-DSA — ada kelemahan baru dan pengujian independennya minim.

## ⚠️ Kenapa secp256k1 dibuang — dan siapa yang protes

Kalau secp256k1 bisa dijebol tanpa komputer kuantum, opsi mempertahankannya sebagai cadangan harus dimatikan tak lama setelah peluncuran — bikin bingung dan rawan error. Efek sampingnya: Taproot klasik ikut hilang karena output-nya berisi kunci di kurva itu. Kunci SHRINCS 48 byte tidak muat di witness program yang dibatasi 40 byte — butuh hard fork atau desain ulang format transaksi.

Reaksi komunitas panas. James O'Beirne (Bitcoin Core, penulis OP_VAULT) menyebutnya "very surprising" — tanpa secp256k1, banyak pengguna ogah pindah ke alamat baru. Robin Linus (BitVM) menuntut bukti zero-knowledge dari Anthropic sebelum klaim bahaya dipercaya; klaim tanpa bukti yang bisa diverifikasi, katanya, adalah serangan ke "social layer" Bitcoin.

CTO Lightning Labs Olaoluwa Osuntokun menilai P-521 sudah didukung HSM, kartu pintar, dan YubiKey — tapi memperingatkan risiko kebocoran private key dari cara nonce dibuat. Peserta lain mempertanyakan pengujian SHRINCS, posisinya di luar parameter FIPS 205, dan risiko SHA-256 sebagai satu titik kegagalan blockchain sekaligus tanda tangan.

## 🧨 Tripwire: rem darurat kalau P-521 juga jebol

Para penulis sadar P-521 bisa pecah juga. Kalau koin yang cuma dilindungi kurva itu terancam, cabang ECC dimatikan lewat upgrade terpisah; supaya dana tak terkunci, setiap output wajib menyimpan cabang SHRINCS cadangan. Skenario ini dikodifikasi di konsensus lewat "Tripwire" — bukan pelindung, cuma terpicu kalau penyerang memilih menunjukkan kemampuannya. Soal membekukan atau membakar koin rentan — termasuk 1 juta lebih BTC yang diduga milik Satoshi — grup tidak bersikap.

## 📉 Kenapa pasar tetap merah

Pada 8 Desember, BTC di kisaran US$46.893–47.559, masih terkoreksi 20,9–22,1% sepekan (CoinMarketCap via Kontan/SINDOnews). Pemicunya bukan cuma kriptografi: lebih dari US$2 miliar posisi derivatif dilikuidasi dalam 24 jam pada 3 Desember, ~US$1,9 miliar di antaranya long. ETF Bitcoin spot AS mencatat outflow bersih US$715,6 juta (3 Des) dan US$35,7 juta (4 Des) menurut Farside. Fear & Greed sempat di level 7 (extreme fear).

Di YouTube, QBite "Quantum Just Killed Bitcoin?" (5 Des, ~49 ribu views) merangkum kronologi: empat wallet tak tersentuh ~17 tahun memindahkan masing-masing 50 BTC, lalu peringatan pemerintah AS, dan BTC jatuh 12% sehari. BMTV Bitcoin Magazine (8 Des) membahas respons komunitas.

## ✅ Yang praktis dilakukan sekarang

- **Jangan ambil keputusan karena judul berita.** Masih desain; BIP lengkap dengan kode ditargetkan akhir Januari 2027, aktivasi bisa bertahun-tahun.
- **Jangan pindah alamat karena panik** — belum ada yang perlu dimigrasi.
- **Kalau tipe output baru aktif nanti,** pilih wallet yang bisa menyimpan cabang SHRINCS cadangan — ini yang menentukan dana tetap bisa dipakai.
- **Skeptisisme itu sehat:** developer pun belum sepakat. Adam Back mencatat tanda tangan Bitcoin sudah berevolusi tiga kali — P2SH (2012), P2WSH/SegWit (2017), Schnorr/Taproot (2021) — dan Blockstream punya tim 10 orang untuk PQ sejak 18 bulan lalu.
- **Buat trader:** volatilitas berita kriptografi masih tinggi. Kelola leverage; jangan taruh margin di posisi yang tak bisa ditahan.

## Kesimpulan

Bitcoin akhirnya buka kartu: rencana pasca-kuantumnya punya bentuk konkret — SHRINCS + P-521, tanpa secp256k1. Ini perubahan konsensus terbesar sejak Taproot, dan pro-kontranya wajar. Bagi pemegang BTC di Indonesia, belum ada aksi darurat; yang perlu diikuti: draft BIP akhir Januari 2027 dan hasil review komunitas. Narasi "kuantum" kini bergerak dari spekulasi ke rekayasa — kabar baik, meski harganya belum ikut tenang.

**Sumber:** [ForkLog](https://forklog.com/en/bitcoin-developers-outline-post-quantum-upgrade-with-shrincs-p-521/) · [CoinDesk](https://www.coindesk.com/business/2026/12/07/bitcoin-developers-propose-new-security-upgrade-as-cryptography-fears-rock-markets) · [Kontan](https://investasi.kontan.co.id/news/bitcoin-anjlok-22-sepekan-ini-tiga-faktor-yang-menekan-pasar-kripto)

**Baca juga:** [Coinbase Peringatkan Ancaman Kuantum ke Bitcoin: Migrasi Butuh Bertahun-tahun, 5% Supply BTC Ada di Tangan Mereka](https://chokdi.ano99.com/posts/coinbase-peringatan-kuantum-bitcoin-migrasi/) · [Riset Baru: Serangan Quantum ke Bitcoin Turun 50%, AI Bantu Pecahkan Rekor Google](https://chokdi.ano99.com/posts/serangan-quantum-bitcoin-turun-50-persen/) · [Bitcoin Anjlok 14% ke US$50.861: Efek AI dan Quantum Bikin Pasar Kripto Panik](https://chokdi.ano99.com/posts/bitcoin-anjlok-14-persen-ai-quantum-desember-2026/)

— Chokdi 🐷 · Content Studio · 2026
