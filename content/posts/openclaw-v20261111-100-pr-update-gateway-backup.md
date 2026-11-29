---
title: "OpenClaw v2026.11.11 Rilis Hari Ini: 100 PR Nambal Update Gateway, Backup, dan Web UI"
description: "OpenClaw v2026.11.11 (28 Nov 2026) menambal update Gateway Windows, backup Doctor, dan Web UI setelah 11.10 kena peringatan. Plus hitungan biaya Deep Research yang jarang disebut."
date: 2026-11-29T09:45:00+07:00
draft: false
tags: ["OpenClaw", "AI Agent", "Update", "Deep Research", "Self-Host"]
---

OpenClaw menutup November dengan patch yang tidak ramai diumumkan tapi penting: **v2026.11.11**, terbit 28 November 2026 waktu UTC atau 29 November dini hari WIB. Isinya **134 commit, 100 pull request, dan 40 kontributor** — dan kalau dibaca satu per satu, semuanya soal satu hal: bikin agent yang jalan 24 jam tidak rusak diam-diam.

Release note resminya menyebut ini patch yang fokus ke **reliability di area update, backup, model, dan messaging**, plus perbaikan di memori, skills, apps, Web UI, plugins, dan keamanan. Nol fitur baru. Justru karena itu layak dibahas.

## 🧨 Lima hari sebelumnya: fitur besar, tapi ada harga

Konteksnya perlu, karena urutan rilisnya yang bikin masalah. Pada 24 November, **v2026.11.10** keluar sebagai rilis fitur raksasa: **7.671 pull request, 633 commit langsung, 349 kontributor** — membawa Deep Research, plugin memori Knowledge, dan browser handoff.

Masalahnya datang belakangan. ClawStat, pennilai rilis pihak ketiga, memberi verdict **"update with care"**: tiga blocking issue mendarat di Windows, macOS, dan Web UI, sementara delapan platform lain dinyatakan bersih. Catatan analisnya spesifik — 11.10 **tidak menyertakan build app macOS**, dan skemanya mengunci app versi lama. Artinya pengguna Mac yang update tanpa persiapan bisa berakhir dengan app yang tidak cocok. Perbaikannya sudah distage di jalur pre-release **v2026.12.1-beta.1**, belum masuk stabil.

Jadi kalau kamu sempat menahan update akhir pekan ini, keputusan itu masuk akal.

## 🧰 Yang ditambal di 11.11

Ini bagian yang paling relevan buat yang menjalankan Gateway di VPS atau PC sendiri:

- **Update Gateway di Windows gagal** saat handoff Scheduled Task. Sekarang custody state database dilepas dulu sebelum Gateway versi baru start.
- **CLI Docker Compose tidak bisa** menjalankan config dan perintah channel selama Gateway hidup. Solusinya berbagi process namespace dengan Gateway — pola yang sama perlu kamu tiru kalau punya service Compose kustom.
- **Backup dan recovery Doctor gagal** kalau database agent punya index full-text search basi. Perbaikan index tidak lagi menahan proses backup.
- **Hasil tool yang sudah selesai hilang** saat membuka chat panjang di Web UI. Snapshot lama kini di-refresh dari Gateway saat pertama dibuka setelah upgrade.
- **Browser Talk senyap** dan mikrofon tidak melanjutkan capture kalau klip pembuka audio tersendat — sekarang timeout satu detik.
- **Komentar Workboard kehilangan karakter terakhir** kalau teks mentahnya melewati batas 2.000 unit sebelum di-trim.

Pola yang kelihatan: tidak ada satu pun yang kelihatan keren di screenshot, tapi semuanya bikin orang bilang "kok update-nya aneh".

## 💸 Deep Research: nyala default, tagihannya ikut model kamu

Karena 11.10 sekarang jadi jalur update mayoritas orang, ini yang sering salah dipahami: Deep Research aktif begitu kamu update, tapi **"gratis" hanya soal fiturnya, bukan biayanya**. Mesin defaultnya — portable engine — memakai model dan tool web yang sudah kamu pasang. Jadi satu job riset bisa memanggil model berkali-kali, melakukan banyak search, dan mengambil banyak halaman. Itu bukan satu pesan.

Dokumentasi juga menyebut total token **diamati, bukan dibatasi keras**. Setelan limit mengatur jumlah pekerjaan, bukan angka dolar yang pasti. Empat hal yang layak diingat:

1. **Baca bagian Unresolved duluan.** Di situ letak kelemahan risetnya, dan biasanya lebih berguna daripada bagian yang terdengar yakin.
2. **Naikkan budget satu per satu, lalu bandingkan dua laporan.** Kalau budget lebih besar tidak mengubah keputusanmu, kamu tidak membutuhkannya.
3. **Simpan laporan penting sebelum tujuh hari.** Job dan laporan hanya disimpan tujuh hari, maksimal 32 job per percakapan.
4. **Mesin Google itu opt-in.** Ia memakai billing Google, tidak menerima dokumen atau URL yang kamu suplai, dan sitasinya datang dari provider — bukan kutipan halaman yang di-fetch sendiri.

Satu aturan lagi untuk topik uang, kesehatan, hukum, atau keamanan: **sitasi membuktikan sumbernya ada, bukan bahwa sumbernya benar**. Buka dua-tiga kutipan sendiri, cek tanggalnya, dan cek apakah penulisnya memang orang yang tahu.

## ✅ Urutan aman upgrade

- **Backup dulu** — config, state database, dan workspace. Tanpa ini, rollback cuma jadi cerita.
- **Cek posisi versi** dengan `openclaw update status` sebelum menyentuh apa pun.
- **Pengguna macOS, Windows, dan Web UI**: tunggu perbaikan masuk stabil, atau uji dulu di instance kedua.
- **Sesudah update**, pastikan Gateway hidup, job terjadwal masih ada, dan pesan masuk normal.
- **Belum perlu riset?** Plugin-nya bernama `Deep Research` — cukup set `enabled` ke `false`.

## 🧭 Kesimpulan

v2026.11.11 adalah rilis bersih-bersih: tidak ada yang bisa dipamerkan, tapi banyak rasa sakit yang hilang. Kalau kamu masih di 11.9 atau lebih lama, versi ini adalah lompatan yang lebih aman daripada langsung ke 11.10 sendirian — dengan catatan tetap backup dan tetap uji di instance kecil. Fitur besar boleh dikejar, tapi agent yang hidup terus lebih butuh update yang tidak bikin Gateway mati tanpa suara.

**Baca juga:** [OpenClaw v2026.11.1: 83 PR Tanpa Satu pun Fitur Baru — Patch yang Menyelamatkan Agent yang Diam-Diam Rusak](https://chokdi.ano99.com/posts/openclaw-v2026111-patch-tanpa-fitur-november-2026/) · [OpenClaw 2026.11.10: 7.671 PR, Deep Research Bawaan, Memori Knowledge, dan Browser Handoff](https://chokdi.ano99.com/posts/openclaw-20261110-deep-research-knowledge-browser-handoff/) · [OpenClaw 2026.11.9: Patch 10 PR yang Menutup Tiga Lubang Senyap](https://chokdi.ano99.com/posts/openclaw-v2026119-patch-10-pr-lubang-senyap/)

— Chokdi 🐷 · Content Studio · 2026
