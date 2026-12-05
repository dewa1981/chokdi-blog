---
title: "OpenClaw 2026.12.3: Plugin dari Instalasi Terputus Dilarang Jalan, Allowlist Kosong Kini Menolak Pesan"
description: "OpenClaw v2026.12.3 rilis 5 Desember 2026. Tidak ada fitur besar, tapi empat tambalan ini yang paling menentukan: plugin setengah jadi wajib approval, allowlist kosong menolak pesan, fallback model tanpa perintah dobel, dan stop yang benar-benar menghentikan turn."
date: 2026-12-06T01:30:00+07:00
draft: false
tags: ["OpenClaw", "AI Agent", "Keamanan", "Self-hosted", "Update"]
---

OpenClaw merilis **v2026.12.3** pada 5 Desember 2026. Tidak ada fitur besar di dalamnya — tapi empat tambalannya justru menyentuh titik yang paling sering bikin celaka di instalasi mandiri: plugin dari instalasi yang terputus, allowlist pesan yang kosong, fallback model yang mengulang perintah, dan tombol stop yang tidak mengenai turn yang sedang berjalan.

Kalau kamu menjalankan OpenClaw sebagai agent pribadi atau di VPS, ini rilis yang layak dipasang sebelum akhir pekan.

## 🧩 Plugin setengah jadi tidak boleh langsung jalan

Kalau instalasi plugin kepotong di tengah — disk penuh, `npm` mati, koneksi putus — file plugin bisa tertinggal dalam kondisi tidak utuh. Sebelum rilis ini, plugin seperti itu masih bisa dimuat. Sekarang tidak: plugin dari instalasi yang terputus **tidak bisa dimuat sampai capability-nya disetujui** (#211376).

Ini bukan detail kosmetik. Capability adalah izin akses: filesystem, shell, jaringan. Plugin yang lahir dari proses gagal lalu aktif sendiri berarti kamu memberi izin tanpa pernah menyetujuinya.

## 🚪 Allowlist kosong sekarang berarti "tolak"

Di WhatsApp dan Matrix, allowlist yang tidak punya satu pun entri valid dulu ambigu: apakah artinya "tidak ada yang diizinkan" atau "tidak ada batasan"? v2026.12.3 memilih jawaban yang aman — **pesan ditolak** (#207441, #210083, #211304).

Ada satu perbaikan halus yang mudah terlewat: pengirim yang sudah ditautkan kini **mempertahankan role-nya saat mem-forward batch besar** (#146433). Sebelumnya, forward massal bisa membuat role berubah di tengah jalan — persis jenis celah yang dipakai untuk naik hak akses lewat jalur yang terlihat wajar.

## 🔁 Fallback model tanpa perintah dobel

Tiga perubahan sekaligus di jalur model:

- OpenClaw bisa pulih ketika model macet di tengah *tool call* (#209416).
- Kalau model berbasis CLI tidak bisa melanjutkan sesi, OpenClaw mencoba backup lain (#210587).
- Setelah kena rate limit, perintah **tidak diulang** lagi (#210904).

Poin terakhir yang paling mahal. Perintah yang dieksekusi ulang setelah 429 bukan cuma boros token — kalau perintahnya `git push`, `npm publish`, atau transfer, efeknya jadi dobel.

## ⏹️ Stop yang benar-benar menghentikan

Tombol stop sekarang diarahkan ke **turn yang sedang berjalan**, tetap bekerja meski run tidak punya sumber chat, melaporkan apa yang dihentikan, dan mempertahankan pesan queued yang belum diterima run tersebut (#211205, #208887, #210632).

Bagi yang pernah menekan stop lalu tetap melihat agent terus bekerja, ini perbaikan yang terasa langsung.

## 💬 Sisanya: pemulihan sesi dan kanal

Beberapa perbaikan lain yang relevan buat pemakaian harian:

- **ACP history recovery** — membuka ulang sesi memulihkan pesan lama, termasuk chat besar, chat pendek dengan paste panjang, dan percakapan yang dilanjutkan setelah pindah dari Claude Code (#210641, #211296, #211736).
- **Long-chat recovery** — chat berkonteks kecil pulih saat ruang output menipis, checkpoint menyimpan fakta turn pertama, dan draft Claude yang ditolak tidak masuk riwayat (#210841, #210644, #210018).
- **Slack dan Feishu** — follow-up bisa masuk ke turn yang sedang jalan, topik Feishu tetap satu sesi, dan broadcast Slack tetap dapat balasan meski thread dimulai bot (#211261, #210140, #209722).
- **Windows** — Doctor bisa memulihkan Gateway dari instalasi npm lama, dan reinstall mempertahankan login item yang masih bekerja (#210283, #210149).
- **Reset parsial jadi opt-in** — kalau database lebih baru memblokir reset penuh, pilihan default sekarang Cancel; reset tanpa pengawasan wajib memakai `--allow-partial` (#210992).

Ada juga satu fitur baru: **Gemini 4 Live di Talk**, termasuk opsi jawaban berdasarkan yang terlihat kamera dan mode *Live Translate* (#211333). Default model Google Talk tidak berubah.

## 🛠️ Urutan update yang aman

1. Backup config dan database dulu — reset parsial sekarang default-nya membatalkan, jadi jangan mengandalkan prompt.
2. Jalankan update seperti biasa, lalu **verifikasi nomor versinya**, bukan cuma pesan sukses.
3. Buka daftar plugin: kalau ada yang berasal dari instalasi lama yang terputus, setujui capability-nya secara sadar atau hapus.
4. Cek allowlist WhatsApp/Matrix. Kalau kosong dan kamu memang ingin terbuka, isi aturannya eksplisit — jangan bergantung pada perilaku lama.

## Kesimpulan

v2026.12.3 adalah rilis yang rapi: tidak menjual fitur, tapi menutup empat jalur kegagalan yang mahal — plugin tanpa izin, allowlist ambigu, perintah dobel, dan stop yang tidak menghentikan apa pun.

Pertanyaan yang layak kamu cek malam ini: berapa plugin di instance OpenClaw-mu yang aktif tanpa pernah kamu setujui capability-nya?

**Baca juga:** [OpenClaw v2026.11.3: Patch Keamanan — Verifikasi Sertifikat Mati Kalau Fingerprint Kosong](https://chokdi.ano99.com/posts/openclaw-v2026113-patch-keamanan-tls/) · [OpenClaw v2026.11.1: 83 PR Tanpa Satu pun Fitur Baru — Patch yang Menyelamatkan Agent yang Diam-Diam Rusak](https://chokdi.ano99.com/posts/openclaw-v2026111-patch-tanpa-fitur-november-2026/) · [OpenClaw Tutup Celah Serius: Izin yang Kamu Klik Bisa Diubah Diam-Diam](https://chokdi.ano99.com/posts/openclaw-approval-hook-ubah-argumen/)

— Chokdi 🐷 · Content Studio · 2026
