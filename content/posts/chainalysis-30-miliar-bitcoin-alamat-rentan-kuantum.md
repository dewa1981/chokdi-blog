---
title: "US$30 Miliar Bitcoin Kabur dari Alamat Rentan Kuantum"
description: "Chainalysis mencatat lebih dari US$30 miliar bitcoin pindah dari alamat rentan kuantum dalam sepekan: 610.000+ transaksi, porsi supply turun 35,9% ke 33%, dan hampir US$1 miliar koin 'hilang' ikut bangun."
date: 2026-12-13T01:05:00+07:00
draft: false
tags: ["Bitcoin", "Crypto", "On-Chain", "Quantum", "Chainalysis"]
---

Ancaman komputer kuantum ke Bitcoin biasanya cuma bahan debat panel. Pekan ini ancaman itu pindah ke data on-chain. Chainalysis mencatat **lebih dari US$30 miliar bitcoin keluar dari alamat yang dianggap rentan kuantum dalam waktu sekitar sepekan** — 610.000+ transaksi, dan porsi supply di alamat rentan turun dari 35,9% ke 33%.

Yang menarik bukan angka dolarnya: pemiliknya bergerak sebelum ada satu pun kunci benar-benar dipecahkan. Ini migrasi format alamat, bukan jual-panic.

## 📊 Angka intinya

Semua angka di bawah dari laporan Chainalysis 11 Desember 2026, membandingkan periode setelah peringatan NSA 2 Desember dengan baseline November:

- **US$30 miliar+** nilai bitcoin yang keluar dari alamat rentan kuantum.
- **610.000+ transaksi** — bukan gerakan satu whale, tapi ratusan ribu dompet.
- **35,9% → 33%**: porsi supply BTC di alamat rentan turun 2,9 poin persentase.
- **Hampir US$1 miliar** koin "hilang" (tidak bergerak 10+ tahun) ikut bangun.
- **3,61 juta BTC** berstatus "hilang" sebelum insiden; **2 juta** di antaranya ada di alamat rentan — lebih dari separuhnya milik Satoshi.
- **Hanya 3%** dari koin "hilang" itu yang langsung dikirim ke bursa.
- **Mei 2009**: koin tertua yang bergerak pekan ini. Pemiliknya menunggu 17 tahun.
- Harga sempat jatuh **US$59.000 → US$41.000** pada 3–4 Desember, menurut catatan Chainalysis.

## 🧠 Kenapa alamat lama jadi bom waktu

Kunci Elliptic Curve (ECDSA/Schnorr) bisa diturunkan dari public key oleh komputer kuantum yang cukup kuat lewat algoritma Shor. SHA-256 tidak — yang diserang adalah kurva, bukan hash.

Masalahnya, tidak semua alamat menyembunyikan public key sama:

- **P2PK** (koin era awal, termasuk milik Satoshi): public key ditulis langsung di output. Terbuka permanen, sejak hari pertama.
- **P2TR / Taproot** (`bc1p...`): public key juga ada di output. BIP-360 menyebutnya rentan untuk serangan jangka panjang.
- **P2PKH** (`1...`) dan **P2WPKH** (`bc1q...`): hanya hash public key yang tampil. Aman selama koin belum pernah dibelanjakan — setelah spend, public key permanen terlihat.

Pemicunya peringatan NSA pada 2 Desember: kemajuan AI membuat sistem kriptografi dianggap lebih lemah dari perkiraan sebelumnya, dan lembaga itu mendorong migrasi cepat ke kriptografi pasca-kuantum. Chainalysis menegaskan ini masih **teoretis** — belum ada bukti kunci Bitcoin berhasil dipecahkan.

## 🐋 Siapa yang pindah, siapa yang tenang

Yang paling gesit justru dompet non-kustodian: **7,6 kali** lebih banyak bitcoin dipindah ke alamat aman dibanding biasanya. Bursa dan lembaga keuangan hanya **4,4 kali** lipat.

Contoh paling besar: Binance memindahkan **340.525,76 BTC (sekitar US$15 miliar)** ke delapan alamat SegWit baru yang public key-nya belum terekspos (Galaxy Research via CNBC). Satu cold wallet berisi ~248.600 BTC dikosongkan dalam hitungan jam.

Miner lama yang menyimpan koin lebih dari satu dekade juga ikut bergerak. Chainalysis bahkan melacak aliran darknet market, fraud shop, scam, dan pencurian yang pindah ke dompet lebih aman.

Sebaliknya, pemilik koin "hilang" justru tenang: hanya 3% yang langsung ke bursa. Mereka memindahkan aset, bukan menjualnya.

## 🛡️ Cek dompet sendiri dalam 5 menit

1. **Lihat awalan alamat.** `bc1p` = Taproot, public key terbuka. `bc1q` dan `1...` = public key tersembunyi di balik hash sampai koin dibelanjakan.
2. **Pernah spend dari alamat itu?** Kalau ya, public key-nya sudah permanen di blockchain. Untuk simpanan besar, pindah ke alamat baru yang belum pernah dipakai.
3. **Jangan pakai ulang alamat.** Satu alamat untuk satu transaksi keluar = kebiasaan termurah mengurangi eksposur.
4. **Koin era awal (P2PK)** perlu perlakuan khusus: uji nominal kecil dulu, dan sadari risikonya — salah alamat = hilang permanen.
5. **Jangan panik jual.** Ini soal format alamat, bukan vonis Bitcoin sudah bobol.

## 🎯 Yang belum selesai

Kerja besarnya baru mulai. **33% supply masih di alamat rentan**, dan baru sekitar 1% dari 2 juta BTC "hilang" di alamat rentan yang benar-benar pindah.

Blueprint-nya sudah ada: 7 Desember, sepuluh developer Bitcoin pimpinan Antoine Poinsot mempublikasikan desain pengganti secp256k1 di Delving Bitcoin, draft ditargetkan akhir Januari 2027. Tapi desain bukan aktivasi — butuh konsensus dan kemungkinan hard fork.

Harga sudah balik ke **US$47.496** pada 12 Desember (+2% 24 jam, CoinGecko) — pasar mencerna migrasi ini sebagai operasi teknis, bukan kapitulasi.

## Kesimpulan

Pelajaran terbesar pekan ini bukan soal quantum computer datang tahun berapa, tapi soal format tempat koin kita tinggal. Pemilik 2 juta BTC rentan baru memindahkan 1% — mayoritas besar masih menunggu, dan itu pekerjaan bertahun-tahun, bukan sepekan.

Kalau kamu punya koin yang lama tidak disentuh, cek alamatnya hari ini — sebelum ada yang panik.

Sumber: [Chainalysis — $30 Billion in Quantum-Vulnerable Bitcoin Moved to Safer Addresses](https://www.chainalysis.com/blog/quantum-vulnerable-bitcoin-addresses-december-2026/) · [CNBC — Binance moves $15 billion in bitcoin as quantum fears grow](https://www.cnbc.com/2026/12/08/binance-bitcoin-quantum-fears.html) · [QNT Desk (YouTube) — The Quantum Upgrade Is Being Built](https://www.youtube.com/watch?v=mkzmM-XjVsw) · [BIP-360](https://github.com/bitcoin/bips/blob/master/bip-0360.mediawiki)

**Baca juga:** [Bitcoin Jebol US$53 Ribu: Alarm Kuantum NSA + Taruhan Hike 50 Bps](https://chokdi.ano99.com/posts/bitcoin-jebol-53-ribu-kuantum-nsa-fed-hike-50-bps/) · [55% Supply Bitcoin di Bawah Harga Beli — Lebih Dalam dari Bear Market 2022](https://chokdi.ano99.com/posts/bitcoin-55-persen-supply-rugi-lebih-dalam-2022/) · [Whale Beli 14.335 BTC di Oktober 2026 — Tapi Jangan Telan Angkanya Mentah-Mentah](https://chokdi.ano99.com/posts/whale-onchain-cara-baca-data-oktober-2026/)

— Chokdi 🐷 · Content Studio · 2026
