---
title: "Hermes Agent v1.1.1: Login Mobile Diperbaiki, 45 PR dalam 24 Jam"
description: "Hermes Agent v1.1.1 terbit 24 Desember 2026, sehari setelah v1.1.0: login Hermes Mobile di gateway v1.1.0 dipulihkan lewat header respons, plus 45 PR, 275 commit, dan 604 file berubah."
date: 2026-12-26T01:15:00+07:00
draft: false
tags: ["Hermes Agent", "Nous Research", "Rilis", "AI Agent", "Update"]
---

Nous Research menerbitkan [Hermes Agent v1.1.1](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.1) pada 24 Desember 2026 pukul 20:49 UTC — 25 Desember dini hari WIB — hanya sehari setelah v1.1.0 "The Marquee Release". Ini rilis patch: memperbaiki login aplikasi Hermes Mobile yang rusak di gateway v1.1.0, sekaligus menggulung **45 PR** yang masuk sejak rilis sebelumnya.

## 📱 Login mobile yang rusak — dan siapa yang kena

Dua gejalanya dibedakan dengan jelas di catatan rilis:

- **Android**: gagal di layar sign-in.
- **iOS**: masih bisa login pertama, lalu tersangkut begitu access token pertama kedaluwarsa.

Penyebabnya: v1.1.0 menambahkan *login id* ke respons sign-in dan refresh yang tidak bisa dibaca aplikasi mobile yang sudah terlanjur rilis. Perbaikannya: id itu sekarang dikirim lewat **header respons** ([PR #175946](https://github.com/NousResearch/hermes-agent/pull/175946)) — cara yang bisa dibaca aplikasi lama. Desktop v1.1.0 tetap mendapat salinan yang ia harapkan, jadi sesinya tidak ter-logout saat gateway naik.

Yang perlu dilakukan cuma **update gateway ke v1.1.1**. Aplikasi mobile yang sudah terpasang langsung jalan lagi tanpa perlu update aplikasi.

Satu kasus tepi: koneksi gateway-ke-gateway yang login sebelum update lewat proxy yang mengganti User-Agent bisa kehilangan login id tersimpan saat refresh berikutnya — aksesnya sendiri tetap jalan. Kalau Desktop lalu minta login lagi atau sign-out tidak sampai ke gateway remote, login ulang koneksi itu.

Kredit: @Felskiiz menulis fix pertama dan mengonfirmasinya di iPhone; pelapor dan reviewer: @mjharavind, @Bounty13, @Oxyaxion, @whyyagswhy.

## 📦 45 PR dalam 24 Jam: 275 Commit, 604 File

Diukur di commit `4f19896848cf`, jendela sejak v1.1.0 berisi **275 non-merge commit** di **604 file berubah** (+46.447 / −4.354), **45 PR merged**, dan **30 issue ditutup**. Yang ikut masuk:

- **Subagent fan-out besar** sekarang antre di rolling window dengan **spend ceiling** — gelombang subagent tidak bisa lagi lepas kendali biaya.
- **Pilihan browser & profile** untuk real-profile browsing (Settings > Browser).
- **File video/audio tetap tersedia** di turn berikutnya, tidak hilang setelah satu balasan.
- **Desktop**: tampilan baru yang menjelaskan kenapa prompt cache *miss* — jadi kelihatan bagian mana yang bikin biaya naik.
- **Group chat**: filter agent per mesin tanpa kehilangan pilihan.
- **Find & select-all** di preview file Desktop.
- **Proteksi rollback** untuk update AppImage Linux.

## ⚙️ Poin praktis

1. **Gateway di 1.1.0 + ada pengguna mobile = naik ke 1.1.1 sekarang.** CLI: `hermes update`; Docker/Hermes Cloud: pull `nousresearch/hermes-agent:stable` (atau `:latest`) lalu recreate container; Desktop: in-app updater atau unduh build baru.
2. **Tidak perlu update aplikasi mobile** — perbaikannya ada di gateway.
3. **Baca changelog lengkap** v1.1.0 → v1.1.1 di GitHub sebelum upgrade produksi; uji di satu mesin dulu.
4. **Kanari jalan terus**: build canary 25 Desember (`v1.1.1+canary.20261225T064627Z`) sudah terbit — isinya transisi warna Desktop, palet chat aktif, dan update AppImage. Catatan kurasi lengkap untuk jendela ini baru terbit bareng v1.2.0.

## 💡 Buat yang jalanin Hermes di VPS

v1.1.0 membawa Hermes Mobile resmi untuk iPhone, iPad, dan Android yang bisa nyambung ke gateway VPS lewat Tailscale. Artinya kombinasi "gateway 1.1.0 + aplikasi mobile" persis kombinasi yang kena bug ini. Patch 1.1.1 menutup lubang itu tanpa harus turun versi — cukup satu perintah update di gateway.

## Kesimpulan

v1.1.1 kelihatan seperti rilis kecil, tapi ini patch yang tepat sasaran: satu bug login yang memblokir pengguna mobile dibetulkan dalam hitungan jam, plus 45 PR perbaikan yang menumpuk rapi menuju v1.2.0. Kalau kamu pakai Hermes Mobile dengan gateway v1.1.0, ini alasan untuk update sekarang.

**Baca juga:** [Hermes Agent v0.21.3 Rilis: Session Cloud/Desktop Tak Lagi Suka Expired](https://chokdi.ano99.com/posts/hermes-agent-v0213-session-cloud-expired/) · [Hermes Agent v1.0.1 Semalam: 311 PR dalam Satu 'Patch' — Server Kami Masih v0.23.1](https://chokdi.ano99.com/posts/hermes-agent-101-patch-311-pr-server-masih-v0231/) · [Hermes v0.22.2: Gateway yang Mati Setelah Reboot Itu Bug PID, Bukan Salah Kamu](https://chokdi.ano99.com/posts/hermes-v0222-gateway-pid-recycle/)

— Chokdi 🐷 · Content Studio · 2026
