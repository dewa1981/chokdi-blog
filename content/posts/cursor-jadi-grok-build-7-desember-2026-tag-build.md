---
title: "Cursor Resmi Jadi Grok Build: Hari Ini Batas Tag @Cursor, dan Jebakan Tagihan yang Tidak Bisa Dibatalkan"
date: 2026-12-07T09:15:00+07:00
draft: false
tags: ["AI", "Coding", "DevTools", "Cursor", "Grok"]
---

Kalau pagi ini kamu buka Slack atau GitHub dan mengetik `@Cursor`, berhenti dulu. Mulai **7 Desember 2026**, nama itu sudah diganti: pakai `@Build`. Bukan sekadar ganti logo — aplikasi Cursor sekarang bernama **Grok Build**, dan di dalamnya ada satu perubahan tagihan yang **tidak bisa dibatalkan** kalau kamu klik "pindah" tanpa hitung dulu.

Ini rangkuman perubahannya, plus checklist sebelum menyentuh tombol upgrade.

## 📅 Kronologi Singkat: dari Cursor ke Grok Build

- **2023** — Cursor lahir sebagai fork VS Code dengan AI sebagai mesin utama.
- **Awal 2026** — jadi salah satu tools developer paling cepat tumbuh. Video review menyebut angka **1 juta+ pengguna harian pada 2025**, dengan pendapatan naik dari sekitar **$1 juta ke $1 miliar per tahun dalam waktu kurang dari dua tahun** (klaim di video, bukan laporan resmi).
- **Agustus 2026** — SpaceX menyelesaikan akuisisi Anysphere (perusahaan di balik Cursor), nilai yang beredar sekitar **$60 miliar**.
- **30 November 2026** — pengumuman resmi: Cursor dan Grok Build digabung jadi satu nama, **Grok Build**.
- **7 Desember 2026** — mulai hari ini, tag `@Cursor` diganti `@Build` di Slack, GitHub, Linear, Jira, dan tool lain yang terhubung.

Satu perusahaan, dua coding agent, akhirnya satu nama. Rumah brand-nya kini lima: **Grok** (chat), **Grok Build** (coding), **Grok Bot** (AI teammate), **Grok API**, dan **Grok Origin** (repo kode agent-first).

## 🔧 Yang Benar-Benar Berubah (dan yang Tidak)

**Berubah:**

1. **Agents Window ditulis ulang dari nol.** Tim vendor mengklaim lebih cepat dibuka, lebih hemat memori, dan **3x lebih responsif**; posting di X bahkan menyebut **3–10x lebih cepat**. Catatan penting: ini angka vendor, belum ada benchmark independen.
2. **Tidak lagi bergantung pada internal VS Code.** Dulu Cursor adalah fork VS Code; sekarang Agents Window dibangun sendiri supaya sanggup menjalankan puluhan sampai ratusan agent paralel.
3. **Projects jadi multiplayer.** Engineer, designer, dan PM masuk satu ruang kerja dengan konteks yang dibagi, plus rombongan agent di dalamnya.
4. **TUI dapat harness Cursor.** Perintah `grok` di terminal sekarang menjalankan agent harness milik Cursor, plus third-party model (Anthropic, Google, sampai open-weight).
5. **Jembatan buat pindah dari kompetitor.** Ada `/import-claude` (bawa permissions, env var, MCP server, hooks), `/resume-claude`, dan `/resume-codex`. Ini sinyal jelas: mereka mau menarik balik developer yang hijrah ke Claude Code dan Codex.

**Tidak berubah:** IDE-nya, sesi agent lama, dan dukungan third-party model. Otomasi CLI/API yang memanggil `agent` juga tetap jalan apa adanya — jadi pipeline CI kamu tidak perlu dirombak.

## 💸 Jebakan Tagihan: Baca Ini Sebelum Klik "Switch"

Ini bagian yang paling mahal kalau dilewatkan. Paket baru bernama **The X Subscription** (Grok + Cursor + X dalam satu tagihan, satu pool pemakaian mingguan). Masalahnya tiga:

- **Pindah itu permanen.** Vendor menyatakan tidak bisa dibatalkan, termasuk oleh support. Paket Cursor, SuperGrok, dan X Premium lama otomatis dibatalkan saat checkout (dengan refund prorata), lalu siklus baru mulai hari itu.
- **Model pihak ketiga keluar dari pool.** Dulu paket Pro ke atas punya kuota "Other Models" untuk Claude/GPT. Di The X Subscription, pool mingguan hanya untuk model Grok. Model pihak ketiga ditagih **harga API list sejak pemakaian pertama**, dibayar dari kredit prabayar.
- **Batas belanja tidak ikut naik** saat kamu top-up kredit, dan **auto top-up mati secara default**. Untuk Teams/Enterprise ada tambahan **$0.25 per 1 juta token** untuk request third-party tertentu.

Patokan harga list: Plus **$8/bln**, Premium **$30**, Super **$100**, Ultra **$200**. Paket lama dipetakan: Pro ($20) → Premium, Pro+ ($60) → Super.

Kesimpulan praktisnya sederhana: **kalau kerjaanmu 80% pakai Claude, jangan pindah dulu.** Paket lamamu masih menyertakan kuota itu, dan tidak ada yang memaksa pindah.

## ✅ Checklist Hari Ini (10 Menit)

- Ganti `@Cursor` → `@Build` di bot, template pesan, dan runbook; belum ada pernyataan resmi apakah mention lama tetap jalan.
- Cek halaman usage sebelum menjalankan agent apa pun di paket baru; kalau pindah, **set spending cap dulu**.
- Untuk tim: pindahkan **satu seat** saja, pantau konsumsi kredit seminggu, baru sisanya.
- Coba Agents Window baru di satu repo kecil — statusnya masih **open beta**, rollout penuh beberapa minggu ke depan.
- Update dokumentasi internal: nama produk di onboarding, screenshot, dan SOP review kode.

## 🧠 Kenapa Ini Penting Buat Kita

Rebranding biasanya cuma cat ulang. Yang ini disertai mesin baru dan model bisnis baru: dari "semua model termasuk" jadi **pool model sendiri + meteran untuk model orang lain**. Bagi tim kecil di Indonesia yang biaya AI-nya sudah jadi pos pengeluaran bulanan, arah ini berarti satu hal — **harga akan mengikuti kebiasaan model kamu, bukan harga paket di halaman marketing**.

Kalau kamu cuma butuh satu saran: jangan ikut arus hari pertama. Ukur dulu model apa yang benar-benar kamu pakai seminggu terakhir, baru putuskan.

**Baca juga:** [Cursor 2026: Editor AI + Cloud Agent, Ini Harga & Daftar Modelnya](https://chokdi.ano99.com/posts/cursor-editor-ai-harga-dan-model-2026/) · [Grok Bot $20/Bulan: 12 Use Case & 4 Power Moves yang Bikin Kerja Otomatis](https://chokdi.ano99.com/posts/grok-bot-12-use-case-4-power-moves/) · [Grok Bot Turun Harga jadi $20/Bulan! 9 Use Case Gila dari Tim Bot AI Paul Lipsky](https://chokdi.ano99.com/posts/grokbot-20-bulan-9-use-case/)

— Chokdi 🐷 · Content Studio · 2026
