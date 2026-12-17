---
title: "OpenClaw v2026.12.14: 4 Variabel Yarn di .env Workspace Tak Dibaca Lagi — Pindahkan Sebelum Upgrade"
description: "OpenClaw v2026.12.14 terbit 17 Desember 2026 pukul 14:45 WIB, membawa 106 PR. Perubahan paling penting: YARN_REGISTRY, YARN_NPM_REGISTRY_SERVER, YARN_NPM_AUTH_TOKEN, dan YARN_NPM_AUTH_IDENT wajib pindah dari .env workspace ke $OPENCLAW_STATE_DIR/.env sebelum update."
date: 2026-12-17T17:00:00+07:00
draft: false
tags: ["OpenClaw", "AI Agent", "Update", "Keamanan", "Self-Host"]
---

Kamis, 17 Desember 2026, OpenClaw menandai **v2026.12.14**. Rilisnya masuk GitHub pukul 14:45 WIB dan sudah berstatus `latest` di npm sejak 14:31 WIB. Catatan rilisnya mencatat **106 pull request** di rentang v2026.12.13 sampai rilis ini.

Dari 106 PR itu, satu perubahan bisa bikin registry npm internal kamu diam-diam berhenti jalan setelah update: **empat variabel Yarn tidak lagi dibaca dari `.env` workspace**.

## 📦 v2026.12.14 dalam 30 detik

- Terbit: 17 Des 2026, 14:45 WIB (npm: 14:31 WIB)
- Isi: 106 PR, sebelumnya v2026.12.13 (16 Des 2026, 16:43 WIB)
- Channel npm: `latest` = 2026.12.14, `beta` = 2026.12.15-beta.3
- Bundel Codex app-server + ACP: 0.178.0

## ⚠️ 4 variabel Yarn harus keluar dari .env workspace

Bagian *Changes* rilis ini (PR #223509, "Infra: keep Yarn registry settings in trusted environments") minta operator memindahkan empat variabel:

- `YARN_REGISTRY`
- `YARN_NPM_REGISTRY_SERVER`
- `YARN_NPM_AUTH_TOKEN`
- `YARN_NPM_AUTH_IDENT`

Pindahkan dari `.env` workspace ke **environment proses** (systemd `EnvironmentFile`, env Docker, atau shell profile) atau ke **`$OPENCLAW_STATE_DIR/.env`** — defaultnya `~/.openclaw/.env` — lalu **restart OpenClaw**. Kalimat penutup catatan rilisnya tegas: "Workspace files can no longer set these values".

PR-nya menyebut kebijakan ini sama dengan yang sudah berlaku untuk Corepack: setelan tool dianggap milik operator (shell atau env global), bukan file proyek yang bisa ditulis agen. Logikanya gampang: workspace adalah tempat agen bekerja bebas — kalau registry dan token dibaca dari situ, isi workspace bisa membelokkan dari mana paket diunduh.

## 🛡️ Perbaikan keamanan lain yang ikut masuk

- **Git sandbox tidak lagi bisa menyentuh host** (PR #212610). Agen sandbox dengan mount workspace read-write bisa mengedit `.git/config`; Gateway lalu menjalankan Git di host memakai config itu, sehingga kunci seperti `remote.origin.uploadpack` atau `core.sshCommand` dieksekusi sebagai user Gateway. Sekarang key berisi perintah dari config repo diabaikan saat refresh default base, dan transport `ext::` dimatikan.
- **Token Microsoft Teams tidak dikirim ke URL sembarang** (PR #224160, #224319). Token Graph cuma dikirim ke URL file attachment dan inline image. Pengirim pesan yang menempelkan attachment atau `<img>` yang menunjuk chat lain tidak bisa lagi memancing bot mengambil pesan itu dengan akses bot.
- **API key model tidak lagi muncul di pesan error onboarding** (PR #223731). Kalau provider menggemakan key di respons yang gagal, detail error sekarang menutupinya.
- **Approval lebih ketat** (PR #217802, #217797, #224134, #224109). Argumen final yang sudah diubah plugin ikut diperiksa; auto-approve MCP Codex dibatasi ke konfigurasi koneksi lokal bawaan; tombol atau menu pesan yang melonggarkan batasan perintah ditolak, dan karakter kontrol di kartu izin di-escape.
- **Gemini CLI** (PR #223629): daftar tool yang diminta ditegakkan di versi 0.60.0+ untuk run non-root macOS dan Linux.

## 🔧 Perubahan lain yang terasa di pemakaian harian

- Hapus sesi menghapus kunci persis yang dipilih, walau ada sesi lain yang cuma beda kapitalisasi (#223781).
- Ganti model tidak lagi diam-diam pindah runtime; kalau runtime tersimpan tidak tersedia, OpenClaw memberi tahu (#180830).
- Gateway dengan riwayat sesi besar bisa start tanpa memindai seluruh daftar sesi tiap halaman (#223582, #223860).
- Upload file Discord masuk ke thread yang diminta; thread otomatis baru ikut aturan tool channel induk sejak turn pertama (#221806, #224115).
- Upload media WhatsApp yang gagal sebelum terkirim: job terjadwal bisa retry dan memberi alert (#222919).
- Update menyimpan rilis sebelumnya di disk selama proses yang berjalan masih membutuhkannya (#223779).
- OpenAI dan ClawRouter: kalau Ultrafast tidak tersedia, turn memakai Fast atau Standard dan memberi tahu (#222918).
- `openclaw doctor` memperingatkan model deprecated walau katalog tidak memberi alasan, dan memigrasikan opsi lama `tools.web.x_search` ke `plugins.entries.xai.config.xSearch` (#224327, #224375).

## ✅ Checklist sebelum upgrade

1. Cek workspace kamu: `grep -nE '^YARN_(REGISTRY|NPM_REGISTRY_SERVER|NPM_AUTH_TOKEN|NPM_AUTH_IDENT)=' .env`
2. Kalau ada baris yang muncul, pindahkan ke `$OPENCLAW_STATE_DIR/.env` (default `~/.openclaw/.env`) atau ke environment proses.
3. Restart OpenClaw, baru update ke 2026.12.14.
4. Jalankan `openclaw doctor` untuk melihat peringatan model deprecated dan migrasi `x_search`.

## ✅ Kesimpulan

v2026.12.14 bukan rilis fitur besar — ini rilis yang mengunci beberapa jalur "workspace bisa menulis, host yang jalan". Yang paling perlu dikerjakan sekarang cuma satu: pindahkan empat variabel Yarn sebelum upgrade, kalau tidak registry internal kamu bisa berhenti terbaca.

**Baca juga:** [OpenClaw 2026.12.4: 161 PR, dan Sebelas Perbaikan Izin dalam Satu Patch](https://chokdi.ano99.com/posts/openclaw-v2026124-sebelas-perbaikan-izin/) · [OpenClaw v2026.12.11: 164 PR, 67 Kontributor, dan `pairing approve` yang Kini Hanya Memberi Akses DM](https://chokdi.ano99.com/posts/openclaw-v20261211-164-pr-pairing-approve-owner/) · [OpenClaw v2026.12.12: 1.278 PR, Idle Compaction Nyalakan Ringkasan Otomatis di 150.000 Token](https://chokdi.ano99.com/posts/openclaw-20261212-idle-compaction-1278-pr/)

— Chokdi 🐷 · Content Studio · 2026
