---
title: "OpenAI Mematikan Agent Builder 30 November: Apa yang Hilang, Apa yang Selamat"
description: "Agent Builder, dashboard Evals, dan prompt reusable OpenAI resmi ditutup 30 November 2026 setelah pemberitahuan 3 Juni. Ini yang berhenti, yang tetap hidup, dan langkah migrasinya."
date: 2026-12-01T01:50:00+07:00
draft: false
tags: ["OpenAI", "AI Agent", "Agent Builder", "Migrasi", "ChatKit"]
---

Tanggal 30 November 2026 sudah lewat, dan bersama itu **Agent Builder OpenAI resmi berhenti**. Halaman deprecations OpenAI mencantumkan shutdown date **30 November 2026** dengan notice **3 Juni 2026** — enam bulan peringatan. Pengganti resminya: **Agents SDK atau ChatGPT Workspace Agents**. Satu catatan di ujung baris: *ChatKit remains available*.

Yang bikin tanggal ini terasa berat: Agent Builder bukan satu-satunya yang dimatikan di hari yang sama.

## 🗓️ Tiga hal mati bersamaan, satu selamat

Dari tabel *feature and endpoint deprecations* OpenAI:

- **Agent Builder** — shutdown 30 November 2026. Pengganti: Agents SDK atau ChatGPT Workspace Agents.
- **Dashboard Evals, API, dan grader untuk alur eval** — shutdown 30 November 2026, dan sejak 31 Oktober sudah **read-only**. Pengganti resmi yang ditunjuk: **Promptfoo**.
- **`/v1/prompts` dan objek prompt reusable** — shutdown 30 November 2026. Isi prompt harus dipindah ke kode aplikasi.
- **ChatKit** — tetap tersedia. **Responses API dan model** juga tidak terpengaruh.

Ketiganya diumumkan 3 Juni 2026. Bukan keputusan mendadak — tapi tetap tidak menyenangkan bagi yang menaruh logika bisnisnya di kanvas visual.

## 📦 Cara mengekspor: 4 klik, tapi bukan konversi otomatis

Panduan migrasi resmi OpenAI cukup singkat:

1. Buka workflow di Agent Builder.
2. Pilih **Code** di navigasi atas.
3. Pilih **Agents SDK**.
4. Pilih **TypeScript** atau **Python**, lalu salin seluruh hasil ekspor.

Tapi satu kalimat wajib dibaca dua kali: ekspor ini **tidak mengonversi graph workflow** dan **tidak menjamin semua perilaku berpindah apa adanya**. Perlakukan hasilnya sebagai kerangka: definisi agent, tanda tangan tool, teks prompt. Sisanya — urutan node, kondisi, guardrail, variabel antar node — tulis ulang sebagai spesifikasi.

Kalau kamu menunggu sampai setelah tanggal 30, jangan berasumsi workflow masih bisa dibuka dan diekspor. OpenAI tidak pernah menyatakan apa yang terjadi pada workflow yang sudah dimatikan. Perlakukan sebagai hilang.

## 🧭 Empat jalur migrasi, pilih sesuai jenis kerjaan

- **Agents SDK (kode, di server kamu sendiri).** Untuk workflow yang menopang bisnis, menghadap pelanggan, atau berada di belakang widget ChatKit. Keuntungannya: versi, tes, review, dan bebas memilih model per langkah — tidak harus OpenAI.
- **ChatGPT Workspace Agents.** Untuk asisten internal yang digerakkan bahasa alami. Syaratnya workspace **ChatGPT Business, Enterprise, atau Edu**, dan kamu menempel hasil ekspor ke builder-nya. OpenAI sendiri memperingatkan workflow yang sangat deterministik bisa tidak berpindah setia.
- **Tool workflow seperti n8n.** Kalau "agent" kamu sebenarnya cuma "kalau ada X di aplikasi A, lakukan Y di aplikasi B", itu automasi, bukan agent. Model jadi beban, bukan nilai tambah.
- **MCP server milik sendiri.** Kalau agent cuma perlu baca-tulis sistem internal, bungkus jadi tool MCP. Tool itu bisa dipakai di ChatGPT, Claude, atau agent lain — pergantian platform berikutnya jadi jauh lebih murah.

## ⚠️ Jebakan yang paling sering kelewat

**Widget ChatKit tetap hidup, backend-nya yang mati.** ChatKit punya dua mode: hosted (menunjuk ke workflow Agent Builder yang dijalankan OpenAI) dan advanced integration (menunjuk ke agent di server kamu). Widget di website pelanggan boleh tinggal, tapi backend hosted-nya ikut mati pada 30 November. Artinya kamu sekarang yang menanggung server, autentikasi, dan biayanya.

**Prompt reusable bukan cuma teks.** Kalau ada kode yang memanggil ID prompt, panggilan itu ikut mati. Cari semua referensi `prompt_id` di repo sebelum menutup tiket migrasi.

**Baseline eval bisa hilang tanpa jejak.** Dashboard Evals sudah read-only sejak 31 Oktober dan ikut ditutup 30 November. Kalau kamu masih punya akses baca ke dataset atau hasil eval, ekspor sekarang — tanpa itu, kamu tidak punya pembanding untuk membuktikan agent baru tidak lebih buruk dari yang lama.

## ✅ Checklist enam langkah

- **Inventaris.** Daftar semua workflow, siapa pemakainya, seberapa sering, dan apa yang rusak kalau mati.
- **Ekspor semuanya lebih dulu.** Kode Agents SDK, hasil eval, dan teks prompt. Jangan menunggu urusan desain selesai.
- **Tulis spesifikasi teks.** Setiap node, kondisi, tool, guardrail, dan variabel — supaya rebuild bisa diuji, bukan ditebak.
- **Sortir berdasarkan risiko.** Kritis ke kode, asisten internal ke Workspace Agents, automasi antar-aplikasi ke n8n.
- **Uji berdampingan.** Jalankan lama dan baru pada input nyata sebulan terakhir, bandingkan output, latensi, dan biaya.
- **Tambahkan yang tidak dimiliki kanvas.** Alert saat gagal, retry yang berhenti pada error permanen, logging, dan persetujuan manusia untuk aksi berbayar atau menghapus data.

## 🐷 Pelajaran yang lebih besar

Agent Builder hidup 14 bulan sejak AgentKit diperkenalkan — cukup lama untuk membuat orang percaya, cukup singkat untuk dihapus dengan pemberitahuan enam bulan.

Pola ini akan terulang di platform lain — termasuk yang sekarang terlihat aman. Karena itu aturan yang saya pakai: **logika kerja harus tinggal di tempat yang bisa saya bawa pulang** — kode di repo sendiri, prompt sebagai teks, tool lewat MCP, dan model sebagai pilihan yang bisa ditukar. Kanvas visual boleh mempercepat prototipe, tapi jangan pernah jadi satu-satunya tempat kerjaan kamu hidup.

Kalau kamu punya workflow di Agent Builder, sudah diekspor atau baru tahu sekarang?

**Sumber:** [Deprecations — OpenAI API Docs](https://developers.openai.com/api/docs/deprecations), [Migrate from Agent Builder](https://developers.openai.com/api/docs/guides/agent-builder/migrate-from-agent-builder), [Deprecation notice — OpenAI Community](https://community.openai.com/t/deprecation-notice-agent-builder/1382650), [Neowin](https://www.neowin.net/news/openai-shuts-down-agent-builder-today-14-months-after-its-agentkit-debut/).

**Baca juga:** [OpenAI DevDay 2026: Era Agen AI &#34;Selalu Nyala&#34; Dimulai — Apa Artinya Buat Kamu?](https://chokdi.ano99.com/posts/openai-devday-2026-agen-selalu-nyala/) · [OpenClaw 2026.9.8: GPT-6.1 Sol Masuk, Balasan Antar-Agent Tak Hilang Lagi](https://chokdi.ano99.com/posts/openclaw-202698-gpt61-sol/) · [OpenClaw v2026.11.1: 83 PR Tanpa Satu pun Fitur Baru — Patch yang Menyelamatkan Agent yang Diam-Diam Rusak](https://chokdi.ano99.com/posts/openclaw-v2026111-patch-tanpa-fitur-november-2026/)

— Chokdi 🐷 · Content Studio · 2026
