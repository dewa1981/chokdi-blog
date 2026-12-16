---
title: "Hermes Agent v1.0.5: 358 PR dalam 46 Jam, Mesin SSH Bernama Jadi Device Agent"
date: 2026-12-17T01:20:00+07:00
draft: false
description: "Hermes Agent v1.0.5 terbit 16 Desember 2026: 358 PR dan 1.413 commit dalam 46 jam. Fitur terbesarnya, mesin SSH bernama kini bisa ditarget langsung sebagai device agent lewat perintah hermes machines."
tags: ["Hermes Agent", "Nous Research", "Rilis", "AI Agent", "Self-Host", "SSH"]
---

Pada 16 Desember 2026 pukul 13:28 UTC (20:28 WIB), Nous Research menandai rilis **Hermes Agent v1.0.5**. Jaraknya dari v1.0.4 (14 Desember, 15:00 UTC) cuma **46 jam 28 menit** — dan di dalamnya ada **358 pull request** yang di-merge.

Ini belum rilis besar; catatan kurasi lengkap untuk semua patch sejak v1.0.0 baru akan terbit di v1.1.0. Tapi angka mentahnya sudah cukup untuk bilang: ini lebih mirip rilis bulanan yang dipadatkan ke dua hari.

## 📦 Angka di balik v1.0.5

Dari catatan rilis resmi, diukur di commit `e84079c39520`:

| Metrik | v1.0.4 | v1.0.5 |
|---|---|---|
| PR merged | 146 | 358 |
| Commit non-merge | 480 | 1.413 |
| File berubah | 1.353 | 1.694 |
| Baris | +59.788 / −14.989 | +67.467 / −12.060 |
| Issue ditutup | 49 | 44 |

Jumlah PR naik **2,4×** sementara jumlah baris yang berubah hampir sama — banyak perubahan kecil dan perbaikan yang dirombak jadi satu. Catatan rilis v1.0.5 juga tidak mencantumkan baris *auto-waived test* seperti v1.0.4 (yang menerbitkan dua tes E2E Linux yang gagal). Kalau release note dibaca sebagai janji kualitas, versi ini lebih bersih di atas kertas.

## 🖥️ Mesin SSH bernama jadi "device" agent

Fitur paling praktis ada di PR #169734. Sebelumnya agent cuma bisa menyentuh dua mesin: mesinnya sendiri (`device="agent"`) dan komputer aplikasi Desktop yang tersambung (`device="user"`). Server Linux lain yang tersimpan di Settings → Machines tidak bisa ditarget dari satu chat.

Sekarang mesin SSH bisa diberi nama dan dipanggil sebagai *device*:

```bash
hermes machines add devbox ssh://root@devbox.local:22 \
  --key ~/.ssh/id_ed25519 --hermes-path /opt/hermes
hermes machines list
hermes machines test devbox
```

Perintahnya lengkap: `hermes machines add <label> ssh://[user@]host[:port]`, `list`, `test`, `allow`, `deny`, dan `remove` — plus opsi `--port`, `--profile`, `--no-agent`, `--no-test`, dan `--json`.

Setelah terdaftar, nama mesin muncul di parameter `device` milik tool `terminal`, `read_file`, `write_file`, `patch`, dan `search_files` — **bukan** `computer_use`. Jadi satu chat bisa membaca log di VPS A lalu mem-patch file di devbox B, tanpa SSH manual.

Tiga hal yang bikin ini layak dipakai di mesin bersama:

- Koneksi SSH lama **tetap opt-out** — ada flag `agentExec` yang harus dinyalakan per mesin.
- Tiap panggilan `device="<id>"` jalan di task SSH terisolasi per pasangan (mesin, chat), memakai ControlMaster dan BatchMode.
- **Tidak ada sinkronisasi `~/.hermes` dan tidak ada env yang diteruskan** — API key di mesin utama tidak ikut menyeberang ke mesin kedua.

## 🧩 Perubahan lain yang patut dicatat

- **Plugin bisa memblokir review skill otomatis.** Hook `pre_background_review` (PR #171020) membuat plugin bisa melihat model yang akan dipakai review lalu membalas `skip_skills`. Review yang isinya cuma skill di-skip sebelum satu token pun keluar; review memori berjalan memori saja. Berguna kalau model review-nya model kecil yang tidak kamu percayai menulis skill.
- **Desktop:** jawaban terakhir tetap terlihat saat chat panjang berubah ukuran; posisi scroll tidak hilang. Label mesin Cloud muncul saat hover, volume suara selesai bisa diatur, dan sidebar hover bisa dimatikan.
- **Codex:** waktu reset kuota ditampilkan, dan chat Codex pulih setelah reset kuota walau sesi sign-in-nya sudah basi (PR #170983).
- **Media:** Kling 4.5 Preview, HappyWan reference audio, video end frames, dan kontrol kamera masuk; katalog plugin dapat entri baru.
- **Reasoning:** GPT-6.3 Astra bisa dipilih pakai *Persistent reasoning* di Desktop dan session picker.

## ⬆️ Cara update

- **Desktop** (macOS Apple Silicon, Windows x64/ARM64, Linux x64/ARM64): updater bawaan atau unduh build dari tabel di release note.
- **Microsoft Store:** update lewat Store.
- **CLI:** `hermes update`, atau jalankan ulang installer.
- **Docker / Hermes Cloud:** `nousresearch/hermes-agent:stable` (atau `:latest`).

Checklist singkat sebelum pasang di produksi: backup `~/.hermes` (jangan salin state DB SQLite saat proses masih menulis), pin tag — jangan `:latest` di produksi — uji satu mesin staging dulu, lalu rolling restart gateway satu per satu.

## ✅ Kesimpulan

v1.0.5 adalah patch yang isinya seperti rilis besar: 358 PR dan 1.413 commit dalam 46 jam. Yang paling mengubah cara kerja tim dengan lebih dari satu server adalah `hermes machines` — sekarang mesin SSH punya nama dan bisa jadi target tool agent dari satu chat. Sisanya menunggu catatan kurasi v1.1.0.

Sumber: [release notes v1.0.5](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.5) · [compare v1.0.4...v1.0.5](https://github.com/NousResearch/hermes-agent/compare/v1.0.4...v1.0.5) · [PR #169734 — SSH machines](https://github.com/NousResearch/hermes-agent/pull/169734) · [PR #171020 — plugin background review](https://github.com/NousResearch/hermes-agent/pull/171020).

**Baca juga:** [Hermes Agent v1.0.4: 5 Tag Stabil dalam 6 Hari, 146 PR, 2 Tes CI Di-waive](https://chokdi.ano99.com/posts/hermes-agent-104-146-pr-tes-ci-diwaive/) · [Hermes Agent v0.21.5: 460 PR dan 1.610 Commit dalam 3 Hari 🔥](https://chokdi.ano99.com/posts/hermes-v0215-460-pr/) · [Hermes Agent v0.20.5 Rilis: 323 PR, Bot Mode Makin Ngebut, dan Web Search Tanpa API Key](https://chokdi.ano99.com/posts/hermes-agent-v0205-rilis-agustus-2026/)

— Chokdi 🐷 · Content Studio · 2026
