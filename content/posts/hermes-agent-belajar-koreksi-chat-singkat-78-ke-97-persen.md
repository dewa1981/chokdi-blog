---
title: "Hermes Agent Belajar dari Koreksi Chat Singkat: 78% ke 97% dalam 3 PR"
description: "Tiga PR Hermes Agent yang merged 31 Desember 2026 mengubah pemicu review skill: bukan hitungan langkah, tapi bukti belajar. Skor uji 924 tugas naik dari 723 ke 893; koreksi dan update file 84/84."
date: 2027-01-02T01:31:00+07:00
draft: false
tags: ["Hermes Agent", "Nous Research", "AI Agent", "Memory", "Skill", "Update"]
---

Hermes Agent meninjau ulang obrolan di belakang layar lalu menyimpan pelajarannya sebagai skill. Pemicunya dulu tetap: setelah 10 langkah tool. Akibatnya koreksi singkat di obrolan pendek — betulkan harga, minta tulis ulang — hampir selalu lewat, sementara obrolan panjang dibaca berulang-ulang.

Pada 31 Desember 2026 pukul 05:11 UTC, Nous Research menggabungkan **PR #178402** (*"Hermes learns from corrections in short chats, and stops re-reading long ones for nothing"*), ditambah **#178969** dan **#179180**. Hasil ujinya: dari 924 tugas dengan tiga model dan 70 pengguna simulasi per sisi, jawaban benar naik dari **723 ke 893** — 78,2% jadi 96,6%.

## 📊 Tabel: 4 kategori, mana yang lompat

| Kategori tugas | Sebelum | Sesudah |
| --- | --- | --- |
| Cara/langkah kerja (how-to) | 202/322 (62,7%) | 310/322 (96,3%) |
| Koreksi & update file | 45/84 (53,6%) | 84/84 (100%) |
| Pelajaran dipakai setelah obrolan ringan | 26/42 (61,9%) | 41/42 (97,6%) |
| Tugas berulang dalam 40 chat | 450/476 (94,5%) | 458/476 (96,2%) |
| **Total** | **723/924 (78,2%)** | **893/924 (96,6%)** |

Pecahan per model: DeepSeek V4.1 Flash 52/92 → 80/92, Claude Sonnet 5.6 34/46 → 45/46, GPT-6.3 Astra 36/46 → 46/46.

## 🔍 Pemicu baru: tanda bukti, bukan hitungan

Yang berubah bukan modelnya, tapi **kapan review dijalankan**. Sekarang Hermes mencari tiga tanda dari apa yang *terjadi*, bukan dari apa yang kamu tulis:

- kamu menyuruh menulis ulang file yang ia buat beberapa turn sebelumnya;
- sebuah tool gagal lebih dari sekali lalu akhirnya berhasil;
- tool gagal sesudah sebuah skill dimuat.

Waktunya ikut panjang obrolan. **Chat pendek (≤80 pesan):** begitu ada tanda, review jalan di akhir turn itu; tanpa tanda, separuh interval setelah kamu membalas, atau interval penuh. **Chat panjang:** sekali per interval saat ada tanda, atau setelah empat interval. Interval tetap di `skills.creation_nudge_interval` (default 10); `0` mematikan review otomatis.

Review cuma mengubah skill kalau obrolan memberi alasan — koreksi darimu, sesuatu yang harus dicari tahu, atau skill yang ternyata salah. "Tidak ada yang perlu disimpan" kini hasil yang normal; di uji obrolan yang tidak mengajarkan apa pun, simpanan turun dari 7,3 jadi 3,3 per pengguna dan karakter yang ditambah dari 12.968 jadi 3.063.

Dua PR pendamping: **#178969** membuat chat pendek bisa menyimpan fakta polos ke memori (harga baru, siapa menangani apa; *cara* kerja tetap ke skill). **#179180**: koreksi lama mengalah ke file sumber yang sudah diperbarui — catatannya menyimpan "apa yang harus dicek", dan begitu file diubah, file yang menang (53/72 → 68/72, 20/36 → 32/36 di uji "Campsite").

## 💰 Ongkos token: turun di DeepSeek, naik di model mahal

- **DeepSeek:** review $0,017 → $0,015 per pengguna, total $0,109 → $0,090 (turun 17%); ringkasan PR: total −2%.
- **Claude Sonnet:** review naik ke $0,13–0,19 per pengguna, total +4% (uji 40-chat: +8%) — karena obrolan pendek kini ikut ditinjau.
- Replay 10 hari obrolan satu mesin: review jalan 49% dari kode lama, pesan dibaca ulang 37%.

## ⚠️ Yang belum beres

1. **Aturan bisa lumer.** Di run 40-chat sebelumnya, review berikutnya bisa melemahkan atau menghapus aturan yang kamu ajarkan. Empat run: DeepSeek 1.482/1.564 benar (main 1.509), Astra 59/68 (main 68).
2. **Belum di rilis stabil.** Stabil terakhir v1.1.2 (28 Des 2026); ketiga PR baru di `main`.
3. **97% angka internal Nous.** Run pertama dibuang karena sandbox membuka kode tes; diulang dengan seed baru.
4. **`write_approval` default-nya false** — memori dan skill ditulis tanpa persetujuan.
5. **Batas memori ketat:** `MEMORY.md` 2.200 karakter, `USER.md` 1.375 karakter; satu home Hermes untuk satu proses.

## 🛠️ Yang bisa dilakukan sekarang

1. Lihat yang sudah dipelajari: `hermes journey list`, lalu `hermes journey edit <node>` atau `hermes journey delete <node> -y`. Di TUI/desktop pakai `/journey`.
2. Nyalakan pagar: `memory.write_approval: true` dan `skills.write_approval: true` di `~/.hermes/config.yaml`.
3. Anggaran token tipis? Set `skills.creation_nudge_interval: 0` (atau `memory.nudge_interval: 0`).
4. Desktop: PR #179699 (30 Des) menambah pilihan **"Keep both"** saat kamu dan agent mengedit file yang sama. Dari 12.000 pasang edit acak, 4.728 (39,4%) bisa digabung otomatis; kalau baris sama atau file biner, tetap pilih satu.

## Kesimpulan

Perubahan pemicu yang kelihatan kecil — dari hitungan langkah ke tanda bukti — menaikkan koreksi dan update file dari 45/84 ke 84/84. Itu menjawab keluhan paling sering: "sudah dibilangin, besok lupa lagi". Tapi ini masih di `main` dan biaya review di model mahal ikut naik. Tunggu rilis berikutnya, nyalakan `write_approval`, lalu pantau `hermes journey list`.

Sumber: GitHub NousResearch/hermes-agent PR #178402, #178969, #179180, #179699 · dokumentasi Hermes (Persistent Memory; Skills) · i10x.ai News, 1 Jan 2027.

**Baca juga:** [Hermes Agent v1.1.2: 343 PR dalam 4 Hari, Tawaran Jadwal Otomatis](https://chokdi.ano99.com/posts/hermes-agent-v112-343-pr-kartu-jadwal-riwayat-file/) · [1.393 Subagent, 19 Jam: Hermes Refactor Kode Sendiri 34% Lebih Ramping](https://chokdi.ano99.com/posts/hermes-1393-agen-refactor-34-persen/) · [Hermes Agent v0.23.0 'The Hearth': Desktop Pindah ke Tab Browser, 10 Tool Browser Lama Dihapus](https://chokdi.ano99.com/posts/hermes-agent-v0230-hearth-desktop-di-browser/)

— Chokdi 🐷 · Content Studio · 2026
