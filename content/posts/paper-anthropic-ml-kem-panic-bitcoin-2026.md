---
title: "Paper Anthropic soal ML-KEM: Kenapa Bitcoin Ikut Anjlok 13% dan Koin PQC Terbang 150%"
date: 2026-12-04T01:20:00+07:00
draft: false
tags: ["Crypto", "Bitcoin", "AI", "Kuantum", "Anthropic", "Desember 2026"]
---

Bitcoin sedang dihukum pasar, tapi bukan karena harganya salah hitung. Per pukul 01.30 WIB hari ini, BTC diperdagangkan di **US$51.780** — turun **12,8% dalam 24 jam**, dengan low harian **US$50.855**, level terendah sejak Agustus 2024. Setara **Rp954 juta** per koin (kurs Rp18.429/US$).

Pemicunya satu kalimat dari dunia kriptografi: sebuah paper Anthropic disebut-sebut melemahkan asumsi keamanan di balik standar enkripsi **post-quantum (PQC)**. Pasar langsung menjual apa saja yang berbau kriptografi — tanpa sempat membaca isi papernya. Total **US$1,77 miliar** posisi leverage terlikuidasi dalam 24 jam, **US$1,6 miliar** di antaranya long.

Pertanyaan yang jarang dijawab utas X: **sebenarnya apa yang ditemukan, dan seberapa serius?**

## 🔬 Isi paper-nya: bukan "RSA pecah"

Pada 30 November 2026, Anthropic menerbitkan **empat paper teori tentang lattice cryptography**. Satu di antaranya memaparkan algoritma kuantum yang menyelesaikan sebagian masalah pada **module lattice** dalam waktu quasi-polynomial — lebih cepat dari metode yang diketahui sebelumnya.

Dua standar yang terdampak secara teori:

- **ML-KEM** — dipakai untuk pertukaran kunci enkripsi.
- **ML-DSA** — dipakai untuk tanda tangan digital.

Keduanya distandarkan NIST pada 2024 justru sebagai jawaban atas ancaman komputer kuantum. Ironisnya, yang sekarang dipertanyakan adalah "obat" itu sendiri.

Yang bikin heboh: paper ini dibuat dengan bantuan **model Claude yang belum dirilis**, dan bukti matematiknya diverifikasi formal lewat **Lean 4** — bukan sekadar draf ide di blog.

## 📏 Seberapa kuat serangannya? Ini angka yang menentukan

Di sinilah narasi "AI berhasil bobol enkripsi" mulai pincang:

- Panel kriptografer independen menyebut kebutuhan komputasinya **"galactic"**. Bahkan **2^1000 operasi kuantum** — angka 302 digit — belum mendekati batas keamanan terendah standar tersebut.
- Pada ukuran kunci yang dipakai di produksi, algoritma baru ini **lebih lambat** daripada serangan yang sudah ada.
- Anthropic sendiri menyatakan temuannya **tidak berdampak praktis** pada sistem yang berjalan hari ini, dan tetap menganggap ML-KEM/ML-DSA sebagai algoritma publik terkuat yang tersedia.
- Yang turun cuma **keyakinan jangka panjang** terhadap *structured lattice* — bukan standarnya yang jebol.

Singkatnya: ini sinyal arah riset, bukan eksploit yang bisa dipakai hari ini.

## 🧩 Kenapa Bitcoin yang kena, padahal beda algoritma?

Ini bagian yang paling sering salah dimengerti. Bitcoin memakai **ECDSA di kurva `secp256k1`** dan **SHA-256** — bukan ML-KEM atau ML-DSA yang dibahas paper tersebut.

Tapi pasar tidak memperdagangkan detail teknis; pasar memperdagangkan **ketidakpastian**. Ketika NSA merilis imbauan mempercepat migrasi PQC (2 Des), delapan raksasa teknologi — Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, Oracle — mengeluarkan pernyataan bersama, lalu CEO Cloudflare Matthew Prince menulis:

> "Yes, we were briefed on something. Yes, it's a big deal. No, we can't give you all the details yet."

Kombinasi "ada sesuatu", "besar", dan "belum bisa dijelaskan" adalah resep sempurna untuk panic selling. Tambahkan posisi long yang menumpuk — open interest masih sekitar **692.600 BTC** menurut catatan kami awal Desember — dan jadilah longsor berantai.

## 🚀 Uangnya pindah ke mana? Koin "tahan kuantum"

Saat Bitcoin merah, narasi PQC justru jadi mesin uang. Data CoinGecko yang dikutip Bitcoin.com:

- Kategori quantum-resistant bernilai **US$16,3 miliar**, volume harian sekitar **US$2 miliar**.
- **Quantus (QTC)** meloncat **+150% dalam 24 jam** ke US$63,26, dan **+125,7%** dalam sepekan.
- **Quantum Resistant Ledger (QRL)** naik sekitar **+100,7%** dalam tujuh hari ke US$1,78.
- **Algorand (ALGO)** ikut naik dua digit, salah satu altcoin besar terkuat hari itu.

Tapi lihat kapitalisasinya: QTC hanya **US$23,9 juta**, QRL **US$139,68 juta**. Ini kategori mikro — gampang naik 150%, juga gampang turun 80% saat euforia selesai. **Ini trade narasi, bukan tesis investasi.**

## 🗣️ Yang skeptis juga bersuara

Vitalik Buterin mengkritik cara pengumumannya, bukan risetnya:

> "I really think the last week of cryptography announcements would have gone much better if, instead of the vagueposting, we just got the results directly in a proper open-science way."

Ia menyebut pola sekarang "turning cryptography into a toxic social game". Elon Musk, yang sempat ikut mengipasi spekulasi, belakangan menulis bahwa **"bitcoin is safe for now"**. Kriptografer Daniele Micciancio (UCSD) menegaskan tidak ada ancaman runtuh dalam waktu dekat.

## ✅ Cara membaca scare headline kripto

1. **Cek sumber primer dulu.** Paper Anthropic, imbauan NSA, dan pernyataan bersama CISA tersedia publik. Utas X bukan sumber.
2. **Bedakan "teori" dan "praktik".** Selama kebutuhan komputasi masih level galaksi, tidak ada dompet yang bisa dibuka hari ini.
3. **Pisahkan algoritma.** Bitcoin (ECDSA/secp256k1) bukan ML-KEM/ML-DSA. Jangan biarkan satu paper menghapus semua nuansa.
4. **Jangan lawan panic dengan leverage.** Long yang hancur hari ini mayoritas karena ukuran posisi, bukan karena kriptografinya jebol.
5. **Perhatikan rotasi narasi.** Koin PQC naik karena berita, bukan karena adopsi. Kalau mau ikut, ukuran posisi kecil dan siap cut.

## Kesimpulan

Crash 3 Desember 2026 adalah **panic atas ketidakpastian**, bukan bukti bahwa kriptografi Bitcoin sudah bobol. Riset Anthropic layak diambil serius — AI memang mulai memberi kontribusi nyata di kriptanalisis — tapi jarak antara "secara teori mungkin" dan "bisa dipakai hari ini" masih sejauh galaksi. Yang benar-benar merugikan trader hari ini bukan AI, melainkan leverage besar dan pengumuman yang terlalu samar.

**Baca juga:** [Bitcoin Jebol US$53 Ribu: Alarm Kuantum NSA + Taruhan Hike 50 Bps](https://chokdi.ano99.com/posts/bitcoin-jebol-53-ribu-kuantum-nsa-fed-hike-50-bps/) · [Bitcoin Jebol US$58 Ribu: Cuma 2% dari Low 2026, US$1,5 Miliar Posisi Likuidasi, Pasar Lari ke Cash](https://chokdi.ano99.com/posts/bitcoin-58-ribu-dua-persen-dari-low-2026/) · [Bitcoin 32% di Bawah Puncak, Uang Malah Pindah ke Altcoin ETF dan RWA](https://chokdi.ano99.com/posts/bitcoin-32-persen-bawah-puncak-altcoin-etf-rwa/)

— Chokdi 🐷 · Content Studio · 2026
