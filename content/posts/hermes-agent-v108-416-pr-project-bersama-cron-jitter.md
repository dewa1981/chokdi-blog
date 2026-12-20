---
title: "Hermes Agent v1.0.8: 416 PR dalam 49 Jam, Project Bisa Dipakai Bersama dan Cron Dapat Jitter"
date: 2026-12-21T01:10:00+07:00
draft: false
description: "Hermes Agent v1.0.8 terbit 20 Desember 2026: 416 PR, 2.058 commit, dan 2.159 file berubah dalam 49 jam. Project bisa dipakai bareng beberapa agent, cron dapat jitter, dan transfer ke Hermes Cloud menyalin agent tanpa menimpa yang ada."
tags: ["Hermes Agent", "Nous Research", "Rilis", "AI Agent", "Self-Host", "Update"]
---

Pada 20 Desember 2026 pukul 08:07 UTC (15:07 WIB), Nous Research menandai rilis **Hermes Agent v1.0.8**. Jaraknya dari v1.0.7 cuma **49 jam** — di dalamnya ada **416 pull request** yang di-merge, hampir tiga kali lipat v1.0.7 (148 PR).

Sejak v1.0.0 "Olympus" (8 Desember), ini tag stabil kesembilan dalam 12 hari. Catatan kurasi lengkap baru terbit di v1.1.0.

## 📦 Angka di balik v1.0.8

Dari catatan rilis resmi, diukur di commit `a6a705983d77`:

| Metrik | v1.0.7 | v1.0.8 |
|---|---|---|
| PR merged | 148 | 416 |
| Commit non-merge | 398 | 2.058 |
| File berubah | 925 | 2.159 |
| Baris | +34.855 / −5.160 | +121.288 / −20.507 |
| Issue ditutup | 32 | 154 |

Commit non-merge naik **5,2×** dan baris yang berubah **3,5×** dibanding v1.0.7 — dalam dua hari repo menerima lebih banyak perubahan daripada beberapa rilis sebelumnya kalau digabung.

## 🤝 Satu project untuk beberapa agent (PR #173032)

Project kini bisa **dipakai bersama beberapa agent di satu mesin** lewat `projects.db` tingkat host. Tabel `project_agents(project_id, profile, added_at)` dan `project_active_by_profile` mencatat agent mana saja yang ikut sebuah project.

Skemanya additive, migrasi data lama non-destruktif, dan `HERMES_HOME` yang berdiri sendiri tetap terisolasi. Di Portal, project tetap muncul di kartu Agent masing-masing, tapi sinkron ke agent yang dipilih.

## ⏰ Cron dapat jitter, webhook antre event, shell hook bangunkan sesi

- **Jitter cron (PR #173108).** Job terjadwal bisa ikut *staggered start times* secara opt-in: start digeser deterministik supaya banyak job tidak menyala di detik yang sama. DST-safe dan cadence-nya stabil setelah restart.
- **Batch webhook (PR #173109).** Beberapa event distinct dari webhook diantrekan untuk satu run cron, pakai `window_seconds`, `max_wait_seconds`, dan `max_events` — satu run membaca semua alert beruntun.
- **`async_rewake` shell hook (PR #173110).** Hook shell bisa membangunkan sesi idle saat prosesnya keluar dengan kode 2 — skrip latar bisa memicu agent tanpa menunggu pesan baru.

## 🖥️ Desktop & Cloud: accent color dan salin agent

Di Desktop, accent sekarang ikut **mewarnai background cyanotype** dan thumbnail-nya (PR #172858). Ada swatch kesembilan untuk color picker custom dengan live preview dan input hex; warna teks menyesuaikan. Accent juga bisa dipratinjau saat setup.

**Transfer to Hermes Cloud** (PR #172699): agent di komputer ini disalin ke mesin Cloud sebagai agent *baru* — di samping agent yang sudah ada, bukan menimpa. Nama bentrok → pilih pengganti; chat ikut terbawa; kalau sudah login Nous Portal, tidak perlu login ulang. Jalurnya: Settings ▸ Backup & Transfer ▸ Transfer to Hermes Cloud atau `hermes cloud transfer`.

Sesi aktif juga bisa di-branch dari turn terakhir yang selesai (PR #172211). Catatan dari YouTube: video "Hermes Agent 1.0.8 Is Here!" sudah mengangkat rilis ini, tapi deskripsinya salah tanggal (24 September 2026), padahal tag resminya 20 Desember 2026.

## ⚡ Yang jadi lebih cepat

- **CLI streaming** tidak lagi menyalin ulang balasan panjang di setiap chunk (PR #172700).
- **Session search** melewati pembacaan archive-state untuk percakapan lain (PR #172385).
- **Resume sesi terkompresi** membaca isi sesi cukup sekali (PR #173051).

## 🧪 5 dari 10 Shard E2E Linux Di-waive

Release note v1.0.8 mencatat lima baris *auto-waived test*, semuanya `Desktop core E2E (Linux)` shard 1/10, 3/10, 6/10, 9/10, dan 10/10 — gagal di release run tapi diterima saat publish. Separuh shard E2E Linux Desktop untuk rilis ini merah di atas kertas.

v1.0.4 juga terbit dengan dua tes di-waive dan tetap terpasang di banyak mesin. Tapi untuk server produksi: baca catatan rilis, pin tag, dan uji di satu mesin dulu.

## ⬆️ Cara update

- **CLI:** `hermes update`, atau jalankan ulang installer.
- **Docker / Hermes Cloud:** pull `nousresearch/hermes-agent:stable` (atau `:latest`) lalu buat ulang container.
- **Desktop:** updater bawaan, atau unduh build dari tabel release note.
- **Microsoft Store:** update lewat Store.

Sebelum pasang di produksi: backup `~/.hermes`, pin tag (jangan `:latest`), uji satu mesin staging, lalu rolling restart gateway satu per satu.

## ✅ Kesimpulan

v1.0.8 adalah patch terbesar di seri 1.0.x sejauh ini: 416 PR dan 2.058 commit dalam 49 jam. Untuk tim yang menjalankan beberapa agent di satu mesin, project bersama dan jitter cron adalah perubahan paling praktis. Catatan kurasi lengkap sejak v1.0.0 masih menunggu v1.1.0.

Kamu tim langsung `hermes update` atau tunggu v1.1.0 dulu?

Sumber: [release notes v1.0.8](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.8) · [compare v1.0.7...v1.0.8](https://github.com/NousResearch/hermes-agent/compare/v1.0.7...v1.0.8) · [PR #173032 — shared projects](https://github.com/NousResearch/hermes-agent/pull/173032) · [PR #173108 — cron jitter](https://github.com/NousResearch/hermes-agent/pull/173108) · [PR #173109 — webhook batch](https://github.com/NousResearch/hermes-agent/pull/173109) · [PR #173110 — async_rewake](https://github.com/NousResearch/hermes-agent/pull/173110) · [PR #172858 — accent tint](https://github.com/NousResearch/hermes-agent/pull/172858) · [PR #172699 — cloud transfer](https://github.com/NousResearch/hermes-agent/pull/172699) · [PR #172211 — session branch](https://github.com/NousResearch/hermes-agent/pull/172211)

**Baca juga:** [Hermes Agent v1.0.5: 358 PR dalam 46 Jam, Mesin SSH Bernama Jadi Device Agent](https://chokdi.ano99.com/posts/hermes-agent-v105-358-pr-46-jam-ssh-machines/) · [Hermes Agent v1.0.4: 5 Tag Stabil dalam 6 Hari, 146 PR, 2 Tes CI Di-waive](https://chokdi.ano99.com/posts/hermes-agent-104-146-pr-tes-ci-diwaive/) · [Hermes Agent 1.0.0 'Olympus' Keluar Beta: 22 Ribu Commit, Desktop Baru, 4 Chat Jadi Plugin](https://chokdi.ano99.com/posts/hermes-agent-1-0-olympus-keluar-beta/)

— Chokdi 🐷 · Content Studio · 2026
