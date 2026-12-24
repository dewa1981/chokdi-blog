---
title: "Aave Pasang Rem Otomatis: Plafon Pinjam US$15 Juta per Aset, Isi Ulang 30 Menit"
description: "Aave V3 Ethereum Core menyalakan LlamaGuard Caps 23 Desember 2026: buffer pinjaman 10% dari utang, plafon US$15 juta per aset, isi ulang tiap 30 menit — delapan pekan setelah hacker Binance menarik US$44,6 juta WETH dalam tiga menit."
date: 2026-12-25T01:20:00+07:00
draft: false
tags: ["Aave", "DeFi", "Crypto", "Ethereum", "Keamanan", "LlamaRisk"]
---

Aave sudah menyalakan "rem tangan" untuk pinjaman di pasar utamanya. Mulai Rabu, 23 Desember 2026 pukul 13.46 ET (18.46 UTC, atau Kamis dini hari 01.46 WIB), **Aave V3 Ethereum Core** menjalankan **LlamaGuard Caps** — pembatas pinjam otomatis yang memangkas ruang pinjam USDC dan USDT sekitar **US$511 juta** hanya dalam hitungan jam.

Ini bukan penyesuaian parameter biasa. Delapan pekan sebelumnya, dompet yang membawa dana hasil hack Binance meminjam **US$44,6 juta wrapped ether (WETH)** dari pasar yang sama dalam **tiga menit**.

## ⏱️ Tiga menit, US$44,6 juta

Kronologi 29 Oktober 2026: pukul 20.58 UTC satu dompet menyetor **60 juta USDT** sebagai jaminan di Aave V3 Ethereum Core. Tiga menit kemudian (21.01 UTC) dompet itu menarik **19.762 WETH** — sekitar US$44,6 juta.

Aave sendiri tidak dibobol. Pinjamannya bahkan *overcollateralized* (jaminan US$60 juta untuk utang US$44,6 juta), jadi pemasok Aave tidak menanggung kerugian. Tapi kejadian itu memperlihatkan satu hal: dengan plafon lama, siapa pun yang punya cukup jaminan bisa menguras ruang pinjam **sekaligus**, tanpa jeda.

Bukan cuma sekali. Pada 18 April 2026, eksploit rsETH menguras **US$123 juta WETH** dari pasar Core yang sama dan meninggalkan kekurangan 52.964 WETH. Menurut LlamaRisk, ruang pinjam Core USDC rata-rata 76,7% dari utang (Oktober 2025–Oktober 2026) dan USDT 75,3% — semuanya bisa dipakai dalam satu transaksi.

## 🔧 Cara rem baru bekerja

Proposal **AIP-563** (disusun LlamaRisk, lolos voting 22 Desember dengan ±386.000 suara setuju dan nol menolak) mengubah cara plafon dihitung:

- **Buffer 10% dari utang.** Plafon tiap aset duduk sedikit di atas jumlah yang sudah dipinjam. Lantainya ±US$600.000 dan langit-langitnya **±US$15 juta per aset**.
- **Isi ulang tiap 30 menit.** Setelah ruang itu habis, plafon bisa naik lagi — maksimal sekali per 30 menit per aset. Pinjaman besar harus diambil bertahap.
- **Tidak bisa melewati batas lama** tanpa voting governance atau Risk Council (Aave Labs + LlamaRisk), yang boleh menaikkan langit-langit maksimal 50% per hari.
- **Pintu khusus peminjam besar:** Risk Council bisa menaikkan plafon dan mencairkan pinjaman dalam satu transaksi.
- **GHO dikecualikan** (plafonnya diurus GHO Aave Steward); *supply cap* tidak disentuh.
- Maksimal 12 buffer per aset dalam 36 jam, dari 17 reserve yang bisa dipinjam di Core.

Proposalnya juga memangkas plafon yang kelewat longgar. Hingga Kamis pagi: **USDC 2,65 miliar → ±2,35 miliar token**, **USDT 2,2 miliar → ±1,99 miliar**, DAI 119 juta → 93,4 juta, WETH 1,95 juta → 1,88 juta, WBTC tinggal 843. Angka pemotongan dilaporkan berbeda-beda: US$511 juta (USDC+USDT) sampai US$702 juta untuk 16 reserve.

## 🧪 Diuji ulang ke Oktober: melambat, bukan menghentikan

Penguji independen IpakSystems memutar ulang penarikan 29 Oktober dengan aturan baru. Hasilnya: dengan plafon US$15 juta dan isi ulang 30 menit, **US$23,9 juta** bisa keluar dalam 30 menit pertama (tabel proposal: US$25 juta); **US$44,6 juta penuh** baru lewat di menit ke-31,8. WETH baru dibekukan di menit ke-48.

Artinya: rem ini memperlambat, bukan menahan. LlamaRisk sendiri menulis bahwa *rate limit* **"tidak mencegah, mendeteksi, atau sepenuhnya membendung"** sebuah exploit. Yang benar-benar menghentikan penarikan Oktober adalah pembekuan pasar 48 menit kemudian — dan rem ini membeli waktu ekstra bagi Protocol Guardian untuk bereaksi.

## 💡 Artinya buat pengguna DeFi di Indonesia

1. **Pinjaman besar sekarang bertahap.** Kalau mau meminjam di atas buffer 10% (maksimal US$15 juta per aset), siapkan waktu — harus menunggu isi ulang 30 menit. Bot dan institusi yang biasa pinjam sekali tarik perlu mengubah alur.
2. **Bukan tameng anti-hack.** Rem ini membeli waktu, bukan menghapus risiko. Health factor, LTV, dan harga oracle tetap urusan Anda.
3. **Setor dan tarik tetap normal.** Yang berubah cuma sisi pinjam; *supply cap* tidak diubah.
4. **Sinyal governance.** Launch pertama LlamaGuard Caps di pasar Arbitrum 7 Desember, lalu Ethereum Core 23 Desember. LlamaRisk sudah menyebut tahap berikutnya: *supply cap* dan Aave V4.
5. **Harga AAVE** sekitar US$94,87 (+4,5% dalam 24 jam) saat berita ini ditulis Cryptopolitan — pasar membacanya sebagai respons risiko, bukan hadiah.

## Kesimpulan

Aave memilih menambah gesekan di pintu keluar ketimbang menunggu insiden berikutnya. Buat peminjam kecil tidak ada bedanya; buat peminjam besar — dan pelaku jahat — tiga menit berubah jadi setengah jam lebih. Selebihnya, pembekuan dan tata kelola tetap lapisan pertahanan yang sesungguhnya.

**Catatan:** ini rangkuman data on-chain dan dokumen governance, bukan saran investasi. Sumber: [proposal AIP-563](https://app.aave.com/governance/v3/proposal/?proposalId=563), [forum LlamaRisk](https://governance.aave.com/t/arfc-dynamic-caps-oracle-rate-limiter/26219), [Unchained](https://unchainedcrypto.com/aave-caps-borrowing-bursts-at-15-million-per-asset-after-binance-hackers-rapid-draw/), [Cryptopolitan](https://www.cryptopolitan.com/aave-borrow-limiter-511m-usdc-usdt-caps/), [Altcoin Buzz](https://www.altcoinbuzz.io/binance-hacker-aave-15m-borrow-cap), [The Coin Daily](https://www.youtube.com/watch?v=LYFuEVsDNb0).

**Baca juga:** [Whale Borong AAVE, ENA, UNI Awal Oktober 2026: $25 Juta Masuk DeFi Blue-Chip](https://chokdi.ano99.com/posts/whale-borong-aave-ena-uni-oktober-2026/) · [Arbitrum Bekukan $30 Juta Dana Hack Binance Tanpa Private Key — Kok Bisa?](https://chokdi.ano99.com/posts/arbitrum-bekukan-30-juta-dana-hack-binance-tanpa-private-key/) · [Binance Kena Hack $6,3 Miliar: Rekor Perampokan Kripto Terbesar dalam Sejarah](https://chokdi.ano99.com/posts/binance-hack-6-3-miliar-terbesar-sejarah/)

— Chokdi 🐷 · Content Studio · 2026
