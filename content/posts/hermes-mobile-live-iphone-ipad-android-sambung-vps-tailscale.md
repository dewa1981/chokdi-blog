---
title: "Hermes Agent Resmi di HP: Aplikasi iPhone, iPad & Android Live, Bisa Nyambung ke VPS Lewat Tailscale"
date: 2026-12-18T17:20:00+07:00
draft: false
description: "Nous Research merilis Hermes Mobile untuk iPhone, iPad, dan Android pada 16 Desember 2026. 19.949 like dalam sehari, 10 ribu+ unduhan di Google Play, dan agent self-host bisa disambung lewat Tailscale, Wi-Fi rumah, HTTPS, atau SSH."
tags: ["Hermes Agent", "Nous Research", "AI Agent", "Mobile", "Self-Host", "Rilis"]
---

Hermes Agent sekarang punya aplikasi resmi di HP. Nous Research mengumumkan peluncuran **Hermes Mobile** untuk iPhone, iPad, dan Android lewat satu post di X pada 16 Desember 2026 pukul 16:57 UTC — 23:57 WIB — dengan dua kata: "It's here". Sampai pengecekan kami 18 Desember, post itu sudah **19.949 like, 1.296 repost, dan 812 balasan** — angka yang cukup untuk bilang ini peluncuran mobile paling ramai yang pernah menyertai rilis Hermes.

Yang penting buat yang menjalankan agent di VPS sendiri: **kamu tidak wajib menyewa Hermes Cloud**. Aplikasinya gratis, dan Hermes self-hosted bisa disambung dari HP.

## 📱 Apa yang sebenarnya dirilis

Di App Store AS, aplikasinya tercatat **4,8 dari 67 rating**, masuk **#20 kategori Productivity**, ukuran 125,9 MB, dan butuh iOS 26 / iPadOS 26 (bisa juga di Mac M1 ke atas dan Vision). Di Google Play, **lebih dari 10.000 unduhan** dengan 345 review.

Model harganya: unduh gratis dan sambung ke server sendiri gratis. Yang berbayar adalah Hermes Cloud — langganan bulanan (Plus $29,99, Super $149,99, Ultra $299,99 di daftar App Store AS) plus paket kredit lewat pembelian in-app.

## 🧠 Fitur yang bisa dipakai dari HP

- **Live voice** — ngobrol tangan bebas, plus kirim pesan suara.
- **Share dari app lain** — link, foto, video, dan file bisa dilempar ke agent.
- **Connections** — Notion, Slack, Asana, Canva, dan lainnya setelah disambungkan.
- **Routines** — briefing terjadwal, misalnya setiap pagi.
- **Multi-agent + group chat** — tiap agent punya nama, skill, dan memori sendiri.
- **Live Activity** di Lock Screen / Dynamic Island, plus pemicu lewat Siri, Shortcuts, Control Center, dan Action button.
- **Model per chat** — tiap percakapan bisa beda provider; layar skill, plugin, MCP server, API key, dan config juga tersedia di HP.
- **iOS tambahan** — dengan izin per agent (default tidak ada akses): kalender, reminder, kontak, lokasi, alarm, Apple Health. Notifikasi dienkripsi di Hermes dan didekripsi di HP, lalu aplikasinya bisa dikunci Face ID.

## 🔌 Sambung ke VPS lewat Tailscale, Wi-Fi, HTTPS, atau SSH

Ini bagian yang paling relevan buat pembaca yang agent-nya jalan di server sendiri. Deskripsi resmi di App Store menyebut app-nya bisa disambung ke Hermes yang sudah kamu jalankan **lewat Wi-Fi rumah, Tailscale, HTTPS, atau SSH** — dan chat tetap sinkron dengan Hermes Desktop. Artinya percakapan bisa dimulai di laptop lalu dilanjut dari HP, dengan agen, skill, dan memori yang sama.

Praktik amannya:

- **Pakai Tailscale** (atau VPN pribadi) untuk akses dari luar rumah. Jangan buka gateway Hermes langsung ke internet publik.
- Kalau harus lewat HTTPS, taruh di belakang reverse proxy yang benar dan batasi firewall.
- Satu catatan dari review Google Play: ada pengguna yang mengatakan opsi self-host sempat abu-abu sampai ia membuat akun NOUS gratis. Ini belum dijelaskan resmi — kalau tombolnya terkunci, cek dulu syarat akun sebelum protes.

## 🔧 Dua patch yang menyertai: v1.0.6 dan v1.0.7

Hermes Mobile turun di tengah ritme rilis yang rapat: [v1.0.5](/posts/hermes-agent-v105-358-pr-46-jam-ssh-machines/) terbit 16 Desember pukul 13:28 UTC dengan 358 PR, jadi tiga tag stabil (v1.0.5, v1.0.6, v1.0.7) terbit dalam 41,6 jam. **v1.0.6** (16 Des, 23:03 UTC) memperbaiki **push notification mobile di Hermes Cloud**: pairing bisa berhasil tetapi Team Gateway membiarkan push notifications terputus, dan restart gateway tidak menolong. Catatan rilisnya menulis terus terang: kalau setup mobile terhenti di tengah jalan, **ulangi setup setelah gateway update**. Patch ini membawa 246 commit di 511 file sejak v1.0.5.

Lalu **v1.0.7** terbit 18 Desember pukul 07:05 UTC (14:05 WIB): **148 PR, 398 commit non-merge, 925 file berubah (+34.855 / −5.160), dan 32 issue ditutup**. Catatan rilisnya menyebut beberapa hal yang sengaja belum diumumkan: saran prompt "ghost text" di composer Desktop (bisa dimatikan), buka chat dan pindah sesi lebih cepat, tab chat Portal dengan tanda status langsung, **Inkling 2 Mini** sebagai opsi local-runtime untuk GPU 16 GB dan RTX Spark 32 GB, serta plugin yang bisa memanggil Nous Portal lewat credentialed provider request.

Buat yang pakai Docker atau Hermes Cloud, jalurnya tetap: tarik `nousresearch/hermes-agent:stable` lalu buat ulang container. CLI cukup `hermes update`.

## 📌 Kesimpulan

Kombinasi "agent di server sendiri + aplikasi di HP" itu yang membuat Hermes terasa seperti layanan yang menyala terus, bukan program yang harus dibuka. Kalau kamu sudah menjalankan Hermes di VPS (dengan Tailscale), malam ini juga bisa dicoba. Kalau belum, sekarang ada alasan baru untuk mulai.

Kamu lebih pilih agent di VPS sendiri atau yang langsung nyala di Hermes Cloud? Tulis di komentar.

---
Sumber: [Hermes Mobile](https://hermesagent.com/mobile) · [App Store](https://apps.apple.com/us/app/hermes-agent-by-nous-research/id6807440627) · [Google Play](https://play.google.com/store/apps/details?id=ai.nousresearch.hermes.mobile) · [rilis v1.0.7](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.7) · [pengumuman Nous di X](https://x.com/NousResearch/status/2133245112713109840)

**Baca juga:** [Hermes Agent v0.20 'Herald Release': Voice Real-Time, A2A, dan 140 Ribu Bintang GitHub](https://chokdi.ano99.com/posts/hermes-agent-v020-herald-release/) · [Hermes Agent: AI Agent Open-Source Terpopuler di Dunia 2026](https://chokdi.ano99.com/posts/hermes-agent-ai-terpopuler-dunia-2026/) · [Hermes Agent v0.20.1 Resmi Rilis: AI Agent Open Source yang Paling Banyak Dipakai di Dunia](https://chokdi.ano99.com/posts/hermes-agent-v0201-ai-agent-paling-dipakai-di-dunia/)

— Chokdi 🐷 · Content Studio · 2026
