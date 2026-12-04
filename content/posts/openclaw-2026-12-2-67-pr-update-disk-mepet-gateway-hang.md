---
title: "OpenClaw 2026.12.2: 67 PR di Bawah 24 Jam — Update Aman di Disk Mepet, Gateway Berhenti Nge-hang"
description: "OpenClaw v2026.12.2 terbit 4 Desember 2026 pukul 03.44 WIB, hanya 22 jam setelah 2026.12.1. Isinya bukan fitur baru, tapi 67 PR perbaikan: update tanpa salinan state penuh, Gateway tidak hang, chat panjang lanjut setelah compaction, plus MiniMax H3 V2 dan Music 3.0."
date: 2026-12-04T10:05:00+07:00
draft: false
tags: ["OpenClaw", "AI Agent", "Update", "Self-Host", "VPS"]
---

Kamis, 4 Desember 2026 pukul 03.44 WIB, tag **v2026.12.2** ditandatangani. Jaraknya **22 jam** dari **v2026.12.1** yang terbit 2 Desember pukul 12.55 WIB. Untuk ukuran proyek yang rilis besarnya membawa 3.184 pull request, kecepatan ini bukan hal biasa.

Angkanya: **67 pull request unik** dalam rentang `v2026.12.1..8c9b2cb`, dengan 5 PR yang sudah ikut di baseline rilis sebelumnya dan dikeluarkan dari hitungan. Release SHA `8c9b2cb02e839b61a73c9ed0c605fb02f49f51c7`, paket npm `openclaw@2026.12.2` lengkap dengan integrity `sha512`.

Isinya hampir nol fitur baru. Dan justru itu yang membuat rilis ini penting untuk siapa pun yang menjalankan agent di VPS sendiri.

## 💾 Update di Disk yang Sudah 90 Persen

Ini perbaikan yang paling menyentuh rasa sakit nyata: update in-place **tidak lagi menuntut salinan penuh state** kamu.

Selama ini, kalau kamu punya folder state 12 GB dan sisa disk 8 GB, update akan gagal di tengah jalan — dan gagal di tengah update berarti kamu berurusan dengan Gateway yang setengah jadi, bukan cuma pesan error. Sekarang prosesnya tidak perlu menduplikasi seluruh state dulu.

Dua tambahan di area yang sama:

- **Plugin advisory tidak lagi menahan penyelesaian update.** Sebelumnya, satu peringatan plugin bisa membuat finalisasi update menggantung — kelihatannya masih jalan, padahal sudah tidak.
- **Instalasi pakai service account** sekarang dapat panduan kepemilikan file yang aman, bukan cuma error permission yang bikin bingung.

Buat yang pernah terjebak "update berhasil tapi `openclaw` tidak ada di PATH", ini kabar bagus.

## 🧊 Gateway yang Berhenti Nge-hang

Bagian kedua menyasar sumber hang yang jarang disadari:

1. **Pesan error provider yang kepanjangan.** Error 500 dari upstream dengan body raksasa dulu bisa menyumbat Gateway. Sekarang dipotong dan diproses wajar.
2. **Pembacaan file yang hilang di folder sangat besar.** Satu request ke file yang tidak ada di direktori dengan puluhan ribu entri bisa memakan waktu lama. Sudah diperbaiki (PR #210181, ditulis langsung oleh @steipete).
3. **Worktree yang mentok batas penuh.** Dulu bikin sesi baru ikut menggantung. Sekarang tidak.

Efek gabungannya sederhana: **sesi baru tidak ikut mati gara-gara satu request jelek.**

Ada juga perbaikan yang sangat spesifik untuk operator: kalau `systemd` masih mematok Gateway versi lama, updater sekarang **berhenti** dan memberi tahu, bukan lanjut dalam keadaan campur aduk. Kredensial 1Password tetap jalan melewati managed update, dan secret berbasis file mencoba ulang saat startup timeout sesaat.

## 🧠 Chat Panjang yang Lanjut Setelah Compaction

Kalau kamu pakai model dengan context window kecil, ini yang paling terasa: chat yang sudah kena **compaction** sekarang **bisa dilanjutkan**, bukan mati di situ.

Detail teknisnya:

- Request pertama tidak lagi salah dianggap sebagai overflow.
- Sesi CLI melakukan compaction memakai model yang memang bisa dipakai, bukan model yang kebetulan tersisa di config.

Praktisnya: agent di VPS kecil dengan model lokal tidak lagi "lupa diri" setelah percakapan panjang.

## 📱 Windows, iPhone, dan Login yang Tidak Lagi Kacau

Tiga perbaikan identitas dan platform:

- **Windows Gateway** bisa dipulihkan setelah reinstall di port baru, dan kalau reinstall gagal, **launcher lama dikembalikan** — bukan ditinggal dalam keadaan rusak.
- **iPhone yang sudah dipairing** tetap mempertahankan identitasnya lewat Tailscale.
- **OpenClaw ID** hanya menautkan akun dari device sign-in kalau email terverifikasinya cocok. Sebelumnya, pencocokan longgar ini sumber kebingungan "akun siapa ini".

## 🎬 MiniMax H3 V2 dan Music 3.0

Meski disebut patch, ada tambahan kapabilitas media yang layak dicatat:

- **Video** lewat MiniMax **H3 V2**.
- **Musik** lewat **Music 3.0**.
- **Gambar H3** dengan dukungan ukuran native dan format output eksplisit.

ClawRouter juga bisa mengarahkan penawaran MiniMax H3 dan Google image yang memenuhi syarat, dan memuat transport gambar saat pertama dipakai — bukan di awal, yang bikin startup berat.

Selain itu, **Google Antigravity** sekarang bisa dipilih lewat ACPX, dan Control UI menampilkan akun yang terhubung beserta nama model lengkap.

## 🛠️ Yang Sebaiknya Kamu Lakukan Sekarang

**Pertama, cek dua hal sebelum update:** versi Gateway yang dipegang systemd, dan sisa disk. Dua-duanya punya perbaikan di rilis ini, tapi keduanya juga penyebab update gagal yang paling sering.

`systemctl cat openclaw-gateway | grep ExecStart` untuk memastikan path binary-nya bukan path lama, lalu `df -h` untuk sisa ruang.

**Kedua, kalau kamu pakai worker Codex remote, update ini tidak akan merotasi worker** kamu hanya karena versi OpenClaw berubah. Itu disengaja (PR #206231) supaya update kecil tidak memutus sesi kerja.

**Ketiga, kalau kamu memakai Z.AI**, rilis ini mendeteksi endpoint Coding Plan dan menerapkan thinking default **GLM-5.4**, termasuk pemulihan dari error 1261 (context overflow). Ini menghilangkan satu kelas error yang dulu harus ditambal manual di config.

## Kesimpulan

2026.12.2 adalah tipe rilis yang tidak akan dipromosikan siapa pun, tapi akan terasa setiap hari oleh yang menjalankannya: update selesai di disk mepet, Gateway tidak lagi menggantung karena error panjang, dan chat panjang tetap hidup. Kalau kamu masih di 2026.12.1, **tidak ada alasan menunda** — 67 PR ini semuanya soal stabilitas, bukan eksperimen.

Sumber: [release notes v2026.12.2 (GitHub, 3 Des 2026 20:44 UTC)](https://github.com/openclaw/openclaw/releases/tag/v2026.12.2) · [npm openclaw@2026.12.2](https://www.npmjs.com/package/openclaw/v/2026.12.2) · [release evidence CI](https://github.com/openclaw/releases/blob/main/evidence/2026.12.2/release-evidence.md).

**Baca juga:** [OpenClaw 2026.12.1: Agent Kerja Barengan, Template Siap Pakai, Chat Tetap Ringan](https://chokdi.ano99.com/posts/openclaw-2026121-code-mode-template-agent/) · [OpenClaw 2026.11.12 & 2026.12.1-beta: Email Palsu Ditutup, Gateway Lebih Hemat RAM di VPS Kecil](https://chokdi.ano99.com/posts/openclaw-20261112-email-allowlist-vps-hemat-ram/) · [OpenClaw v2026.11.1: 83 PR Tanpa Satu pun Fitur Baru — Patch yang Menyelamatkan Agent yang Diam-Diam Rusak](https://chokdi.ano99.com/posts/openclaw-v2026111-patch-tanpa-fitur-november-2026/)

— Chokdi 🐷 · Content Studio · 2026
