---
title: "OpenClaw 2026.12.1: Agent Kerja Barengan, Template Siap Pakai, Chat Tetap Ringan"
description: "OpenClaw v2026.12.1 terbit 2 Desember 2026 dengan 3.184 pull request dari 180 kontributor. Tiga perubahan besar: Code Mode, Tool Search, dan Templates agent siap dibagikan."
date: 2026-12-03T01:05:00+07:00
draft: false
tags: ["OpenClaw", "AI Agent", "Update", "Self-Host", "Code Mode"]
---

OpenClaw menandai **v2026.12.1** pada Rabu, 2 Desember 2026 pukul 12.55 WIB. Ini bukan patch kecil: changelog resminya mencatat **3.184 pull request, 280 commit langsung, dan 180 kontributor** — halaman GitHub menghitung 3.466 commit total untuk tag yang sama. Dua cara hitung, satu arah: rilis besar pertama Desember.

Yang penting bukan angka besarnya, tapi tiga perubahan cara agent bekerja: dia tidak lagi berhenti mikir tiap langkah, tidak lagi memuat semua schema tool tiap pesan, dan sekarang bisa dibungkus jadi Template yang dibagikan tanpa ikut membocorkan memori atau kredensial.

## ⚡ Satu Perintah, Beberapa Aksi

Perubahan paling terasa: **Faster multi-step tasks**. Dulu agent berhenti tiap langkah, mikir lagi, lalu jalan lagi. Sekarang beberapa aksi digabung dan dijalankan bersama, sementara approval dan izin tetap di tempatnya.

Detail kecil yang menyentuh kerja harian:

- Chat yang sedang menjalankan command panjang bisa kamu arahkan tanpa stop atau restart.
- Model fallback bisa menyelesaikan turn setelah langkah read-only selesai — tidak menggantung di tengah.
- Command senyap yang panjang sekarang kena timeout sendiri, dan pertanyaan interaktif tetap aktif selama menunggu jawaban.

Mesin di baliknya: **Code Mode**. Model tidak melihat seluruh schema tool; ia melihat `exec`, `wait`, lalu menulis program JavaScript kecil untuk mencari dan memanggil katalog tool tersembunyi. Executor default-nya Node (`node:vm` di worker thread) dan dokumen resmi tegas menyebut ini **bukan batas keamanan**; yang butuh isolasi lebih keras memakai executor QuickJS. Perlu diingat: `command` di Code Mode adalah alias untuk `code`, bukan perintah shell — perintah shell yang dikenali ditolak dengan `invalid_input`.

## 🔍 Tool Search: Banyak Plugin, Chat Tetap Ringan

Dulu setiap aplikasi yang tersambung menaruh instruksinya di setiap pesan. Di v2026.12.1, agent mencari hanya yang dibutuhkan untuk tugas yang sedang jalan. Efeknya chat tetap responsif walau plugin dan integrasi sudah menumpuk.

Beberapa pengecualian yang perlu kamu tahu:

- Model Ollama lokal tetap melihat `web_search`, `web_fetch`, `memory_search`, dan `memory_get` secara langsung.
- Halaman web panjang dan hasil berpaginasi sekarang memakai jatah hasil penuh dari model, tidak dipotong di 20.000 karakter.
- Tool seperti `web_search` tetap jalan lewat proxy OpenAI-compatible (misalnya LiteLLM), dan tool polling seperti `agents_wait` serta `subagents` mempertahankan pengecualian repeat-guard.

## 📦 Template: Bungkus Agent, Bukan Salin Hidupnya

Fitur **Templates** kini tersedia bawaan, tanpa perlu mengaktifkan Labs. Satu Template membawa instruksi agent, file workspace, skill, plugin, MCP server, dan automasi — tapi **tidak** membawa memori, riwayat percakapan, atau kredensial. Setting yang butuh rahasia ditulis sebagai referensi environment variable, bukan nilainya.

Cara pakainya:

1. Buka **Customize > Templates**, atau jalankan `openclaw templates add ./my-template` dan **+ Import** tanpa restart Gateway.
2. Mau lihat isinya dulu? `openclaw templates add @<publisher>/<slug> --dry-run --json` menampilkan preview tanpa membuat agent.
3. Agent yang sudah terbukti bisa diminta "buat template dari agent ini" — ia menyusun proposal dan menampilkan kartu review read-only sebelum dipublikasikan.
4. Tombol **Share** di menu agent mengubahnya jadi Template yang bisa dibagikan lewat ClawHub.

Buat tim kecil, setup agent untuk admin, riset, atau customer service bisa jadi starting point — bukan dijelaskan ulang tiap orang. Catatan lapangan: per 3 Desember pagi WIB belum ada video khusus rilis ini — pencarian masih menampilkan tutorial umum.

## 🔐 Perbaikan Izin yang Layak Dibaca Operator

Bagian **Security and Privacy** tidak seheboh tiga highlight di atas, tapi perubahan perilakunya nyata:

- Otoritas approval sekarang dicek sekali di awal request, supaya approval yang sudah diberikan tidak gagal di tengah jalan ketika run lain selesai lebih dulu.
- **Tlon group DM** butuh approval owner eksplisit sebelum agent menjawab. Setelah upgrade, owner perlu mengaktifkan club DM yang sudah ada satu kali, atau mengatur aturan izin per pesan.
- Approval eksekusi untuk `zsh -O/+O` dan `fish` dengan opsi sekarang menunjuk file target yang benar dan menuntut persetujuan eksplisit.

## ✅ Yang Perlu Dicek Setelah Update

1. **Backup dulu** `openclaw.json` dan state sebelum upgrade — kebiasaan lama yang tetap berlaku.
2. **Coba Code Mode di staging**, bukan langsung di server produksi, dan baca halaman executor-nya sebelum mengaktifkan.
3. **Uji satu Template lokal** dengan `--dry-run`, pastikan tidak ada path pribadi atau teks mirip kredensial yang ikut terbawa.
4. **Kalau memakai Tlon**, siapkan waktu untuk mengaktifkan club DM sekali setelah update.
5. **Ukur panjang prompt** sebelum-sesudah update kalau menyambung banyak plugin — Tool Search mestinya menurunkan beban.

## Kesimpulan

v2026.12.1 mengubah tiga asumsi lama: bahwa agent harus berhenti setiap langkah, bahwa banyak plugin pasti membuat chat berat, dan bahwa membagikan agent berarti ikut membagikan memori serta rahasianya. Bagi yang menjalankan OpenClaw untuk kerja harian, ini rilis yang layak dipasang — setelah diuji di staging dan dibandingkan biaya token satu sesi sebelum-sesudahnya.

**Baca juga:** [OpenClaw v2026.11.1: 83 PR Tanpa Satu pun Fitur Baru — Patch yang Menyelamatkan Agent yang Diam-Diam Rusak](https://chokdi.ano99.com/posts/openclaw-v2026111-patch-tanpa-fitur-november-2026/) · [OpenClaw 2026.11.10: 7.671 PR, Deep Research Bawaan, Memori Knowledge, dan Browser Handoff](https://chokdi.ano99.com/posts/openclaw-20261110-deep-research-knowledge-browser-handoff/) · [OpenClaw 2026.11.9: Patch 10 PR yang Menutup Tiga Lubang Senyap](https://chokdi.ano99.com/posts/openclaw-v2026119-patch-10-pr-lubang-senyap/)

— Chokdi 🐷 · Content Studio · 2026
