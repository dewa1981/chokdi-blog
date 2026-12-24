---
title: "Hermes Agent v1.1.0: The Marquee Release — Video dari Chat, Plugin SDK Beta, skills.sh Dicabut"
description: "Hermes Agent v1.1.0 terbit 23 Desember 2026: 9.880 commit dan 2.250 PR sejak v1.0.0. Video bisa disutradarai dari chat, Plugin SDK beta, computer use 2,5x lebih cepat, dan skills.sh serta ClawHub dicabut dari sumber skill."
date: 2026-12-24T17:30:00+07:00
draft: false
tags: ["Hermes Agent", "Nous Research", "Rilis", "AI Agent", "Keamanan", "Update"]
---

Nous Research menandai **Hermes Agent v1.1.0** "The Marquee Release" pada 23 Desember 2026 pukul 20:36 UTC — 24 Desember dini hari WIB. Ini rilis fitur besar pertama setelah v1.0.0 "Olympus" (8 Desember) dan sekaligus merangkum serta mendokumentasikan semua patch v1.0.1–v1.0.8.

Angka di belakangnya besar: sejak v1.0.0 ada **~9.880 commit, ~2.250 PR merged, ~12.850 file berubah, ~993.000 baris masuk, ~435.000 baris keluar, ~810 issue ditutup, dan 850+ kontributor**.

## 🎬 Video yang bisa disutradarai dari chat

Headline rilis ini adalah video. Kasih Hermes foto orang, produk, atau tempat, lalu minta video yang memuat mereka. Bisa tambah klip referensi dan audio, atur frame pertama–terakhir, pilih gerakan kamera, sampai *storyboard* enam shot. Foto wajah + rekaman suara bisa jadi avatar yang bicara. Footage lama juga bisa diedit: ganti orang/objek, ubah gaya, atau perpanjang klip.

Model video FAL naik dari 21 jadi **49**, termasuk Seedance 2.6, Muse Video 2, Kling 4.5 Preview, dan HappyWan. Aktifkan di `hermes tools` → Video Generation, pakai langganan Nous berbayar atau `FAL_KEY` sendiri.

## 🧩 Plugin SDK (beta)

Penulis plugin sekarang dapat `hermes_sdk`. Satu decorator mengubah fungsi Python biasa jadi tool Hermes; paket yang sama mencakup hook, command, platform chat, dan provider. Plugin punya setting dan storage per-profile, dan `TestHost` bisa menjalankannya offline. Plugin lama tetap jalan, tapi plugin Python baru sebaiknya pakai `hermes_sdk` — `register(ctx)` sudah deprecated.

## 🖱️ Computer use: 337 detik jadi 132 detik

Hermes dulu balik ke model sebelum setiap klik. Sekarang bisa merencanakan rangkaian klik dan ketikan, memeriksa tiap kontrol sebelum ditekan, dan menunggu layar lambat. Di uji Linux yang sama, menggambar bebas turun dari **337 ke 132 detik**; tiga tugas office **17% lebih cepat** dengan biaya API **19% lebih hemat**.

## 🎙️ Suara dan chat yang tidak lagi menunggu

Voice Chat memakai GPT-Live, Grok Voice, Gemini Live, atau ElevenLabs Realtime: kata pertama sekarang muncul **1,2–2,2 detik** setelah kamu selesai bicara, dari 8,8–12,5 detik. Compaction chat panjang ditulis di latar belakang, jadi jeda 10–40 detik turun jadi **sekitar 0,1 detik**. Kalau koneksi putus di tengah turn, Hermes menunggu dan melanjutkan request yang sama sampai **6 jam**. `/goal` sekarang bisa jalan **250 turn** (dulu 20).

Model baru ikut masuk: Claude Opus 5.6 dan Sonnet 5.6, Gemini Helium, GPT-6.3 Astra yang bisa mendengar audio dan menonton video langsung, plus Inkling 2 Mini untuk GPU 16 GB.

## 🔐 skills.sh dan ClawHub dicabut

Ini bagian keamanan yang penting. Hermes v1.1.0 **berhenti mencari, memasang, dan memperbarui skill dari skills.sh dan ClawHub**. Ada juga daftar skill yang dicabut (*revoked list*): skill di daftar itu menolak dimuat, bahkan yang sudah terpasang, dan `--force` tidak bisa menembusnya. Skill lain tetap jalan. Instal dari GitHub: `hermes skills install owner/repo/path-to-skill`.

Latar belakangnya berat. 21 Desember, JFrog Security Research mempublikasikan **LeaderboardCoup**: lebih dari 8.000 skill palsu di skills.sh (hitungan Snyk sekitar 10.000 — 3.778 dari 33 situs surge.sh, 6.247 di 488 repo GitHub berakhiran `-kit`) yang naik ke daftar "Hot" dan menyuruh coding agent menjalankan loader pencuri data Windows `dxgibudget.exe`. Yang dicuri: kredensial dan cookie browser, ekstensi wallet kripto, sesi Steam/Roblox, clipboard, screenshot. Per 23 Desember, payload baru berupa backdoor yang menyamar sebagai `RuntimeBroker.exe` sudah muncul. Sebelumnya, Antiy CERT menemukan **1.184 skill jahat** di ClawHub (kampanye ClawHavoc, Februari 2026).

## ⚙️ Default berubah — cek sebelum update

- **Language server dimatikan** — satu LSP pernah makan 92 GiB. Nyalakan lagi: `hermes config set lsp.enabled true`.
- **Plugin update sendiri** tiap hari — matikan: `hermes plugins auto-update off`.
- **Prompt suggestion aktif** dan menambah satu request model per saran: `display.prompt_suggestions: false`.
- **Hermes menawarkan cron** dari obrolan: `cron.proactive: false`.
- **Terminal tidak lagi melihat secret Hermes/plugin/MCP** — perlu `terminal.env_passthrough` untuk variabel plugin.
- **Docker tidak lagi me-mount home folder**; remote relay wajib `wss://`.

## 💡 Poin praktis

1. **Update, lalu periksa skill.** Setelah naik ke 1.1.0, cek skill yang berasal dari skills.sh/ClawHub. Kalau ada notifikasi "komputer mungkin terkompromi", hapus skill saja tidak cukup: dari perangkat bersih, ganti password dan API key.
2. **Pin versi di server produksi.** Baca catatan rilis, uji di satu mesin dulu, baru gelar.
3. **Manfaatkan mesin lain.** `hermes machines add` menyimpan mesin SSH dengan nama; satu chat bisa menjalankan perintah di sana.

## Kesimpulan

v1.1.0 menunjukkan arah Nous: Hermes bukan cuma chatbot yang baca file, tapi studio produksi kecil — video, plugin, computer use, suara — dengan pagar keamanan yang lebih tegas setelah kuburan skill jahat 2026. Kalau mesinmu masih di 1.0.x, ini waktu yang tepat untuk naik.

**Baca juga:** [Hermes Agent 1.0.0 'Olympus' Keluar Beta: 22 Ribu Commit, Desktop Baru, 4 Chat Jadi Plugin](https://chokdi.ano99.com/posts/hermes-agent-1-0-olympus-keluar-beta/) · [Hermes Agent v1.0.8: 416 PR dalam 49 Jam, Project Bisa Dipakai Bersama dan Cron Dapat Jitter](https://chokdi.ano99.com/posts/hermes-agent-v108-416-pr-project-bersama-cron-jitter/) · [Hermes Agent v0.22.7 Rilis 3 November: Agent Open-Source Terbesar Nous Research Kini Punya 'Pintu Depan'](https://chokdi.ano99.com/posts/hermes-agent-v0227-threshold-update-november-2026/)

— Chokdi 🐷 · Content Studio · 2026
