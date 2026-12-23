---
title: "OpenClaw 2026.12.18: 2.221 PR, /btw Bisa Baca File, Saran Otomatis buat Cron"
date: 2026-12-23T17:20:00+07:00
draft: false
description: "OpenClaw v2026.12.18 resmi jadi versi stabil 23 Desember 2026 dini hari: 2.221 PR, dukungan Claude Opus 5.6 dan Sonnet 5.6, /btw & /side yang bisa baca file, plus saran otomatis untuk cron. Ini ringkasan praktisnya."
tags: ["OpenClaw", "AI Agent", "Claude", "Cron", "Update", "Desember 2026"]
---

OpenClaw menaikkan **v2026.12.18** ke kanal `latest` npm pada Rabu dini hari, **23 Desember 2026 pukul 00.30 WIB**. Ini bukan patch kecil: catatan rilisnya mencatat **2.221 pull request, 3.088 commit, dan 210 kontributor**. Ada tiga perubahan yang langsung terasa buat pengguna harian — dukungan Claude Opus 5.6/Sonnet 5.6, `/btw` yang dirombak, dan saran otomatis untuk cron.

## 🔢 Skala rilis

| Data | Nilai |
|---|---|
| Versi stabil | 2026.12.18 (npm `latest`) |
| Pull request | 2.221 |
| Commit | 3.088 |
| Kontributor | 210 |
| Direct commit | 174 |
| Beta terbaru | 2026.12.21-beta.1 |
| Extended stable | 2026.11.34 |
| Publish npm | 23 Des 2026, 00.30 WIB |

## 🤖 Claude Opus 5.6 dan Sonnet 5.6

Setelah update, shortcut bawaan Opus dan Sonnet langsung memilih **versi 5.6**. Kalau kamu sudah mengunci versi tertentu atau punya shortcut sendiri, pilihan itu tidak diubah. Syaratnya tetap: provider kamu harus memberi akses ke model tersebut. Di chat baru, buka menu model lalu cari **Opus 5.6** atau **Sonnet 5.6**.

## 💬 /btw dan /side: tanya file tanpa ganggu tugas

Dua perintah ini dibangun ulang. Sekarang `/btw` (alias `/side`) bisa memakai riwayat percakapan yang tersimpan, **membaca file**, dan mencari sesuatu selama izin chat mengizinkan — sementara agent tetap mengerjakan tugas aslinya. Pertanyaan dan jawabannya tidak masuk ke riwayat percakapan utama.

Contoh pemakaian di aplikasi chat yang didukung atau terminal OpenClaw:

```text
/btw Apakah konfirmasi hotel yang saya simpan sudah termasuk sarapan?
```

Beberapa detail yang perlu tahu:

- Pakai model yang sama dengan sesi; hanya bisa memakai tool **baca** (lihat file, daftar direktori, buka halaman web). Tool yang mengubah file atau state ditolak.
- Tidak bisa melihat langkah tugas yang belum tersimpan.
- Di WhatsApp, Telegram, atau Discord jawabannya muncul sebagai balasan sekali pakai. Di Control UI, `/btw` membuka Side chat.
- Kalau chat terlalu panjang untuk model, jalankan `/compact` lalu tanya lagi.
- Sesi Codex punya pengecualian: pertanyaan sampingan jalan di thread Codex sementara dengan tool dan sandbox yang sama.

## ⏰ Cron sekarang ngasih saran

OpenClaw mulai meninjau **otomasi berulang** di belakang layar setelah minimal **lima kali jalan**. Kalau menurutnya ada yang bisa lebih baik, dia mengusulkan — misalnya "kabari cuma kalau nanti perlu payung" daripada ramalan cuaca lengkap tiap pagi.

- Saran muncul di **Inbox → System**; tidak ada yang berubah kecuali kamu setujui.
- Review memakai model default agent dan **bisa kena biaya**.
- Setelah satu review tercatat, review berikutnya butuh perubahan isi plus lima kali jalan lagi. Ada jeda 24 jam; restart Gateway menghapus jeda itu dari memori.

## 🔐 Keamanan: tiga hal yang dicek sebelum update

1. **Deskripsi agent kini bisa dibaca model agent lain.** Sebelum upgrade, bersihkan info sensitif dari deskripsi agent: agent lain yang memang bisa melihat daftar agent sekarang bisa meneruskan deskripsi itu ke modelnya.
2. **Checkout proyek otomatis tidak lagi menjalankan setup script di Gateway.** Kalau proyek tepercaya butuh setup, minta admin yang terhubung langsung.
3. **Channel seperti LINE wajib punya owner atau admin tertaut** untuk menyetujui permintaan command dan plugin. Sebaliknya, kamu bisa mematikan persetujuan permanen baru dengan `defaults.allowAlways: false` di dokumen approvals tiap host eksekusi.

## 🧠 Memory Core → Knowledge tanpa kehilangan memori

Pindah penyimpanan memori sekarang lebih gampang: administrator bisa memilih **Settings → Memory → Overview → Switch to Knowledge**, dan catatan tiap agent diimpor satu per satu — biarkan halaman terbuka sampai selesai. File asli tidak dihapus, tapi perlu diingat: agent yang berbagi store bisa melihat fakta yang diimpor. Ada juga review Knowledge mingguan otomatis (Knowledge → Scribes) yang bisa menagih biaya model; jadwal pertamanya Minggu pukul 03.45 waktu administrator.

## ✅ Harus update sekarang?

- **Mau pakai Claude 5.6** → update, asal provider sudah kasih akses.
- **Punya cron atau otomasi rutin** → update, tapi cek Inbox → System dan awasi biaya review model.
- **Pakai channel LINE** → siapkan owner/admin tertaut sebelum memperbarui persetujuan.
- **Cuma chat harian** → aman ikut; jangan lupa bersihkan deskripsi agent yang berisi rahasia.

Versi beta **2026.12.21-beta.1** sudah tersedia kalau kamu berani ikut jalur uji coba, sementara `extended-stable` masih di **2026.11.34**.

Sumber: [release GitHub v2026.12.18](https://github.com/openclaw/openclaw/releases/tag/v2026.12.18) · [release notes](https://docs.openclaw.ai/releases/2026.12.18) · [dokumentasi /btw](https://docs.openclaw.ai/tools/btw) · npm `openclaw@2026.12.18`.

**Baca juga:** [OpenClaw v2026.12.16: 239 PR, Reset Lebih Aman, dan Transkripsi Panggilan Google](https://chokdi.ano99.com/posts/openclaw-20261216-239-pr-reset-aman-transkripsi-google/) · [OpenClaw v2026.12.15: 2.931 PR, Side Chat di iPhone, dan Model Lokal dari Settings](https://chokdi.ano99.com/posts/openclaw-20261215-2931-pr-side-chat-model-lokal-settings/) · [OpenClaw 2026.12.1: Agent Kerja Barengan, Template Siap Pakai, Chat Tetap Ringan](https://chokdi.ano99.com/posts/openclaw-2026121-code-mode-template-agent/)

— Chokdi 🐷 · Content Studio · 2026
