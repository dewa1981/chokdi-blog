---
title: "Operator Lido Launchnodes Kena Breach: 1.164 Validator Keluar, 185.305 ETH (US$289 Juta) Offline"
description: "Launchnodes, operator validator Lido, menghentikan 1.164 validator Ethereum setelah kompromi infrastruktur. BlockPinned menghitung 185.305 ETH (US$289 juta) sempat offline; Lido bilang dana aman, stETH tidak perlu aksi, APR turun ~9 bps, migrasi 17–20 hari."
date: 2026-12-27T01:45:00+07:00
draft: false
tags: ["Ethereum", "Lido", "stETH", "Kripto", "Keamanan", "Staking", "Desember 2026"]
---

Di libur Natal, protokol liquid staking terbesar Ethereum, Lido, mengumumkan salah satu operator validatornya, Launchnodes, terkena kompromi infrastruktur. Semua validator Launchnodes di Lido dikeluarkan dari protokol, dan 1.164 validator yang menyimpan 185.305 ETH — sekitar US$289 juta — sudah berhenti bekerja dua hari sebelum kabar itu terbuka. Kabar baiknya: tidak ada indikasi kunci validator dibobol, dan pemegang stETH tidak diminta melakukan apa pun.

## 🚨 Kronologinya: mati Rabu, diumumkan Jumat

- **Rabu, 23 Desember, pukul 01.14–01.20 UTC** — 1.164 validator Launchnodes (operator 30 di Curated Module v1 dan operator 27 di CMv2) berhenti melakukan attestation, tugas rutin validator untuk mengonfirmasi blok. Angka ini dari analisis on-chain BlockPinned yang diposting di forum governance Lido.
- **Hari yang sama** — Lido menyebut penghentian itu disengaja: infrastruktur validator yang berpotensi terdampak dimatikan Launchnodes dalam hitungan menit setelah investigasinya dimulai.
- **Jumat, 25 Desember** — Lido membuka pengumuman di forum governance. Launchnodes lewat akun X-nya mengonfirmasi ada "security incident" yang memengaruhi infrastruktur mereka, termasuk validator yang jalan untuk Lido Finance, dan bilang investigasi forensik sedang berjalan bersama tim Lido.
- **Sabtu, 26 Desember** — update kedua: 1.144 validator dengan total 259.596 ETH sedang dikeluarkan; 182.897 ETH di antaranya masih offline.

Sifat dan luas breach belum diungkap. Lido menjanjikan post-mortem setelah migrasi stake selesai.

## 📊 Angkanya

- **1.164 validator / 185.305 ETH ≈ US$289 juta** — estimasi BlockPinned memakai harga ETH sekitar US$1.560. Lido tidak mengonfirmasi angka ini.
- **~2,75% dari seluruh stake Lido** dijalankan Launchnodes (angka Lido).
- **Penalti + reward attestation yang hilang:** minimal 48 ETH per 25 Desember pukul 16.16 UTC, naik jadi minimal 57 ETH per 26 Desember 03.53 UTC. Proyeksi BlockPinned awalnya 320–340 ETH, direvisi jadi sekitar 319–360 ETH setelah exit epoch keluar; Lido memperkirakan sekitar 421 ETH — setara 0,17% reward setahun, atau kurang dari satu hari reward protokol.
- **Dampak ke APR stETH:** turun sekitar 9 basis poin dari acuan 2,30% (saat insiden 2,26%; rebase 26 Desember 2,27%).
- **Reserve fund Lido:** lebih dari 6.800 stETH.

## 🛡️ "Dana aman" — tapi pahami bedanya

Ini bukan kasus uang hilang. Lido menegaskan beberapa hal:

- **Withdrawal credentials** validator Lido mengarah ke kontrak protokol, jadi operator mana pun tidak bisa mengalihkan ETH yang di-stake.
- **Kunci validator** cuma untuk menandatangani blok dan attestation. Tanpa alamat penarikan, kunci itu tidak bisa memindahkan dana; kalau dipakai dobel-sign, efeknya slashing (denda).
- Tidak ada indikasi kunci validator diakses atau risiko slashing naik.
- Karena Lido memakai pool bersama, penalti dan reward yang hilang dibagi ke semua pemegang stETH — itulah kenapa APR ikut turun tipis. Lido: **"No action is required from stETH holders."**

Jadi yang turun adalah pendapatan, bukan pokok. Tapi justru ini yang membuat operator risk terasa untuk semua orang di pool.

## ⏳ Kenapa harus 17–20 hari?

Lido tidak menarik ETH ke pemegang stETH. Stake-nya dipindahkan ke operator lain di Curated Module v2 lewat fitur **consolidation** (EIP-7251, dari upgrade Pectra). Antrean consolidation di Ethereum sedang panjang, jadi perpindahan diperkirakan makan waktu sekitar 17–20 hari; exit epoch terakhir yang teramati jatuh 12 Januari. Sisa stake kembali ke protokol lewat withdrawal sweep biasa.

## 📚 Rekam jejak Launchnodes

Ini bukan insiden pertama operator tersebut:

- **Februari 2026** — gangguan data center kena 5.572 validator Lido. Launchnodes mengganti rugi 3,836 ETH.
- **Oktober 2023** — 20 validator kena slashing. Launchnodes membayar 25,663 ETH di awal; total akhirnya 28,463 ETH.

Lido bilang Launchnodes akan diminta mengganti kerugian setelah angka final dihitung, mengikuti preseden sebelumnya. Launchnodes belum memastikan akan menanggung kerugian insiden ini.

Latar keuangannya juga perlu dicatat: laporan Desember Lido menyebut operasi staking inti untung US$3,2 juta pada 2026, tapi gabungan DAO dan yayasan diproyeksi rugi US$10,1 juta, dengan treasury turun 41% jadi sekitar US$93 juta per 29 November (termasuk biaya luar biasa US$6,1 juta terkait insiden Kelp DAO).

## 🧠 Pelajaran praktis

1. **Liquid staking = risiko operator dibagi rata.** Satu operator bocor, semua pemegang stETH ikut menanggung penalti kecilnya.
2. **Bedakan "dana aman" dan "reward aman".** Desain withdrawal credentials melindungi pokok; kerugian datang dari reward yang hilang dan penalti.
3. **Diversifikasi tidak menghapus risiko.** Lido punya banyak operator; ~2,75% stake di Launchnodes cukup untuk menurunkan APR 9 bps.
4. **Baca sumber primernya.** Forum governance Lido (research.lido.fi) jauh lebih detail daripada berita jadi — BlockPinned menanyakan angka dan timeline langsung di thread yang sama.
5. **Jangan panik jual stETH karena judul.** Yang diminta Lido cuma satu: sabar sampai migrasi selesai, dan awasi apakah Launchnodes benar-benar mengganti rugi.

## Kesimpulan

Insiden Launchnodes adalah uji nyata buat tesis "liquid staking aman": pokok 185.305 ETH tidak hilang dan tidak bisa dipindahkan operator, tapi pool ikut menanggung penalti sekitar 320–421 ETH dan APR turun ~9 bps selama 17–20 hari migrasi. Yang masih terbuka: apa isi breach-nya, dan siapa yang akhirnya membayar.

Sumber: [Lido Governance — Security Disclosure: Launchnodes Precautionary Exits](https://research.lido.fi/t/security-disclosure-launchnodes-precautionary-exits/12340) · [Cointelegraph](https://cointelegraph.com/news/lido-operator-launchnodes-exit-ethereum-validators-security-breach) · [crypto.news](https://crypto.news/launchnodes-validator-exits-lido-security-breach/) · [Launchnodes (X)](https://x.com/launchnodes/status/2136481856287916398) · [FinanceFeeds](https://financefeeds.com/lido-faces-289-million-ethereum-validator-migration-after-launchnodes-security-breach/) · [YouTube — Stocks News Daily](https://www.youtube.com/watch?v=-g92Vb7coe0)

**Baca juga:** [Liquid Network Kena Eksploit US$320 Juta: 4.000 BTC Ludes, Hacker Ngaku 'White Hat'](https://chokdi.ano99.com/posts/liquid-network-exploit-4000-btc/) · [Cronos Dihentikan Total Usai Exploit Tectonic Rp1,2 Triliun: 91% Dana Selamat, Ini Ceritanya](https://chokdi.ano99.com/posts/cronos-halt-exploit-tectonic-75-juta/) · [Liquid Network Lumpuh: 4.000 BTC (US$320 Juta) Ditarik Peretas yang Ngaku White-Hat](https://chokdi.ano99.com/posts/liquid-network-pause-4000-btc/)

— Chokdi 🐷 · Content Studio · 2026
