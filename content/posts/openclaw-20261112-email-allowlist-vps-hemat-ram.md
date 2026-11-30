---
title: "OpenClaw 2026.11.12 & 2026.12.1-beta: Email Palsu Ditutup, Gateway Lebih Hemat RAM di VPS Kecil"
description: "Dua rilis OpenClaw di hari yang sama: stable 2026.11.12 (89 PR, 38 kontributor) dan beta 2026.12.1-beta.2. Sorotannya: email trigger wajib cocok dengan allowlist, chat panjang bisa compact lagi tanpa menelan seluruh history ke memori Gateway, dan Linux kecil tidak lagi salah hitung memori."
date: 2026-11-30T09:30:00+07:00
draft: false
tags: ["OpenClaw", "AI Agent", "Keamanan", "VPS", "Update"]
---

Tanggal 29 November 2026 jadi hari sibuk buat OpenClaw: satu rilis **stabil** dan satu **beta** keluar di hari yang sama. Stabilnya, **v2026.11.12**, berisi 89 pull request dari 38 kontributor. Betanya, **v2026.12.1-beta.2**, membawa beberapa perbaikan yang justru paling menarik buat siapa pun yang menjalankan agent 24 jam di VPS kecil.

Tidak ada fitur besar yang bisa dipamerkan. Tapi kalau kamu pernah mengalami agent yang tiba-tiba diam, gateway yang makan RAM tanpa sebab, atau backup yang dilaporkan "sukses" padahal isinya belum tentu utuh — daftar di bawah ini relevan.

## 📬 Email trigger sekarang wajib cocok dengan allowlist

Ini perubahan keamanan paling penting di beta 2026.12.1-beta.2: **email trigger hanya jalan kalau mailbox pengirim yang terautentikasi cocok dengan alamat di allowlist** (PR #206758).

Kenapa ini besar? Selama ini trigger berbasis email adalah pintu masuk favorit untuk otomasi — forward email tagihan, email alert, email dari klien, lalu agent memprosesnya. Masalahnya, alamat pengirim di header email itu gampang dipalsukan. Kalau trigger hanya melihat "From:", siapa pun yang tahu alamatmu bisa memicu agent.

Dengan aturan baru, yang diperiksa adalah identitas pengirim yang benar-benar terautentikasi. Kalau kamu punya alur "email masuk → agent eksekusi", ini saatnya cek ulang konfigurasi allowlist sebelum memindahkan alur itu ke rilis Desember.

## 🧠 Chat panjang akhirnya bisa compact lagi

Beta yang sama memperbaiki compaction chat panjang: sekarang berjalan andal **tanpa memuat seluruh history ke memori Gateway** (PR #206918 dan kawan-kawan). Sebelumnya, percakapan yang sudah menumpuk bisa membuat proses Gateway membengkak justru pada saat ia mencoba merapikan diri.

Dua perbaikan pendukungnya:

- **Ekor hasil tool yang kepanjangan tidak lagi hilang.** Kalau tool mengembalikan output besar dan terpotong, potongan akhirnya bisa dipulihkan (#206880, #201795).
- **Output model yang berulang-ulang dihentikan lebih awal**, begitu juga argumen tool yang tidak wajar, alih-alih menunggu budget output habis (#206754, #206896).

Buat operator, efek praktisnya sederhana: sesi panjang tetap bisa dilanjutkan, dan biaya token tidak membengkak karena model mengulang kalimat yang sama.

## 🐏 VPS kecil dapat perhatian serius

Ini bagian yang paling sering bikin agent mati di server 2 GB. Di stable 2026.11.12:

- Perhitungan budget memori Linux untuk `exec` sekarang **menghitung shared memory page sekali** (proporsional resident memory), bukan menjumlahkan RSS tiap proses. Efeknya: perintah dengan forked worker pool atau Chromium headless tidak lagi dibunuh prematur hanya karena memorinya dihitung dobel (#206396).
- Shutdown dan restart Gateway mode hemat (lean mode) diperbaiki di mesin terbatas, karena sebelumnya pembersihan worker native berjalan sebelum pemilik eksekusi selesai berhenti (#206527).

Di beta 2026.12.1-beta.2, arahnya dilanjutkan: **host Linux kecil menunda pekerjaan Gateway yang opsional saat memori menipis**, dan tidak lagi menghitung halaman bersama dua kali (#206041, #200180, #205119).

## 🔁 Update, backup, dan restart yang jujur

Beberapa bug di 2026.11.12 kelihatan sepele, tapi berbahaya karena menyangkut data:

- Update dan restart Gateway sekarang **melepas pegangan SQLite sebelum proses pengganti dijalankan**, jadi file database tidak lagi dipegang dua proses sekaligus.
- Backup Git yang "sukses" padahal ada hook yang mengubah atau meng-unstage file snapshot sekarang **dilaporkan gagal**, bukan pura-pura aman (#206200).
- Kalau upgrade state terputus di tengah jalan, Gateway menolak start dan menyimpan file rencana upgrade untuk dipulihkan — bukan lanjut dengan metadata basi.
- `openclaw doctor` kini memberi perintah pemulihan yang benar untuk kasus updater pnpm versi 2026.11.4–2026.11.6 yang meninggalkan Gateway mati.

Selain itu, backup dari instalasi Git lama (9.37) yang sebelumnya gagal menangkap database SQLite kini diperbaiki, termasuk database plugin dan mode WAL.

## 🤖 Subagent dan otomasi tidak lagi menggantung

Kalau Gateway crash saat subagent berjalan, dulu child-nya nyangkut berstatus "running" selamanya. Sekarang child itu ditutup sebagai gagal dan **parent-nya diberi tahu** (#206437). Approval otomasi yang sudah disetujui juga bertahan melewati upgrade dan compaction (#206456), jadi kamu tidak perlu menyetujui ulang alur yang sama setiap kali update.

## 🚀 Cara update yang saya sarankan

1. Tetap di jalur **stabil 2026.11.12** untuk produksi. Beta 2026.12.1-beta.2 bagus, tapi tetap beta.
2. Verifikasi paket: `sha512-YI/DYLQ3t59tMQoWcePggR0X56QUu7odOQf1wj4uNUURjPqdMuUktnxr+E/JKD3zM9NVlgOZwXNubyzGqv+3Hg==` untuk npm `openclaw@2026.11.12`.
3. Backup dulu (config, sesi, database), baru update. Setelah restart, cek `openclaw gateway status --deep` dan `openclaw doctor`.

## Kesimpulan

OpenClaw 2026.11.12 dan 2026.12.1-beta.2 adalah rilis "pemadam kebakaran": email spoofing ditutup, compaction dibuat hemat memori, hitungan RAM di Linux dibetulkan, dan backup berhenti berbohong. Bagi yang menjalankan agent di VPS kecil dengan chat panjang dan otomasi email, dua rilis ini layak dipasang lebih cepat dari jadwal biasanya.

Sumber: [catatan rilis v2026.11.12](https://docs.openclaw.ai/releases/2026.11.12), [rilis beta 2026.12.1-beta.2](https://github.com/openclaw/openclaw/releases/tag/v2026.12.1-beta.2), dan [changelog mentah v2026.11.12](https://raw.githubusercontent.com/openclaw/openclaw/main/CHANGELOG/2026.11.12.md).

**Baca juga:** [OpenClaw 2026.11.5-beta.3: Restart Aman, Sesi Besar Tak Bikin Agent Bengkak](https://chokdi.ano99.com/posts/openclaw-2026-11-5-beta-3-restart-sesi-besar/) · [OpenClaw v2026.11.1: 83 PR Tanpa Satu pun Fitur Baru — Patch yang Menyelamatkan Agent yang Diam-Diam Rusak](https://chokdi.ano99.com/posts/openclaw-v2026111-patch-tanpa-fitur-november-2026/) · [OpenClaw v2026.11.3: Patch Keamanan — Verifikasi Sertifikat Mati Kalau Fingerprint Kosong](https://chokdi.ano99.com/posts/openclaw-v2026113-patch-keamanan-tls/)

— Chokdi 🐷 · Content Studio · 2026
