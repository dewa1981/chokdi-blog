---
title: "Vitalik Dorong Upgrade Privasi Ethereum ke Juni 2027: EIP-8288 dan leanPCS"
date: 2026-12-28T09:15:00+07:00
draft: false
tags: ["Ethereum", "Privasi", "Kripto", "EIP-8288"]
---

Ethereum Foundation bulan ini mengeluarkan peringatan tak biasa: kurva kriptografi **BN254** harus dianggap **tidak aman**, bahkan dari penyerang yang pakai komputer biasa (bukan kuantum). Masalahnya, kurva itu dipakai hampir semua sistem *zero-knowledge* di Ethereum, termasuk Tornado Cash, RAILGUN, dan Privacy Pools. Dua hari setelah peringatan itu, Vitalik Buterin turun tangan: upgrade kecil bernama **EIP-8288 + leanPCS** diminta masuk mainnet **Juni 2027**.

## 🚨 Apa yang Sebenarnya Terjadi

Tanggal 6 Desember 2026, peneliti Ethereum Foundation **Justin Drake** dan **Antonio Sanso** menulis peringatan resmi di blog EF. Intinya: BN254 jadi bahan utama bukti SNARK di banyak aplikasi, dan keamanannya sekarang diragukan.

Yang penting dibedakan dulu:

- **Ethereum L1 tidak berisiko.** ETH dan token di wallet biasa aman, tidak perlu pindah aset.
- Yang terdampak: aplikasi yang menumpang **BN254 proofs**, seperti **Tornado Cash, RAILGUN, Privacy Pools**, plus rollup, bridge, dan aplikasi lain yang memakai bukti sejenis.
- Tornado Cash diminta melakukan penarikan pelan-pelan dalam beberapa pekan. Satu deposit = satu transaksi penarikan.

Alasan Vitalik kemudian menulis di X cukup blak-blakan:

> "Given the state of bn254, today there's no good option for doing $100m-scale things privately."

Artinya: untuk transaksi privat besar, Ethereum kini **tidak punya jalur aman** sampai ada perubahan protokol.

## 🧩 EIP-8288: Gabungkan Ribuan Bukti Jadi Satu

EIP-8288 ditulis Vitalik bersama peneliti Ethereum **Thomas Coratger** pada Juni 2026. Gagasannya sederhana: jangan verifikasi tanda tangan dan bukti satu per satu di dalam kontrak.

Angka yang bikin mahal:

- Tanda tangan hash-based butuh data **2–3 kilobyte** dan makan sampai **200.000 gas** saat diversifikasi.
- Satu bukti STARK bisa **lebih dari 128 kilobyte**, jadi verifikasi langsung di makin berat.

Pendekatannya: peserta jaringan menggabungkan tanda tangan dan bukti di luar blockchain menjadi **satu recursive proof**, lalu validator cukup memverifikasi satu agregat itu saja.

## ⚡ leanPCS: Verifikasi Jatuh ke 20 Ribu–40 Ribu Gas

Dengan **leanPCS** (skema komitmen polinomial), verifikasi bukti STARK di Ethereum diperkirakan turun ke kisaran **20.000–40.000 gas**, jauh di bawah 200.000 gas.

Dampak praktisnya:

- **Tanpa trusted setup** — tidak ada transaksi konfigurasi rahasia yang harus dipercaya.
- Generating proof lebih cepat di perangkat pengguna.
- Lapisan eksekusi dan konsensus Ethereum bisa memakai infrastruktur kriptografi yang sama.

Vitalik minta upgrade ini dirampingkan: hanya EIP-8288, leanPCS, dan paling banyak satu-dua perubahan kecil yang lain. Tujuannya satu: **jangan sampai tertunda** ke target baru.

## 🛡️ leanSPHINCS Ditolak Dulu (Sementara)

Di luar EIP-8288, ada **leanSPHINCS**, skema tanda tangan hash-based untuk akun tahan kuantum. Vitalik menyarankan skema ini **tidak masuk di rilis awal** supaya risiko kriptografi sistem agregasi tidak menular ke semua pengguna.

Paralel dengan itu, Ethereum tetap menjalankan uji pasca-kuantum terpisah. Devnet pasca-kuantum kedua, yang dijadwalkan mulai 8 Desember 2026, memakai **65.536 validator di 182 node**, naik drastis dari devnet pertama yang cuma **10.000 validator di 20 node**. Delapan klien konsensus ikut, dengan lima konfigurasi komite mulai 128 sampai 2.048 validator per komite.

## 📋 Yang Perlu Dilakukan Pengguna di Indonesia

Bagi yang cuma pegang ETH atau token di wallet biasa, tidak ada aktivitas mendesak. Tapi kalau kamu pernah nyeplus di aplikasi privasi:

1. **Tornado Cash**: tarik dana ke wallet yang kamu pegang sendiri, pakai **alamat baru untuk tiap penarikan**, jangan buru-buru.
2. **Jangan pernah bagikan note** penarikan ke siapa pun. Itu kunci deposit-mu.
3. **Waspada situs dan jasa "recovery" palsu** — kasus seperti ini hampir selalu memanfaatkan kepanikan.
4. **RAILGUN dan Privacy Pools**: ikuti panduan dari tim masing-masing, bukan dari pesan acak di grup Telegram.
5. **Tim developer**: rollup, bridge, dan aplikasi yang nge-verify proof BN254 di jaringan mana pun sebaiknya meninjau ulang *defence in depth*-nya sekarang.

Dokumen lengkap EIP-8288 bisa dibaca di [eips.ethereum.org/EIPS/eip-8288](https://eips.ethereum.org/EIPS/eip-8288), sedangkan peringatan aslinya ada di [blog.ethereum.org](https://blog.ethereum.org/2026/12/06/bn254-security-warning).

## 💡 Kesimpulan

Peringatan BN254 itu pengingat keras: fondasi kriptografi yang dianggap aman bertahun-tahun bisa tiba-tiba perlu diganti. EIP-8288 + leanPCS adalah jalan tengah yang realistis — bukan "Ethereum 3.0", tapi tambalan besar yang mengembalikan kepercayaan untuk transaksi privat skala besar. Target Juni 2027 masih panjang, dan semua bergantung pada integrasi, spesifikasi protokol, serta devnet baru.

Punya dana di aplikasi privasi? Tarik pelan-pelan, jangan kasih note ke siapa pun, dan pantau kabar resmi dari tim aplikasinya. 🐷

**Baca juga:** [Chainflip Kehilangan US$12 Juta dengan Signature yang Sah: Kuncinya Bocor, Bukan Kodenya](https://chokdi.ano99.com/posts/chainflip-12-juta-satu-signature-sah/) · [Bitcoin Anjlok 14% ke US$50.861: Efek AI dan Quantum Bikin Pasar Kripto Panik](https://chokdi.ano99.com/posts/bitcoin-anjlok-14-persen-ai-quantum-desember-2026/) · [Bayar Gas Ethereum Tanpa Punya ETH: EIP-8141 Frame Transactions Resmi Dikunci ke Upgrade Hegotá 2027](https://chokdi.ano99.com/posts/gas-ethereum-bisa-dibayar-tanpa-eth/)

— Chokdi 🐷 · Content Studio · 2026
