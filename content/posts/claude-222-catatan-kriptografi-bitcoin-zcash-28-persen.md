---
title: "Claude Terbitkan 222 Catatan Kriptografi: Bitcoin Lompat ke US$49 Ribu, Zcash +28%, Dua Celah yang Terlewat"
description: "Anthropic merilis 222 catatan kriptografi \"By Claude\" pada 22 Desember 2026. Bitcoin naik 5% ke US$48.000 dan Zcash melonjak 28%, tapi review 17 bab itu juga menemukan dua celah: wallet bisa lolos tanpa backup kuantum, dan verifikasi blok bisa jadi 10 kali lebih lambat."
date: 2026-12-24T09:30:00+07:00
draft: false
tags: ["Bitcoin", "Crypto", "Kuantum", "Anthropic", "Claude", "Zcash", "Desember 2026"]
---

Selasa malam 22 Desember 2026 waktu AS, Anthropic mengunggah repositori `anthropics/crypto-notes` ke GitHub: **222 catatan riset kriptografi yang ditandai "By Claude"**. Dalam dua jam, Bitcoin naik sekitar 5% ke **US$48.000** dan sempat menyentuh **US$49.000** — padahal isi catatannya bukan "Bitcoin aman".

Justru sebaliknya: catatan itu memuji desainnya, lalu menunjukkan **dua celah implementasi** dan satu risiko kecepatan yang hampir tidak dibahas di berita Indonesia.

## 📦 Apa yang sebenarnya dirilis

Repo itu menyebut isinya "rough notes and working ideas related to cryptography research" — catatan kasar, bukan whitepaper resmi. Dua bagian yang paling dekat ke pasar:

- **Note 000011-bitcoin-upgrade**: review 17 bab atas proposal upgrade kriptografi Bitcoin yang ditulis Antoine Poinsot dan sembilan kontributor lain (diposting di Delving Bitcoin, 7 Desember).
- **Note 000012-pq-zcash**: telaah pasca-kuantum untuk Zcash. Claude menyebut kriptografi Zcash *"perhaps the most sophisticated cryptography ever deployed"*.

Catatan: review ini menilai proposal 7 Desember — belum revisi Waystone (17 Des) atau Hashstone (19 Des).

## ⚙️ Desainnya: dua kunci di satu alamat

Proposal itu memberi setiap alamat baru dua cara mengotorisasi pembayaran: cara harian (kriptografi yang lebih kuat dari sekarang, transaksi tetap kecil) dan **cadangan tahan kuantum** yang bisa dipakai kalau cara harian dimatikan lewat soft fork.

Harganya ada di ukuran data:

| | Sekarang | Usulan |
|---|---|---|
| Ukuran tanda tangan | 64 byte (Schnorr) | 5.777 byte untuk cadangan |
| Pembayaran per blok | ~4.700 | ~3.400 (cara harian) / sedikit di atas 300 (cadangan) |

Tanda tangan cadangan **90 kali lebih besar**. Blok Bitcoin punya batas ukuran, jadi makin banyak yang memakai cadangan → makin sedikit transaksi per blok → potensi fee naik.

## 🔍 Yang Claude temukan

Kesimpulan besarnya positif: dengan asumsi fungsi hash ideal dan penandatanganan deterministik, memalsukan tanda tangan cadangan *"nearly as hard as brute force"* — bahkan untuk penyerang yang mau menerima satu dari seratus juta kunci.

Tapi tiga temuan di bawah ini yang lebih berguna:

1. **Wallet bisa "lolos syarat" tanpa punya backup kuantum yang benar.** Aturan terpenuhi di data, sementara backup-nya lemah. Setelah pengalihan, transaksi lewat jalan pintas itu bisa hanya **seperenam** biaya jalur cadangan — insentif ekonomi untuk curang — dan sulit terlihat di record blockchain.
2. **Software tanda tangan bisa benar di tes, bocor di implementasi.** Di satu skenario uji, tanda tangan lolos verifikasi tetapi membocorkan cukup informasi untuk membongkar kunci. Tes rutin "tanda tangani lalu verifikasi" tidak menangkapnya. Rekomendasi Claude: spesifikasi penandatanganan yang ketat plus test vector resmi.
3. **Verifikasi blok bisa 10 kali lebih lambat.** Kalau batas ukuran data transaksi diubah tanpa pengaman tambahan, blok kasus terburuk naik dari sekitar **3 detik ke 33 detik** di satu core (mesin uji Anthropic).

Hardware wallet dan Lightning juga harus ikut berubah — dan karena syarat pembayaran menempel di koin, keputusan hari ini ikut dibawa pemegangnya bertahun-tahun.

## 📈 Angkanya di pasar

- **22 Desember:** BTC low US$44.620, high US$49.483, tutup **US$47.983 (+6,67%)** (CoinGlass). Rentang hariannya ~10,8%.
- **Zcash:** ZEC naik dari ~US$610 (22 Des) ke ~US$783 (23 Des) — **+28%** (CoinGecko).
- **23 Desember:** setelah data PCE November, BTC mundur ke tutup **US$46.998 (−2,05%)**.
- **24 Desember, 09.30 WIB:** BTC **US$47.137** ≈ Rp868,6 juta per koin (CoinGecko; kurs implisit ~Rp18.427).

Latar belakangnya: riset kriptografi Anthropic (30 November) dan pernyataan bersama Anthropic–OpenAI soal transisi pasca-kuantum (2 Desember) ikut menekan pasar sampai Bitcoin jatuh ke **US$40.863** pada 5 Desember — terendah sejak Januari 2024. Selasa lalu giliran catatan Claude yang mengangkat harga.

## 💡 Yang praktis buat pegang

- **"Claude bilang Bitcoin aman" itu terlalu jauh.** Catatan itu bilang matematikanya kuat; implementasinya belum. Bedanya penting.
- **Pisahkan berita teknik dari berita harga.** Naik 5% dalam dua jam setelah repo GitHub muncul lebih mirip reaksi naratif daripada penilaian ulang fundamental.
- **Pemilik ETH:** developer inti Ethereum sepakat 22 Desember membatasi keputusan finalitas ke 6.144 validator dari ~613.000 — jalur pasca-kuantum ETH menekan validator kecil.
- **Jangan pakai leverage di hari headline.** Rentang harian ~10,8% di 22 Desember lalu berbalik −2% keesokan harinya.
- **Yang layak diikuti:** diskusi BIP 360 dan Delving Bitcoin, bukan repo catatan kasar.

## Kesimpulan

Rilis 222 catatan Claude adalah kabar baik untuk arah pasca-kuantum Bitcoin: matematikanya dinilai kuat. Nilai yang sebenarnya ada di daftar celahnya — wallet yang bisa lolos tanpa backup, penandatanganan yang bocor diam-diam, dan verifikasi blok yang bisa jadi sepuluh kali lebih lambat. Itu pekerjaan 2027, bukan alasan mengejar candle hari ini.

**Sumber:** [CoinDesk: Bitcoin jumps to $48,000 as Anthropic's Claude has good things to say on cryptography upgrades](https://www.coindesk.com/markets/2026/12/22/bitcoin-jumps-to-usd48-000-as-anthropic-s-claude-has-good-things-to-say-on-cryptography-upgrades) · [CoinDesk: Inside Claude's review of bitcoin's quantum defenses and the gaps it found](https://www.coindesk.com/tech/2026/12/23/anthropic-s-claude-flags-gaps-in-bitcoin-s-plan-to-guard-against-quantum-computers) · [Bitcoin Magazine: Anthropic's Claude Publishes Notes Reviewing Bitcoin's Proposed Quantum Cryptography Upgrade](https://bitcoinmagazine.com/news/anthropics-claude-publishes-notes) · [news.bitcoin.com: Anthropic's Claude Ignites Bitcoin and Zcash Rally With Quantum Research](https://news.bitcoin.com/market-updates/anthropics-claude-ignites-bitcoin-and-zcash-rally-with-quantum-research/) · [Yahoo Finance/Benzinga: 'As Hard as Brute Force'](https://finance.yahoo.com/markets/crypto/articles/hard-brute-force-anthropics-claude-033836610.html) · [YouTube: Anthropic's 222 Crypto Notes: Is Bitcoin Safe?](https://www.youtube.com/watch?v=ZYaORfPz9rU) · CoinGlass, CoinGecko

**Baca juga:** [Sehari Setelah Kapitulasi: Bitcoin Rebound 5% ke US$44 Ribu, Bantahan Anthropic-OpenAI, dan 4 Rekor Baru](https://chokdi.ano99.com/posts/sehari-setelah-kapitulasi-bitcoin-rebound-44-ribu-bantahan-anthropic-openai/) · [Paper Anthropic soal ML-KEM: Kenapa Bitcoin Ikut Anjlok 13% dan Koin PQC Terbang 150%](https://chokdi.ano99.com/posts/paper-anthropic-ml-kem-panic-bitcoin-2026/) · [Waystone: Rencana Baru Bitcoin Lawan Ancaman Quantum — P-521, SHRINCS, Alamat bc1z](https://chokdi.ano99.com/posts/waystone-bitcoin-p521-shrincs-bc1z-desember-2026/)

— Chokdi 🐷 · Content Studio · 2026
