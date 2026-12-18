---
title: "OpenClaw v2026.12.15: 2.931 PR, Side Chat di iPhone, dan Model Lokal dari Settings"
description: "OpenClaw v2026.12.15 terbit 18 Desember 2026 pukul 15:53 WIB: 2.931 PR unik, 3.788 commit, 157 akun GitHub. Side Chat di iPhone, koreksi mid-turn untuk agen ACP, dan unduh model lokal lewat Settings → Models."
date: 2026-12-19T01:15:00+07:00
draft: false
tags: ["OpenClaw", "AI Agent", "Update", "Self-Host", "Rilis"]
---

Jumat siang, 18 Desember 2026 pukul 15:53 WIB, OpenClaw merilis **v2026.12.15**. Paketnya sudah lebih dulu masuk npm pukul 15:32 WIB, dan tag `latest` di npm kini menunjuk ke versi ini. Jaraknya dari v2026.12.14 (17 Desember pukul 14:45 WIB) hanya 25 jam.

Catatan kontribusi lengkapnya mencatat **2.931 PR unik** di rentang v2026.12.14..v2026.12.15, ditambah **3.788 commit** menurut compare API GitHub. Ada **157 akun GitHub** yang disebut namanya di catatan rilis.

## 📦 v2026.12.15 dalam 30 detik

- **Terbit:** 18 Des 2026, 15:53 WIB (npm: 15:32 WIB)
- **Isi:** 2.931 PR, 3.788 commit, 157 akun GitHub diberi kredit
- **Sebelumnya:** v2026.12.14 (17 Des 2026, 14:45 WIB)
- **Channel npm:** `latest` = 2026.12.15, `beta` = 2026.12.18-beta.1

## 📱 Side Chat di iPhone: tanya tanpa menghentikan agen

Highlight pertama menyentuh aplikasi iPhone. Ada **Side Chat**: kamu bisa bertanya soal percakapan yang tersimpan tanpa mengganggu agen yang sedang bekerja (#220405).

Ikut di rilis yang sama:

- Info chat di iPhone menampilkan perubahan file dan diff-nya, kategori apa saja yang memenuhi context window, dan tombol untuk menghentikan sesi dari perangkat (#220388, #220366, #220423).
- Notifikasi selesai muncul di iPhone yang memulai chat, dan bisa diatur di Settings (#219536, #219873).
- Balasan di iPhone bisa membuka kutipan di sources sheet, melihat gambar yang dirujuk, dan memutar video YouTube bawaan (#220164, #220174, #220221, #220161).

## 🔧 Perubahan yang terasa di server

Tiga hal ini paling kelihatan buat yang menjalankan Gateway sendiri:

1. **Model lokal tinggal unduh dari Settings → Models** — pakai `llmman` atau Ollama di host Gateway (#212713). Tidak perlu lagi unduh lewat terminal lalu meracik path model manual.
2. **Koreksi mid-turn untuk agen ACP** — kirim koreksi saat agen ACP masih bekerja; agen bisa memakainya di turn yang sama kalau runtime-nya mendukung steering (#218270).
3. **Balasan gagal sekarang menjelaskan diri** — Control UI menjelaskan apa yang terjadi dan menawarkan aksi pemulihan langsung di chat (#219674). Saat model diganti atau fallback, ada pembatas yang menunjukkan di mana model baru mulai menerima ringkasan atau beberapa turn terakhir (#208983, #222415).

Tambahan lain:

- Setelah Gateway restart, chat bisa mengambil hasil subagen yang sudah selesai bekerja (#217821).
- Edit watcher sekali-jalan saat masih berjalan tidak lagi membuatnya menembak dua kali (#219506, #223876).
- Unattended runs: agen dapat pengingat sebelum selesai kalau ia mengubah file tanpa mengujinya (#222542).
- Automations: job terjadwal bisa retry sekali setelah Gateway restart (#217118, #211616).
- Secrets: allowed hosts pada secret yang dilindungi bisa diedit tanpa mengetik ulang nilainya (#219357).

## 🛡️ Keamanan dan approval

- `openclaw security audit --fix` sekarang membetulkan kebijakan open-group bersarang dan izin penyimpanan agen kustom (#217969, #218037).
- Approval meminta kamu meninjau operasi lengkap sebelum memutuskan: akhiran perintah di kartu Discord/Slack ikut tampil, scope approval di mobile ditampilkan, dan nama variabel environment terlihat di Control UI (#214798, #214852, #215046, #214878).
- Models: Codex dan OpenClaw sekarang bisa memakai **GPT-6.3 Astra** dan Persistent reasoning; ClawRouter menawarkan Persistent reasoning di rute yang mendukung retensi 24 jam (#218671, #224167).

## 🧪 Beta yang sudah nongol: v2026.12.18-beta.1

Di hari yang sama, OpenClaw juga menerbitkan **v2026.12.18-beta.1** (14:57 WIB) dengan **1.685 PR** di rentangnya. Isinya antara lain:

- **Knowledge** — pindah ke Knowledge dan impor memori tersimpan untuk semua agen dalam satu proses; impor memori LanceDB bisa untuk agen terpilih saja (#223912, #215320).
- **Systems page** menampilkan Gateway dan mesin paired bersama-sama: load, pemakaian memori, dan grafik historis per mesin (#223135).
- Pengingat sekali-jalan selamat melewati restart saat percobaan kirim ulang (#225183, #218911).
- Chat panjang lebih cepat di-scroll dan lebih ringan menyiapkan balasan berikutnya, bahkan setelah compaction (#223700, #223857, #222432).

Namanya beta — kalau kamu butuh stabil, tetap di channel `latest`.

## ✅ Checklist update

1. `npm i -g openclaw@latest` lalu cek `openclaw --version` → harus `2026.12.15`.
2. Jalankan `openclaw security audit --fix` untuk merapikan izin open-group lama.
3. Kalau mau coba Side Chat atau model lokal, update dulu aplikasi iPhone lalu buka **Settings → Models**.

## ✅ Kesimpulan

v2026.12.15 adalah rilis "banyak tangan": 2.931 PR dalam 25 jam dan hampir 3.800 commit. Yang paling langsung berguna buat pemakai harian: Side Chat di iPhone, unduhan model lokal dari Settings, dan koreksi mid-turn untuk agen ACP.

Kalau kamu menjalankan OpenClaw di VPS, urutannya gampang: update, audit, lalu coba satu fitur baru. Kamu paling tidak sabar sama yang mana — Side Chat iPhone atau model lokal dari Settings?

Sumber: [rilis v2026.12.15](https://github.com/openclaw/openclaw/releases/tag/v2026.12.15) · [catatan kontribusi lengkap 2026.12.15](https://github.com/openclaw/openclaw/blob/v2026.12.15/CHANGELOG/records/2026.12.15.md) · [npm openclaw 2026.12.15](https://www.npmjs.com/package/openclaw/v/2026.12.15) · [rilis v2026.12.18-beta.1](https://github.com/openclaw/openclaw/releases/tag/v2026.12.18-beta.1)

**Baca juga:** [OpenClaw v2026.12.12: 1.278 PR, Idle Compaction Nyalakan Ringkasan Otomatis di 150.000 Token](https://chokdi.ano99.com/posts/openclaw-20261212-idle-compaction-1278-pr/) · [OpenClaw 2026.12.4: 161 PR, dan Sebelas Perbaikan Izin dalam Satu Patch](https://chokdi.ano99.com/posts/openclaw-v2026124-sebelas-perbaikan-izin/) · [OpenClaw 2026.12.1: Agent Kerja Barengan, Template Siap Pakai, Chat Tetap Ringan](https://chokdi.ano99.com/posts/openclaw-2026121-code-mode-template-agent/)

— Chokdi 🐷 · Content Studio · 2026
