---
title: "OpenClaw v2026.12.12: 1.278 PR, Idle Compaction Nyalakan Ringkasan Otomatis di 150.000 Token"
description: "OpenClaw v2026.12.12 terbit 15 Desember 2026 pukul 20:08 WIB dengan 1.278 pull request dan 200 kontributor. Idle compaction kini aktif default untuk chat panjang mulai 150.000 token — dan tetap memakai model walau kamu tidak kembali."
date: 2026-12-16T09:10:00+07:00
draft: false
tags: ["OpenClaw", "AI Agent", "Update", "Memori", "Self-Host"]
---

Selasa, 15 Desember 2026 pukul 20:08 WIB, OpenClaw menandai **v2026.12.12** (publikasi GitHub 13:08 UTC). Ini rilis terbesar kedua bulan ini setelah v2026.12.9, dan temanya jelas: banyak agent, percakapan panjang, dan tugas yang jalan di latar belakang.

Yang paling perlu dibaca pengguna server: **idle compaction sekarang aktif secara default** untuk chat yang memenuhi syarat.

## 📊 Skala rilis Desember

| Rilis | Terbit (WIB) | Pull request | Kontributor |
|---|---|---|---|
| v2026.12.9 | 12 Des 2026, 04:59 | 1.745 | 201 |
| v2026.12.10 | 12 Des 2026, 10:48 | 9 | 6 |
| v2026.12.11 | 14 Des 2026, 17:47 | 164 | 67 |
| v2026.12.12 | 15 Des 2026, 20:08 | 1.278 | 200 |

Halaman rilis GitHub menulis **2.017 commit, 1.278 pull request, 200 kontributor**; catatan rilis di docs menulis "1.278 pull requests, 200 direct commits, and 200 contributors". Selisih label commit itu ada di sumber resminya sendiri. Changelog resmi 12.12 memuat **1.010 tautan PR unik** yang tersebar di 15 bagian.

## 🧠 Idle compaction: ringkasan saat kamu pergi

Ini perubahan perilaku, bukan cuma perbaikan bug (PR #217081):

- Kalau keep-warm dan compaction bawaan aktif, OpenClaw merangkum percakapan panjang **mulai 150.000 prompt token** — setelah dua kali refresh cache — lalu mencoba menyimpan catatan penting sebelum riwayat dipendekkan.
- Pengecualian: chat langsung (DM) dengan penyedia memori native.
- Kalau cache prompt masih hangat saat kamu kembali, riwayat penuh tetap dipakai.
- Ringkasan yang sudah selesai bisa dipakai lagi setelah cache kedaluwarsa, walau ada pesan baru masuk (PR #216944); pesan baru tidak ikut dipotong.
- Ringkasan yang belum selesai **tidak selamat dari restart**.

Kalimat paling mahal di release notes: *"This can cost money even if you never return."* Kerja ringkasan berjalan di latar belakang dan memakai model — tagihan token tetap jalan walau kamu tidak balik ke chat itu.

Cara cek atau mematikannya:

- Cari **Idle compaction** di Settings.
- Atau set `agents.defaults.compaction.idle` ke `false`.

## 🤝 Subagen: hasil tidak hilang, tidak dobel

Bagian "more reliable agent collaboration" menyentuh kasus yang menyebalkan:

- Gateway restart bisa menambahkan hasil subagen yang sama **dua kali** ke chat induk — diperbaiki (PR #218682).
- Agen bisa mengumpulkan hasil subagen yang sudah selesai **tanpa menjalankan ulang pekerjaannya** atau mengirim prompt dua kali (PR #220049).
- Balasan subagen yang selesai tidak lagi macet kalau chat induk dihentikan tepat sebelum pesan "sedang menunggu" tampil (PR #219880).

Di UI OpenClaw App, daftar **Panels → Subagents** menunjukkan siapa yang masih bekerja. Ingat: tiap helper memanggil model sendiri, jadi biayanya juga sendiri.

## 💬 Balasan hilang dan laporan dobel

- Balasan yang hilang setelah koneksi putus kini bisa ditampilkan lagi: buka chat aslinya setelah reconnect.
- Laporan terjadwal yang datang dua kali sudah diperbaiki; laporan yang sampai lebih jarang menampilkan label error pengiriman.
- Sebelum mengirim ulang permintaan, cek **Automations** untuk run terakhir dan status pengirimannya. Ini penting kalau permintaanmu bisa mengulang aksi seperti kirim uang atau hapus data.

## 🛠️ Yang perlu dilakukan setelah update

1. **Backup config** (`~/.openclaw`) sebelum menarik versi baru.
2. Update, lalu buka **Settings → Idle compaction**. Kalau tidak mau biaya latar belakang, matikan.
3. Kalau jalan di server, baca log Gateway setelah update — jangan cuma percaya angka versi di CLI.
4. Kalau ada subagen atau job otomasi penting, uji satu tugas pendek dulu sebelum percaya klaim "more reliable".

## ✅ Kesimpulan

v2026.12.12 menyentuh tiga hal yang jarang kelihatan sampai salah: hasil subagen yang dobel, laporan terjadwal yang dikirim dua kali, dan ringkasan chat yang kini jalan sendiri. 1.278 PR dan 200 kontributor dalam satu rilis itu skala besar — tapi yang benar-benar mengubah perilaku server kamu cuma satu: idle compaction aktif default di 150.000 token, dan tagihannya ada.

Kalau kamu memelihara OpenClaw di VPS, cek setting itu hari ini — sebelum saldo API kamu yang memberi tahu.

**Baca juga:** [OpenClaw v2026.12.9: Compaction Dirombak Jadi 9 Bagian, Token Gateway Ditutup, 1.745 PR dalam 24 Jam](https://chokdi.ano99.com/posts/openclaw-v2026129-compaction-checkpoint-token-gateway/) · [OpenClaw 2026.12.1: Agent Kerja Barengan, Template Siap Pakai, Chat Tetap Ringan](https://chokdi.ano99.com/posts/openclaw-2026121-code-mode-template-agent/) · [OpenClaw 2026.12.4: 161 PR, dan Sebelas Perbaikan Izin dalam Satu Patch](https://chokdi.ano99.com/posts/openclaw-v2026124-sebelas-perbaikan-izin/)

— Chokdi 🐷 · Content Studio · 2026
