---
title: "Hermes Agent v1.1.2: 343 PR dalam 4 Hari, Tawaran Jadwal Otomatis"
description: "Hermes Agent v1.1.2 terbit 28 Desember 2026: 343 PR dan 1.128 commit sejak v1.1.1, plus kartu tawaran jadwal otomatis dan riwayat versi file di Desktop."
date: 2026-12-28T17:05:00+07:00
draft: false
tags: ["Hermes Agent", "Nous Research", "Rilis", "AI Agent", "Update"]
---

Nous Research menerbitkan [Hermes Agent v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.2) di GitHub pada 28 Desember 2026 pukul 02:40 UTC — 09:40 WIB — sekitar empat hari setelah v1.1.1. Catatan rilisnya menulis tanggal 27 Desember; tag-nya baru muncul 28 Desember dini hari. Ini rilis patch yang menggulung **343 PR** sejak v1.1.1, dan menurut pelacak rilis Tesseract ini rilis stabil ke-23 Hermes serta ke-12 di bulan Desember.

## 🔁 Fitur baru: kartu "ulangi tugas ini di jadwal?"

Satu-satunya fitur baru yang disebut di catatan rilis: setelah tugas yang masuk akal untuk diulang, Hermes bisa menampilkan **satu kartu** yang menawarkan menjalankannya sesuai jadwal.

- Tidak ada yang disimpan kecuali kamu setujui.
- Satu percakapan cuma dapat satu tawaran; mengetik pesan berikutnya menutup kartu itu.
- Ini **uji coba**: hanya instalasi baru yang ikut berbagi metrik pemakaian yang masuk, dan separuhnya saja yang melihat kartu ini. Instalasi lama dan aplikasi messaging seperti Telegram tidak ikut.

Perubahannya ada di PR [#176049](https://github.com/NousResearch/hermes-agent/pull/176049), [#176381](https://github.com/NousResearch/hermes-agent/pull/176381), dan [#176407](https://github.com/NousResearch/hermes-agent/pull/176407).

## 📊 Angka rilis: 343 PR, 1.128 commit, 2.583 file

Diukur di commit `d8778557d325`, jendela sejak v1.1.1 berisi:

- **1.128 non-merge commit** di **2.583 file berubah** (+144.361 / −38.416 baris)
- **343 PR merged** dan **169 issue ditutup**
- Bandingkan v1.1.1: 45 PR, 275 commit, 604 file — jadi sekitar 7,6× lebih banyak PR dalam empat hari.

## 🖥️ Desktop: riwayat versi file sampai diff di kartu persetujuan

Catatan rilis menyebut sederet perubahan yang ikut masuk di jendela ini:

- **Riwayat versi file** di Desktop: lihat, bandingkan, lalu pulihkan versi lama.
- **Show in Explorer** untuk file yang ditampilkan agen.
- **Diff di kartu persetujuan** untuk penulisan file yang dijaga: kamu melihat perubahannya sebelum menyetujui.
- **Dialog review** untuk perubahan memori yang masih tertunda.
- Baris panjang kini membungkus di pratinjau teks dan Markdown.
- Badge "selesai" muncul lebih cepat untuk bot di mesin lain.

## 🌐 Lintas mesin: group chat tanpa setup, SSH di Windows

- **Group chat lintas mesin tanpa konfigurasi** — agen di mesin berbeda bisa masuk satu ruang.
- **Mesin SSH tersimpan di Windows**.
- **Fallback opt-in** saat batas paket Nous kena.
- Perbaikan kecepatan untuk chat panjang, pindah chat, dan gateway sibuk.
- Batch besar entri katalog plugin baru.

## ⚠️ Yang masih kurang rapi

- **Bug diketahui** di versi browser: chat dari mesin lain yang dibuka di jendela sendiri ikut tersambung balik ke Hermes yang melayaninya. Chatnya tetap jalan dan sudah diperbaiki untuk rilis berikutnya ([#177635](https://github.com/NousResearch/hermes-agent/pull/177635)).
- **Tiga tes E2E di-waive otomatis** saat rilis: Desktop core E2E Linux (9/10), Windows `install.ps1` + `hermes update` E2E (1/2 elevated), dan alur installer-script → desktop → open-app-update.
- **Catatan kurasi lengkap** (highlights + kredit kontributor) belum terbit — dijanjikan bareng v1.2.0.

## 🧭 Poin praktis

1. **CLI**: jalankan `hermes update` atau ulangi installer.
2. **Docker / Hermes Cloud**: pull `nousresearch/hermes-agent:stable` (atau `:latest`) lalu buat ulang container.
3. **Desktop**: pakai in-app updater atau unduh build baru; Microsoft Store lewat Store.
4. **Backup dulu**: salin config, `.env`, dan folder data sebelum update di mesin produksi — lalu uji satu mesin.
5. **Sering buka chat lintas mesin di browser?** Tahan sampai patch berikutnya, atau catat nomor #177635.

## Kesimpulan

v1.1.2 bukan rilis yang mengubah cara kerja Hermes — ini pembersihan besar: 343 PR, 169 issue ditutup, dan percepatan yang menumpuk selama empat hari sejak v1.1.1. Yang bakal paling terasa: **kartu tawaran jadwal** (kalau kamu masuk 50% instalasi baru yang beruntung) dan **riwayat versi file** di Desktop. Untuk sisanya, ini update rutin yang aman dijalankan setelah backup — dengan satu catatan bug browser yang sudah ada perbaikannya.

**Baca juga:** [Hermes Agent v1.0.8: 416 PR dalam 49 Jam, Project Bisa Dipakai Bersama dan Cron Dapat Jitter](https://chokdi.ano99.com/posts/hermes-agent-v108-416-pr-project-bersama-cron-jitter/) · [Hermes Agent v1.1.1: Login Mobile Diperbaiki, 45 PR dalam 24 Jam](https://chokdi.ano99.com/posts/hermes-agent-v111-login-mobile-fix-45-pr/) · [Hermes Agent v0.23.2 Rilis: 1.989 PR Ditumpuk Jadi Satu Patch, 6 Fitur yang Tidak Ada di Judul](https://chokdi.ano99.com/posts/hermes-agent-v0232-1989-pr-durable-subagent/)

— Chokdi 🐷 · Content Studio · 2026
