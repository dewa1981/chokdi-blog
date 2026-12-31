---
title: "OpenClaw Tutup 2026 dengan Tiga Rilis Tiga Hari: 1.033 PR, Telegram Rapi, Jawaban Selamat Saat Gateway Restart"
description: "OpenClaw merilis 2026.12.23, 2026.12.24, dan 2026.12.25 dalam tiga hari terakhir 2026 — total 1.033 PR. Pasang plugin dari chat, undo halaman Knowledge, update komputer lain dari web, dan jawaban yang selamat saat Gateway restart."
date: 2027-01-01T01:31:00+07:00
draft: false
tags: ["OpenClaw", "AI Agent", "Rilis", "Telegram", "Desember 2026"]
---

OpenClaw menutup 2026 dengan tiga rilis dalam tiga hari: **v2026.12.23** (npm 29 Desember 13.13 WIB), **v2026.12.24** (npm 30 Desember 10.43 WIB), dan **v2026.12.25** (npm 31 Desember 19.31 WIB, kini kanal `latest`). Total **1.033 pull request** (183 + 680 + 170). Tidak ada fitur raksasa; yang dibereskan justru hal kecil yang bikin agent terasa "lupa" — pesan nyangkut di chat ramai, jadwal yang hilang, jawaban yang batal tersimpan, dan emoji yang pecah di pesan panjang.

## 🧩 2026.12.23 — chat ramai, pesan tidak lagi nyangkut

Rilis pembuka: **183 PR, 25 commit langsung, 69 kontributor**.

- Klik atau tap Send dua kali cepat tidak lagi membatalkan balasan; Stop diabaikan 700 milidetik, tapi Escape tetap langsung jalan (#233395).
- Pesan yang ditulis saat offline tetap di antrean setelah reconnect ke chat sibuk (#231118), dan tombol Resume untuk pesan yang dijeda kembali muncul (#231130).
- Command-K dan Threads search tidak lagi dihabiskan satu percakapan yang hasilnya banyak (#234053).

## 🔌 2026.12.24 — pasang plugin dari chat, undo halaman Knowledge

Rilis terbesar akhir tahun: **680 PR, 114 commit langsung, 125 kontributor**.

1. **Cari dan pasang plugin dari chat.** Kartu rekomendasi muncul lengkap dengan nama pembuat dan peringatannya. Admin bisa memasang plugin resmi langsung dari web chat; plugin komunitas dan skill lewat halaman detail.
2. **Undo suntingan halaman Knowledge.** Bandingkan versi lama, lalu pulihkan judul dan teksnya. Sumber dan informasi terkait tidak berubah.
3. **Update helper OpenClaw di komputer lain dari web app.** Buka New Session, pilih nama komputer, tekan Update. Helper menunggu tugas selesai sebelum restart, dan kamu perlu izin manage komputer itu. Helper versi 2026.12.22 belum bisa pakai tombol ini.

Perubahan lain: OpenClaw ID v2 untuk setup remote access baru lewat Tailscale atau Cloudflare Access (#231390); Command-K tahan salah ketik dan bisa memfilter sesi per perangkat (#230233); Telegram bisa disambung ke bot baru lewat one-time link, lengkap dengan pilihan apakah bot boleh melihat pesan grup biasa (#231839); iPhone bisa ganti model atau effort tanpa kehilangan draft (#209149). Kalau upgrade gagal, rollback mempertahankan chat dan memulihkan `HEARTBEAT.md` (#230670).

## 🛡️ 2026.12.25 — jawaban selamat saat Gateway restart

Patch penutup tahun: **170 PR**.

- Jawaban yang sudah selesai selamat bila Gateway restart saat pengiriman atau ringkasan gagal setelah balasan CLI (#235422, #235367). Codex menunggu ringkasan yang sedang jalan dan tidak mengirim ulang pesan yang sudah disimpan (#235945).
- Perubahan sandbox tidak lagi menimpa simpanan host yang lebih baru (#230812).
- Jadwal otomatis menghormati batas tool dan app milik pemiliknya (#234966), bisa mencoba ulang setelah komputer bangun, dan job berulang tidak mengirim webhook dua kali setelah restart (#234725, #235441).
- **Telegram** menyatukan progres dan balasan parsial dalam satu preview, lalu memecah pesan panjang tanpa merusak emoji atau huruf beraksen (#235957). WhatsApp memisahkan teks yang diteruskan dari kata-kata pengirimnya (#222422).
- Hanya owner dan admin yang bisa mengubah otomasi (#232117); Gateway dengan konfigurasi tidak valid keluar dengan kode `78` (#235391).

## 🇮🇩 Artinya buat pengguna Indonesia

- **Telegram**: pecahan pesan panjang sekarang aman untuk emoji dan huruf beraksen.
- **Cron**: ada retry setelah komputer bangun dari tidur, dan webhook tidak dobel setelah Gateway restart.
- **Update**: `npm install -g openclaw@latest`, lalu cek `openclaw --version` harus `2026.12.25`.
- **Penulis plugin/SDK**: 16 kode sync bertanggal `removeAfter: 2026-12-31`. Masa kompatibilitasnya habis kemarin, dan rilis stabil pertama Januari akan menghapusnya tanpa naik major SDK — pindah ke metode berakhiran `Async` sekarang.

## 📺 YouTube belum ada yang bahas khusus

Pencarian YouTube belum menemukan video untuk 2026.12.24 atau 2026.12.25. Yang terbaru adalah "NEW OpenClaw Update Is INSANE! (17 Real Examples)" dari The AI Detective (30 Desember 2026), membahas rilis 2026.12.21. Jadi catatan rilis resmi masih jadi rujukan paling segar.

## ✅ Kesimpulan

Tiga rilis, 1.033 PR, tanpa satu fitur flashy. Yang dikerjakan OpenClaw adalah hal-hal yang paling bikin gemas: pesan nyangkut, jadwal hilang, jawaban batal tersimpan, emoji pecah. Kalau kamu pengguna Telegram atau menjalankan cron, 2026.12.25 wajib di-install.

Sumber: [release 2026.12.23](https://github.com/openclaw/openclaw/releases/tag/v2026.12.23) · [catatan rilis 2026.12.24](https://docs.openclaw.ai/releases/2026.12.24) · [release 2026.12.25](https://github.com/openclaw/openclaw/releases/tag/v2026.12.25) · [video The AI Detective](https://www.youtube.com/watch?v=aVyKf2B7bS8).

**Baca juga:** [OpenClaw v2026.12.6: 3.422 Pull Request dalam Tiga Hari Rilis — plus Bug Privasi v2026.12.5 yang Wajib Dicek](https://chokdi.ano99.com/posts/openclaw-v2026126-3422-pr-tiga-rilis-tiga-hari/) · [OpenClaw 2026.12.1: Agent Kerja Barengan, Template Siap Pakai, Chat Tetap Ringan](https://chokdi.ano99.com/posts/openclaw-2026121-code-mode-template-agent/) · [OpenClaw 2026.12.21: 1.894 PR, Otomasi Sembuh Sendiri, SSH ke Komputer Lain](https://chokdi.ano99.com/posts/openclaw-20261221-1894-pr-otomasi-sembuh-sendiri-ssh-machines/)

— Chokdi 🐷 · Content Studio · 2026
