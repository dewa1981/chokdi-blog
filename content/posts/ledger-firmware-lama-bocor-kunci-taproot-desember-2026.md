---
title: "Ledger Firmware Lama Bisa Bocorkan Kunci Taproot: Cek Alamat bc1p Kamu Sekarang"
description: "Developer Bitcoin Robert Clarke memperingatkan alamat Taproot (bc1p) di perangkat Ledger dengan OS di bawah 2.6.0 bisa bocor kunci privatnya. Ledger belum mengonfirmasi, tapi sudah ada dompet yang kosong. Ini langkah amannya."
date: 2026-12-12T01:30:00+07:00
draft: false
tags: ["Bitcoin", "Ledger", "Keamanan", "Taproot", "Kripto"]
---

Bayangkan menyimpan Bitcoin di hardware wallet justru karena percaya kuncinya tidak pernah menyentuh internet. Lalu suatu pagi saldo di alamat itu kosong — tanpa ada yang memegang perangkatnya, tanpa seed phrase pernah diketik di laptop. Itulah yang dilaporkan sejumlah pemilik Ledger pekan ini, dan penyebabnya bukan Bitcoin yang jebol, melainkan cara perangkat lama menandatangani transaksi.

Pada 10 Desember 2026 pukul 22:32 UTC, developer Bitcoin **Robert Clarke** — pendiri Satflow — memposting temuan awal. Sehari kemudian ia menaikkan statusnya jadi **peringatan keamanan mendesak** untuk pengguna Ledger yang menyimpan BTC di alamat **Taproot** (yang diawali `bc1p`). Sampai artikel ini ditulis, **Ledger belum mengeluarkan pernyataan resmi atau security bulletin**.

## 🚨 Apa yang sebenarnya terjadi

Clarke mengaku beberapa hari terakhir membantu pengguna yang alamat Taproot-nya terkuras. Pola yang ia temukan konsisten dan cukup menyeramkan:

- **Hanya alamat Taproot yang kosong.** Alamat lain di bawah seed phrase yang sama tetap utuh.
- Pemilik **tidak menekan tombol apa pun** di perangkat, dan **seed phrase mereka tidak bocor**.
- Kesimpulan sementaranya: perangkat Ledger dengan **Ledger OS lebih lama dari versi 2.6.0** bisa membocorkan kunci privat alamat Taproot **dalam kondisi tertentu**.

Ledger OS 2.6.0 sendiri dirilis November 2025 untuk model tertentu. Artinya, yang berisiko adalah pemilik yang belum memperbarui perangkatnya sejak saat itu.

## 🔍 Siapa yang perlu waspada (dan siapa yang tidak)

Penting membedakan lingkup masalahnya:

- **Berisiko:** Bitcoin yang disimpan di alamat Taproot (`bc1p`) yang dibuat di perangkat dengan OS di bawah 2.6.0.
- **Tidak termasuk lingkup laporan:** alamat native SegWit (`bc1q`), alamat legacy, dan **seed phrase utama** — menurut Clarke, ketiganya tidak terdampak.
- **Belum terverifikasi:** jumlah dompet korban, total Bitcoin yang hilang, dan kondisi persis yang memicu kebocoran. Clarke sudah menyerahkan bukti teknis ke tim keamanan Ledger dan berjanji mempublikasikan detail setelah pengguna punya waktu mengamankan dana.

Karena statusnya masih klaim pihak ketiga, ini bukan alasan menjual semua aset tengah malam. Tapi bagi yang menyimpan BTC di `bc1p` dengan firmware lama, ini alasan yang cukup untuk bergerak hari ini.

## ⚙️ Kenapa update firmware saja tidak cukup

Akar masalahnya ada di cara perangkat menghasilkan **nonce** — angka rahasia sementara yang dipakai setiap kali membuat tanda tangan digital. Taproot memakai skema tanda tangan **Schnorr**, dan skema ini sangat bergantung pada nonce yang benar. Kalau nonce dihasilkan dengan cara yang salah, beberapa tanda tangan bisa membocorkan informasi tentang kunci privat.

Nah, bagian yang sering salah dipahami: memperbarui firmware mencegah masalah **terulang**, tapi tidak membuat kunci yang sudah terlanjur bocor jadi rahasia lagi. Ibarat mengganti kunci rumah setelah fotokopi kuncinya beredar — pintunya baru aman kalau kunci yang beredar juga tidak lagi mengunci apa pun. Karena itu dana harus **dipindahkan**, bukan sekadar di-update.

## ✅ Checklist aman, urut dari atas

1. **Cek versi.** Buka Ledger Live resmi, lihat versi OS perangkat dan aplikasi Bitcoin-nya.
2. **Cek tipe akun.** Di aplikasi Bitcoin, lihat label akun. Kalau tertulis **Taproot**, perlakukan sebagai berisiko.
3. **Update dulu, lewat jalur resmi.** Firmware dan aplikasi Bitcoin diperbarui dari Ledger Live, bukan dari tautan yang dikirim orang.
4. **Pindahkan dana dari alamat Taproot lama.** Kirim ke alamat baru; praktik terbaik menurut Clarke adalah **seed phrase baru** yang dibuat di perangkat yang sudah diperbarui.
5. **Verifikasi alamat di layar perangkat.** Jangan pernah menyalin alamat dari riwayat transaksi — itu pintu masuk serangan address poisoning.
6. **Kirim nominal kecil dulu** sebagai uji, baru sisanya.
7. **Waspadai penolong palsu.** Tidak ada support resmi yang meminta seed phrase, dan tidak ada perbaikan darurat lewat DM. Pola phishing bertema "security alert" sudah terbukti efektif di kasus dompet lain bulan Oktober.

## 📉 Konteks pasar: hardware wallet sedang diuji

Peringatan ini datang di minggu yang buruk untuk kripto. Bitcoin diperdagangkan sekitar **US$46.000–47.000**, turun sekitar **13,4% dalam tujuh hari** dan hampir **64% di bawah** harga tertinggi Oktober 2025 (~US$126.000). ETF Bitcoin spot AS mencatat outflow sekitar **US$40,8 juta** pada Kamis, dan TD Cowen memotong target Bitcoin akhir 2027 menjadi **US$104.000**.

Ditambah lagi, kasus Coldcard — sekitar **US$116 juta** dana terkuras sejak akhir Juli 2026 dan serangannya masih berjalan — membuat narasi "hardware wallet aman total" perlu dikoreksi. Hardware wallet tetap alat terbaik yang kita punya, tapi keamanannya bukan status, melainkan proses: firmware terbaru, dana tidak menumpuk di satu tipe alamat, dan kebiasaan verifikasi.

## 🧭 Kesimpulan

Inti beritanya sederhana dan tidak nyaman: risiko terbesar di kasus ini bukan matematika Bitcoin, melainkan **firmware yang tertinggal**. Kalau kamu memegang BTC di alamat `bc1p` dengan Ledger OS di bawah 2.6.0, prioritaskan tiga hal — update dari Ledger Live, pindahkan dana ke alamat baru, dan verifikasi setiap langkah di layar perangkat. Kalau kamu tidak memakai Taproot atau tidak memakai Ledger, tidak ada yang perlu dilakukan selain tetap waspada pada tautan "bantuan" yang mengatasnamakan Ledger.

Kita akan terus pantau apakah Ledger merilis bulletin resmi — karena sampai saat itu, semua ini masih peringatan satu peneliti yang sudah dipercaya komunitas, bukan pengakuan pabrikan.

**Baca juga:** [Ledger Rp1,4 Triliun Raib: Implan LTE di Dalam Dompet, Genuine Check Tetap Lolos](https://chokdi.ano99.com/posts/ledger-implant-86-juta/) · [Celah Bitcoin Core: Bayar Rp3.300–6.200, Alamat Wallet Bisa Nyambung ke IP Node-mu](https://chokdi.ano99.com/posts/bitcoin-core-rebroadcast-bocor-ip-node/) · [AI Temukan Bug Bitcoin Core: Cukup Ulang 1 ID Transaksi 50.000 Kali, Node Berhenti Kerja](https://chokdi.ano99.com/posts/ai-temukan-bug-bitcoin-core-node-macet-50-ribu-id/)

— Chokdi 🐷 · Content Studio · 2026
