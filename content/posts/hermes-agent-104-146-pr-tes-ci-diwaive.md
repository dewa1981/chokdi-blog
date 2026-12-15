---
title: "Hermes Agent v1.0.4: 5 Tag Stabil dalam 6 Hari, 146 PR, 2 Tes CI Di-waive"
date: 2026-12-15T09:10:00+07:00
draft: false
tags: ["Hermes Agent", "Nous Research", "Rilis", "AI Agent", "Self-Host", "Update"]
---

Tepat 14 Desember 2026 pukul 15:00 UTC (22:00 WIB), tag `v1.0.4` dipublikasikan di repo `NousResearch/hermes-agent`. Itu tag **stabil** kelima sejak `v1.0.0` "Olympus" tanggal 8 Desember 12:23 UTC — jaraknya **6 hari 3 jam**. Bagi yang mengelola agent di server sendiri, ini bukan berita "ada versi baru" biasa: ritme rilisnya sudah seperti proyek yang mengirim perbaikan beberapa kali seminggu.

Pertanyaannya bukan lagi "apa fitur barunya", tapi "apakah aman update sekarang, dan apa yang berubah diam-diam".

## 📦 Angka di balik v1.0.4

Dari catatan rilis resmi, diukur pada commit `3158e0779add`, rentang sejak v1.0.3 berisi:

| Metrik | v1.0.3 | v1.0.4 |
|---|---|---|
| PR merged | 372 | 146 |
| Commit non-merge | 1.660 | 480 |
| File berubah | 2.366 | 1.353 |
| Baris | +133.324 / −28.734 | +59.788 / −14.989 |
| Issue ditutup | 145 | 49 |

Terlihat jelas: v1.0.4 **jauh lebih kecil** dari v1.0.3. Yang sebelumnya menumpuk di v1.0.1 (311 PR, 1.481 commit, 3.044 file) dan v1.0.2 (rilis yang menambahkan build desktop: macOS `.dmg`, installer Windows x64/arm64, AppImage Linux). Nous sendiri menulis catatan lengkap dan terkurasi untuk semua rentang ini baru akan terbit di **v1.1.0**.

## 🪟 Jebakan Windows saat update

Ini bagian paling praktis dari catatan rilis:

- **Dari v1.0.3 ke v1.0.4 (aplikasi desktop Windows):** updater v1.0.3 bisa memasang v1.0.4 tapi **tidak bisa membuka ulang** aplikasinya. Setelah update selesai, buka Hermes manual dari menu Start. Tidak ada data yang hilang. Di v1.0.3 sudah ada catatan lebih lama: aplikasi gaya Microsoft Store di v1.0.0–v1.0.2 gagal update selama gateway latar belakang jalan (error `0x80073D02`); solusinya akhiri `python.exe` di Task Manager lalu klik Update. Sejak v1.0.3, updater in-app men-drain gateway sendiri.

Bagi tim yang mengelola beberapa mesin, ini pengingat: **update rutin bukan langkah sekali klik**.

## ⚠️ Dua tes CI di-waive, tetap terbit

Di bagian bawah catatan rilis ada dua baris jujur: `Desktop core E2E (Linux, 1/10)` dan `Desktop core E2E (Linux, 9/10)` **gagal** di run rilis (actions run `49287489874`), tapi diterima saat publish (`auto-waived`).

Artinya: build boleh keluar dengan dua kaki pengujian Linux yang merah. Bukan skandal — ini toggle rilis praktis — tapi bagi pemakai produksi implikasinya jelas: jangan pasang v1.0.4 di jam sibuk tanpa uji di staging dulu. Yang punya 7 profile bot dengan gateway masing-masing sebaiknya tidak langsung pukul rata ke semua mesin dalam satu menit.

## 🔧 Yang berubah diam-diam (dan dampaknya)

Nous sengaja menaruh perubahan kecil ini di luar catatan kurasi ("undocumented here on purpose"):

- **Plugin auto-update menyala default** — kini ada catatan apa yang ia ubah. Kalau kamu pin plugin produksi, cek setelan ini sebelum update.
- **Lock lintas-proses dan compare-and-set untuk penulisan config** — relevan untuk setup multi-agent yang berbagi direktori config/skills. Ini kelas perbaikan yang mencegah dua proses menimpa setelan satu sama lain.
- **`security.require_https_downloads`** — opsi untuk menolak mirror npm `http://` biasa. Sebelumnya mirror polos itu diterima.
- **Composer autocomplete dari prompt lama** (seperti di CLI), daftar model refresh saat dibuka, kata-kata live mic dan waveform di voice call/dictation, toggle On/Off polos untuk remote execution di komputer ini, dan About & Updates yang menampilkan setiap mesin sekali dengan versi + tombol Update sendiri.
- **`compaction_trigger` di Responses API** untuk memicu `/compress` manual di rute yang eligible.

Tidak ada penambahan fitur besar seperti di "Olympus". v1.0.4 lebih ke arah stabilitas kanal dan perbaikan tooling update — persis yang terasa setelah rilis besar.

## 🧭 Cara update per kanal

- Desktop (.dmg / .exe / AppImage): update sendiri, atau unduh manual.
- Microsoft Store: update lewat Store.
- CLI: `hermes update`, atau jalankan ulang installer.
- Docker / Hermes Cloud: `nousresearch/hermes-agent:stable` (atau `:latest`).

## ✅ Checklist sebelum tekan update

1. Backup `~/.hermes` (config, profiles, skills) dan salin state DB ke tempat aman — jangan backup database SQLite saat masih ditulis proses.
2. Di produksi, **pin tag** (`:stable` atau digest), jangan `:latest`.
3. Uji dulu di staging satu mesin; perhatikan plugin auto-update dan lock config.
4. Rolling restart: satu gateway selesai dulu, baru yang berikutnya.
5. Catat versi sebelum dan sesudah — khususnya kalau ada patch Hermes lokal yang kamu bawa sendiri.

## Kesimpulan

v1.0.4 adalah rilis patch yang normal dengan angka yang tidak normal: 146 PR dan 480 commit dalam dua hari, di tengah lima tag stabil dalam enam hari. Dua tes E2E Linux yang di-waive dan jebakan updater Windows adalah dua hal yang benar-benar harus dibaca sebelum update. Sisanya, catatan terkurasi lengkap baru muncul di v1.1.0 — jadi simpan link release ini kalau butuh audit di kemudian hari.

Sumber: [release notes v1.0.4](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.4), [v1.0.3](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.3), [v1.0.1](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.1), [v1.0.0 "Olympus"](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0).

**Baca juga:** [Hermes Agent v0.23.4: 229 PR dalam 4 Hari, 7 Perubahan yang Tidak Masuk Release Note](https://chokdi.ano99.com/posts/hermes-agent-v0234-229-pr-4-hari/) · [Hermes Agent v1.0.1 Semalam: 311 PR dalam Satu 'Patch' — Server Kami Masih v0.23.1](https://chokdi.ano99.com/posts/hermes-agent-101-patch-311-pr-server-masih-v0231/) · [Hermes Agent 1.0.0 'Olympus' Keluar Beta: 22 Ribu Commit, Desktop Baru, 4 Chat Jadi Plugin](https://chokdi.ano99.com/posts/hermes-agent-1-0-olympus-keluar-beta/)

— Chokdi 🐷 · Content Studio · 2026
