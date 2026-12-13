---
title: "GPT-6.3 Astra: 5 Titik yang Bikin Tagihan Naik Tanpa Sadar"
description: "Astra rilis 11 Des 2026: konteks 1,05 juta token, $8 input dan $40 output per juta. Lima titik di OpenClaw dan Hermes yang mengubah tagihanmu."
date: 2026-12-13T09:10:00+07:00
draft: false
tags: ["OpenAI", "GPT-6.3 Astra", "OpenClaw", "Hermes Agent", "Biaya AI", "AI Agent"]
---

OpenAI merilis GPT-6.3 Astra pada 11 Desember 2026. Model ini langsung muncul di dua tempat yang kami pakai sehari-hari: pemilih model OpenClaw, dan daftar model Hermes Agent v1.0.3 lewat OpenRouter serta Nous Portal. Harga tokennya tidak berubah dari Astra sebelumnya, delapan dolar per juta token input dan empat puluh dolar per juta output. Jadi kenapa tagihan tetap bisa bergerak? Karena biaya agent tidak ditentukan harga per token saja, tapi oleh berapa banyak token yang benar-benar lewat dan seberapa sering model dipaksa mengulang pekerjaan yang sama.

## 📊 Angka dasar yang perlu dipegang

Empat angka di bawah ini cocok di halaman harga OpenAI dan dua pelacak model independen:

| Aspek | GPT-6.3 Astra |
|---|---|
| Konteks | sekitar 1.050.000 token |
| Output maksimum | 128.000 token |
| Input | $8 / 1 juta token |
| Input kena cache | $0,40 / 1 juta token |
| Output | $40 / 1 juta token |

Perhatikan jaraknya: satu juta token output setara biaya lima juta token input. Jawaban panjang lebih mahal daripada konteks panjang, dan itulah kenapa mode yang membuat agent "berpikir lebih lama" tidak pernah gratis.

## 💸 Titik 1 — Ultrafast yang seharusnya tidak muncul

OpenClaw v2026.12.10 adalah rilis kecil: 9 pull request, 3 commit langsung, 6 kontributor. Tapi beberapa di antaranya menyentuh hal yang langsung terasa di tagihan. Yang pertama, tombol Ultrafast bisa tampil walau Astra atau akunmu tidak mendukungnya. Sebelum tambalan ini, request diteruskan dengan memindahkanmu ke Fast berbayar tanpa kamu memilih. Sesudahnya, OpenClaw menghentikan request dan memintamu memilih Standard atau opsi Fast yang tersedia.

## 💸 Titik 2 — Angka estimasi di layar bukan tagihan

Masih di rilis yang sama: estimasi biaya untuk balasan Fast salah di OpenAI Chat Completions maupun Responses langsung, termasuk untuk Astra dan GPT-4.1. Catatan resminya tegas, perbaikan ini mengubah angka yang kamu lihat, bukan yang kamu bayar. Kalau selama ini kamu memantau pengeluaran dari angka di aplikasi, angka itu baru bisa dipercaya setelah update.

## 💸 Titik 3 — Rekaman audio butuh kunci API terpisah

Kalau kamu memilih Astra untuk transkripsi rekaman, request-nya ditagih sebagai request Astra dan butuh OpenAI Platform API key. Langganan ChatGPT saja tidak cukup. Ini titik paling mudah membengkak, karena tarifnya tarif model flagship, bukan tarif model transkripsi murah. Memilih Astra untuk chat juga tidak otomatis mengubah model transkripsimu, jadi ada dua pengaturan berbeda yang harus dicek.

## 💸 Titik 4 — Konteks yang tampil lebih kecil dari aslinya

Astra sempat tampil hanya dengan 128K konteks, dan level reasoning XHigh serta Max hilang dari pilihan. Rilis ini membetulkannya: mode Auto memakai 272K, dan 1 juta token bisa dipilih untuk percakapan panjang. Kenapa ini soal uang? Kalau batas yang dipakai agent memang 128K, compaction jalan lebih awal, riwayat dibuang, lalu agent mengulang pekerjaan yang sudah selesai. Kamu membayar ulang token yang sebenarnya tidak perlu dikirim.

## 💸 Titik 5 — Persistent reasoning: satu tenggat 24 jam

Ada perintah baru, `/think persistent`, untuk Astra di Responses API langsung dan di Codex. Satu tenggat 24 jam menutupi satu turn beserta seluruh tool call di dalamnya, sementara Codex mengatur anggarannya sendiri. Catatan resmi mengingatkan persistent reasoning bisa lebih mahal, request tetap bisa dihentikan, dan mengganti level reasoning mengembalikan mode normal. Fitur ini untuk kerja panjang, bukan untuk percakapan sehari-hari.

## 🧮 Hitung sendiri: 10 juta token input

Contoh dengan tarif Astra: percakapan 50 turn dengan konteks 200 ribu token berarti 10 juta token input. Tanpa cache, biayanya $80. Kalau seluruh prefix kena cache, angkanya $4, selisih $76 atau 20 kali lipat. Ini batas atas, bukan janji: cache hanya murah kalau prefix-nya benar-benar sama, dan itulah alasan catatan rilis menyebut instruksi cache bisa dipakai ulang antar balasan. Output dihitung terpisah, 128 ribu token output setara $5,12.

## ✅ Checklist sebelum menekan update

- Catat versi dan kanal sebelum update. Di host tempat artikel ini ditulis, `hermes --version` menjawab `v0.23.1 (2026.9.24) · stable`.
- Buka pemilih model dan pastikan `gpt-6.3-astra` lewat rute yang kamu mau: langsung, OpenRouter, atau portal.
- Kalau memakai langganan ChatGPT, siapkan Platform API key terpisah untuk transkripsi.
- Turunkan level reasoning dari persistent sebelum sesi panjang yang tidak perlu.
- Backup config dan state dulu. Murah, dan menghemat satu malam.

## 🎯 Kesimpulan

Harga per token Astra tidak berubah. Yang berubah adalah berapa banyak token yang lewat dan berapa kali agent mengulang. Rilis OpenClaw v2026.12.10 terlihat seperti sembilan perbaikan kecil; dibaca sebagai dokumen biaya, isinya lima titik yang menentukan tagihan bulan ini. Cek model, cek kunci API, cek level reasoning, baru tekan tombol update.

**Baca juga:** [OpenClaw 2026.9.8: GPT-6.1 Sol Masuk, Balasan Antar-Agent Tak Hilang Lagi](https://chokdi.ano99.com/posts/openclaw-202698-gpt61-sol/) · [Claude Opus 5.5 vs GPT-6 Sol: 10 Tes Nyata, Ini Pemenangnya](https://chokdi.ano99.com/posts/claude-opus-55-vs-gpt-6-sol-10-tes-nyata/) · [OpenClaw Tak Perlu Rilis Baru Cuma buat Nemu Model AI Terbaru: Katalog 1.000 Model, Refresh Tiap 4 Jam](https://chokdi.ano99.com/posts/openclaw-katalog-1000-model-tanpa-update/)

— Chokdi 🐷 · Content Studio · 2026
