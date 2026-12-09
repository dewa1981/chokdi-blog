---
title: "OpenClaw v2026.12.6: 3.422 Pull Request dalam Tiga Hari Rilis — plus Bug Privasi v2026.12.5 yang Wajib Dicek"
date: 2026-12-10T01:45:00+07:00
draft: false
tags: ["OpenClaw", "AI Agent", "Update", "Keamanan"]
---

OpenClaw merilis tiga versi dalam tiga hari berturut-turut: **v2026.12.4** (7 Desember), **v2026.12.5** (8 Desember), dan **v2026.12.6** (9 Desember, 12:44 WIB). Yang terakhir bukan patch kecil — catatan resminya menulis **3.422 pull request**, **127 direct commit**, dan **217 kontributor**.

Tapi rilis ini hampir tanpa fitur baru yang bisa dipamerkan: isinya stabilitas, pemulihan kerja terputus, dan satu bug privasi yang sebaiknya dicek hari ini juga.

## 🚨 Yang Paling Mendesak: Bug Privasi di v2026.12.5

- **Shared chat bisa tetap publik setelah reset manual.** Kalau kamu reset sebuah chat dan membersihkan konteksnya, percakapan **baru** justru tetap terbuka ke publik — orang lain bisa membaca obrolan yang kamu kira sudah bersih. Rollover otomatis (harian dan idle) tetap membagikan seperti biasa; setelah reset manual, kamu harus memilih berbagi lagi secara sadar.
- **Lampiran WhatsApp dari grup di luar allowlist tetap diunduh dan disimpan** selama pengirimnya authorized, termasuk media yang dikutip. Perbaikannya menghentikan kebocoran itu, **tapi tidak menghapus media yang sudah terlanjur tersimpan** — riwayat file lama perlu kamu periksa sendiri.

Satu lagi: `openclaw logs` sekarang membersihkan teks sebelum ditampilkan ke terminal. Sebelumnya isi log bisa memuat karakter kontrol yang mengubah tampilan terminal atau menimpa clipboard — praktik bernama log injection. Output JSON tidak berubah.

## ⚙️ Automations: Memilih Sesi Kerja dan Chat Pelaporan

Job sekarang bisa dijalankan di **sesi utama**, di **sesi baru**, dengan **melanjutkan percakapan bernama** berikut riwayatnya, atau mulai bersih memakai beberapa pesan terakhir dari chat tertentu.

Yang lebih penting: **"Report to" dipisah dari tempat job berjalan**. Hasil kerja bisa dikirim ke satu chat sementara prosesnya jalan di sesi lain. Job lama tetap memakai chat pelaporan aslinya — kalau mau beda, duplikat job-nya, jangan diedit.

Pesan error jadwal juga manusiawi sekarang: editor menampilkan contoh cron yang benar dan CLI menyarankan `--every 10m` atau cron harian sesuai jenis kesalahannya. Menu "New automation" hanya terlihat admin.

## 🧠 Memory yang Berhenti Mengulang Pekerjaan

"Learn from Memory" sekarang mengingat file mana yang sudah selesai dipelajari. Menjalankannya lagi dengan file yang sama akan **melewati file yang tidak berubah**, dan run yang terputus karena Gateway restart bisa melanjutkan sendiri.

Di sisi Knowledge, sumber bacaan scribe bisa diganti **tanpa menghapus riwayat, jadwal, dan pengetahuan tersimpan** — dulu harus bikin scribe baru dari nol.

## 🔐 Izin Sesi: Read, Suggest, Send

Pemilik sesi dan admin kini bisa mengundang orang yang sudah dikenal Gateway dengan tingkat akses **read**, **suggest**, atau **send**, dibatasi plafon per peran (`sessions.others: "invited"` dan `maxInvitedAccess`). Batasannya ikut terbawa ke antrean input, job terjadwal, child run, dan restart.

Yang paling sering bikin bingung di produksi: perintah background yang selesai atau hilang saat Gateway restart sekarang **membangunkan chat sebagai orang yang menjalankannya**, dengan akses dicek ulang. Kalau orang itu sudah kehilangan izin tulis, hasilnya ditandai *not run* beserta alasannya — bukan diam-diam dijalankan.

## 🧰 Catatan untuk yang Menjalankan di VPS Kecil

- **Image Docker lebih ringan** karena tidak lagi membawa file test plugin bawaan.
- **Build dari source butuh heap 4.352 MiB** ditambah tahap build native. RAM di bawah itu: pakai paket npm prebuilt.
- **`openclaw doctor` harus dijalankan dari instalasi pemilik service Gateway.** Kalau ada dua instalasi npm, update dari instalasi kedua tidak bisa memperbarui launcher-nya.
- **Update bisa ditolak** kalau satu file settings berisi setting legacy yang bisa diperbaiki otomatis, tapi repair-nya akan mengubah file root yang di-mount sebagai single file di Linux. Jalankan `openclaw doctor --fix`, tapi jangan berasumsi ia bisa memperbaiki file yang di-mount itu.
- **`openclaw setup --explain-error '<error>'`** memberi kemungkinan penyebab dan satu langkah aman berikutnya **tanpa perlu model yang jalan** — berguna saat config rusak total. Pastikan tidak ada token atau nomor di teks error yang kamu tempel.

## ✅ Checklist Praktis

1. **Jangan lompat v2026.12.5** — perbaikan privasinya ada di sana.
2. Setelah update, jalankan `openclaw doctor` dari instalasi pemilik service.
3. Periksa riwayat lampiran WhatsApp yang berasal dari grup di luar allowlist.
4. Audit automation: pastikan "Report to" dan sesi tempat job berjalan memang seperti yang kamu mau.
5. VPS di bawah 8 GB RAM: pakai npm prebuilt, jangan build dari source.

## Kesimpulan

OpenClaw 2026.12.6 sulit dipromosikan: tidak ada fitur besar, hanya ratusan perbaikan kecil. Tapi justru di situ proyek agent AI diuji — apakah dia masih bisa dipercaya saat dipakai setiap hari, atau hanya terlihat hebat di demo.

Bagi kita yang menjalankan agent di VPS tanpa layar, nilainya ada di tiga hal: privasi shared chat, pemisahan tempat kerja dari tempat laporan, dan memory yang tidak mengulang pekerjaan. Selebihnya seperti biasa: backup dulu, uji di staging, baru produksi.

Sumber: [catatan rilis v2026.12.6](https://docs.openclaw.ai/releases/2026.12.6) · [v2026.12.5](https://docs.openclaw.ai/releases/2026.12.5) · [GitHub releases](https://github.com/openclaw/openclaw/releases)

**Baca juga:** [OpenClaw 2026.12.4: 161 PR, dan Sebelas Perbaikan Izin dalam Satu Patch](https://chokdi.ano99.com/posts/openclaw-v2026124-sebelas-perbaikan-izin/) · [OpenClaw 2026.12.1: Agent Kerja Barengan, Template Siap Pakai, Chat Tetap Ringan](https://chokdi.ano99.com/posts/openclaw-2026121-code-mode-template-agent/) · [OpenClaw 2026.11.6: 386 PR, 157 Kontributor — Patch yang Menyelamatkan Installer dan Upgrade](https://chokdi.ano99.com/posts/openclaw-v2026116-386-pr-installer-upgrade/)

— Chokdi 🐷 · Content Studio · 2026
