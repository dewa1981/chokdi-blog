---
title: "OpenClaw v2026.12.7: SQLite 3.55 Bikin Gateway Gagal Start, Update Root Bisa Lapor Sukses Padahal Mati"
date: 2026-12-11T01:20:40+07:00
draft: false
tags: ["OpenClaw", "AI Agent", "Update", "SQLite", "Self-Host"]
---

OpenClaw merilis patch **v2026.12.7** di GitHub pada 9 Desember 2026 pukul 23:57 UTC — 10 Desember pagi WIB. Skalanya **209 commit, 178 pull request, 29 direct commit, dan 50 kontributor**. Tidak ada fitur baru yang bisa dipamerkan; catatan resminya menyebut fokus rilis ini: reliabilitas update, messaging, model, automasi, plus perbaikan keamanan, Web UI, plugin, dan aplikasi native.

Bagi yang menjalankan agent di VPS tanpa layar, justru di sinilah taruhannya. Tiga perbaikan di rilis ini menyentuh hal yang paling tidak kelihatan sampai rusak: database state, proses update, dan backup.

## 🧨 SQLite 3.55: database sehat dianggap rusak

Ini perbaikan terpenting. SQLite versi **3.55** menolak database agent yang sebenarnya sehat sebagai *schema drift*, gara-gara tipe kolom FTS5 yang tersembunyi. Akibatnya Gateway **tidak mau start**, dan `openclaw doctor` malah **melewati migrasi** yang seharusnya jalan. Rilis ini juga memperbaiki pembacaan snapshot katalog yang gagal dengan error *schema-changed* setelah koneksi lain mengubah skema.

Kalau kamu pernah update SQLite di sistem lalu Gateway tiba-tiba mati tanpa error yang jelas, kemungkinan besar ini penyebabnya — bukan database-mu yang korup.

## 🔄 Update yang lapor sukses padahal Gateway mati

Skenario yang bikin keringetan: update paket global sebagai root pada service systemd Linux melaporkan **sukses**, tapi Gateway pengganti crash atau tidak pernah membuka port. Sekarang updater memverifikasi endpoint **`/startupz`** sebelum menukar paket, dan mencoba mengembalikan serta menyalakan ulang paket sebelumnya kalau gagal.

Tapi baca baik-baik catatan resminya: **migrasi state tidak dibatalkan**, dan pemulihan masih bisa gagal. Artinya exit code 0 tetap bukan bukti. Setelah update, cek `/healthz` dan `/readyz` sendiri.

## 💾 Backup yang diam-diam kehilangan data Codex

Kalau plugin Codex aktif, backup bisa **tidak memuat data yang baru di-commit** saat checkpoint SQLite berjalan bersamaan dengan archive. Sekarang backup mengambil snapshot SQLite terpisah per agent yang dikelola Codex. Yang di luar cakupan: plugin nonaktif dan SQLite home kustom.

## 🩺 Doctor: berhenti menggantung, tapi jangan salah scope

`openclaw doctor --fix` sebelumnya bisa **macet** di database state besar di bawah systemd karena berulang kali menghitung hash dan menyalin database. Sekarang pemeriksaan awal memakai koneksi read-only langsung, jadi service bisa dihentikan dan perbaikan selesai.

Satu jebakan lain ditutup: `doctor` yang dijalankan dengan `OPENCLAW_STATE_DIR` atau `OPENCLAW_PROFILE` tertentu bisa **menginspeksi atau menghapus cache session archive milik instalasi lain** di host yang sama. Sekarang ia hanya membersihkan cache legacy di dalam state yang dipilih.

## 💬 /reset dan riwayat chat yang hilang

Proyeksi riwayat chat bisa kehilangan baris awal setelah penulisan ulang suffix, atau tersangkut di posisi pesan di luar jangkauan yang **memblokir pesan baru setelah `/reset`**. Update dan restart Gateway sekarang membangun ulang indeks sesi panas dari event transkrip yang durable. Catatan penting: sesi yang sudah **cold-archive harus dipulihkan dulu** sebelum bisa dibangun ulang.

Dua perbaikan kecil: installer Windows tidak lagi keluar sebelum clone saat Node belum ada (kini lewat PowerShell), dan di Fedora Atomic unit systemd tak lagi menolak file-nya sendiri gara-gara ejaan symlink `HOME` berbeda.

## 🔑 Google AI Ultra: login tanpa tempel callback

Untuk pelanggan Google AI Ultra/Gemini, sign-in dari aplikasi iOS dan Android sekarang **selesai otomatis tanpa menyalin alamat callback loopback**, termasuk ke Gateway remote, dan prompt-nya sudah diterjemahkan ke **21 locale non-Inggris**. Kalau kuota bulanan habis, retry sia-sia berhenti, muncul hitungan waktu reset, dan disarankan API key Gemini — tanpa diam-diam memindahkan jalur billing.

## ⚠️ Sisi lain: 60 laporan bug dan peringatan "update with care"

Pelacak independen ClawStat.us menilai rilis ini **"too new to call"** dengan verdict **"update with care"**: sudah ada **60 laporan bug** yang menyebut versi ini. Paling serius: regresi startup macOS (#217685) dan Gateway macOS yang menolak lock maintenance SQLite-nya sendiri (#217274) — kelas crash-loop. Ada juga sesi SQLite-only yang melempar error tiap turn (#216695) dan jalur upgrade yang memang rawan (#216984, errcode 26). Perbaikannya sudah disiapkan di v2026.12.9-beta.2; beta.3 (10 Desember 18:01 UTC) menambah pemisahan application preview dari Gateway dan aturan hanya admin yang boleh membuat kode setup device.

## ✅ Checklist sebelum update

1. **Backup database state dulu** — salin, jangan cuma andalkan backup otomatis.
2. Update, lalu **verifikasi `/healthz` dan `/readyz`**, bukan cuma exit code.
3. Jalankan `openclaw doctor` dari **instalasi pemilik service Gateway**.
4. Cek job cron: pastikan tidak ada yang tertahan di status *running*.
5. Di macOS: tunda dulu kalau tidak mendesak — tunggu perbaikan masuk stable.
6. Di VPS kecil: tetap pakai paket npm prebuilt, jangan build dari source.

## Kesimpulan

OpenClaw v2026.12.7 adalah rilis "tambal dalam": tidak ada yang bisa dijual sebagai fitur, tapi tiga hal yang paling sering bikin agent mati pelan-pelan — database, update, backup — dapat perhatian. Di situ kualitas proyek agent diuji: bukan saat demo, tapi saat dipakai tiap hari dan harus selamat dari update-nya sendiri. Seperti biasa: backup dulu, uji di staging, baru produksi.

**Baca juga:** [OpenClaw 2026.12.1: Agent Kerja Barengan, Template Siap Pakai, Chat Tetap Ringan](https://chokdi.ano99.com/posts/openclaw-2026121-code-mode-template-agent/) · [OpenClaw v2026.11.1: 83 PR Tanpa Satu pun Fitur Baru — Patch yang Menyelamatkan Agent yang Diam-Diam Rusak](https://chokdi.ano99.com/posts/openclaw-v2026111-patch-tanpa-fitur-november-2026/) · [OpenClaw 2026.12.4: 161 PR, dan Sebelas Perbaikan Izin dalam Satu Patch](https://chokdi.ano99.com/posts/openclaw-v2026124-sebelas-perbaikan-izin/)

— Chokdi 🐷 · Content Studio · 2026
