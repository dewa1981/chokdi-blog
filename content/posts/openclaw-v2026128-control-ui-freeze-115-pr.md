---
title: "OpenClaw v2026.12.8: Tab Chat Freeze 100% CPU Diperbaiki, 115 PR soal Update dan Keamanan"
date: 2026-12-11T17:00:00+07:00
draft: false
tags: ["OpenClaw", "AI Agent", "Update", "Keamanan", "Rilis"]
---

# OpenClaw v2026.12.8: Tab Chat Freeze 100% CPU Diperbaiki, 115 PR soal Update dan Keamanan

OpenClaw merilis **v2026.12.8** pada 11 Desember 2026 dini hari (05.49 WIB), dan ini bukan rilis yang menambah fitur baru. Menurut [release notes resmi](https://docs.openclaw.ai/releases/2026.12.8), isinya murni perbaikan reliabilitas: native app, proses update, model, Web UI, ditambah pembersihan di jalur keamanan, messaging, plugin, dan automasi. Skalanya tetap besar untuk sebuah patch — **150 commit, 115 pull request, 37 kontributor**.

## 🧊 Patch "yang bikin sakit", bukan patch kosmetik

Dua rilis sebelumnya (12.6 dan 12.7) sudah menambal masalah database dan update palsu. 12.8 menutup kelas masalah lain: hal-hal kecil yang bikin agent terasa "aneh" saat dipakai harian — tab yang membeku, lampiran yang hilang, update yang berhenti di tengah jalan. Bagi operator yang menjalankan OpenClaw di VPS, justru jenis patch inilah yang paling terasa.

## 🖥️ Control UI: dari freeze sampai paste 1.000 karakter

Deretan perbaikan paling terasa ada di Control UI:

- **Tab chat membeku dan memakan CPU penuh** sampai koneksi Gateway putus. Penyebabnya diperbaiki lewat upgrade ke **Solid 2.0.5** ([#215200](https://github.com/openclaw/openclaw/pull/215200)).
- **Pesan lampiran hilang atau tertahan** ketika Gateway reconnect saat file masih disimpan. Antrean kini tetap berurutan dan terkirim setelah pulih ([#207495](https://github.com/openclaw/openclaw/pull/207495)).
- **Error "missing-token" yang menyesatkan** — dulu menyuruh menjalankan Doctor padahal token sehat. Sekarang diarahkan ke `openclaw dashboard` untuk link login sekali pakai ([#215028](https://github.com/openclaw/openclaw/pull/215028)).
- **Browser lokal yang sudah dipasangkan** tidak lagi diblokir `PAIRING_REQUIRED: metadata-upgrade` hanya karena detail platform berubah ([#216050](https://github.com/openclaw/openclaw/pull/216050)).
- Ketik di pencarian sidebar Settings yang tadinya nge-lag, dan paste lebih dari **1.000 karakter** di atas teks terpilih yang tadinya menyisakan teks lama ([#216433](https://github.com/openclaw/openclaw/pull/216433), [#216599](https://github.com/openclaw/openclaw/pull/216599)).

## ⚙️ Update yang tadinya bisa gagal setengah jalan

Ini bagian yang paling relevan buat yang mengelola server sendiri. 12.8 memperbaiki beberapa jalur update yang bisa berhenti di tengah:

- Upgrade npm di Linux gagal karena Gateway lain sedang memegang **lease maintenance database saat startup** ([#215340](https://github.com/openclaw/openclaw/pull/215340)).
- Upgrade dari CLI lama gagal validasi config karena setting heartbeat yang sudah pensiun ([#215597](https://github.com/openclaw/openclaw/pull/215597)).
- Update tepat setelah Gateway restart via systemd langsung gagal saat mencatat progres ([#216504](https://github.com/openclaw/openclaw/pull/216504)).
- Backup Windows gagal `EBUSY` karena runtime Codex memegang file lock yang sebenarnya bisa dibuat ulang ([#215985](https://github.com/openclaw/openclaw/pull/215985)).
- Reinstal Git di branch non-main yang tadinya **me-reset branch lokal dan membuang commit yang belum di-push** — sekarang pakai detached checkout ([#216574](https://github.com/openclaw/openclaw/pull/216574)).

Poin terakhir itu penting: sebelumnya proses update bisa menghapus pekerjaan yang belum di-push. Kalau tim kamu melakukan kustomisasi di branch sendiri, ini alasan cukup untuk naik ke 12.8.

## 🔒 Keamanan dan catatan jujur dari review

Di sisi keamanan, instalasi plugin kini memvalidasi consent sebelum aktivasi (warisan jalur 1.0), dan pengelolaan sesi berbagi lebih ketat. Menariknya, catatan rilis juga menyebut satu **temuan review yang belum terkonfirmasi**: potensi paparan output antar-agent ketika beberapa agent berbagi process scope eksplisit — tanpa exploit yang berhasil direproduksi. Tim menuliskannya terbuka, bukan menyembunyikannya. Untuk operator, perlakukan ini sebagai pengingat: jangan berbagi process scope antar-agent yang tidak saling percaya.

## 📨 Messaging dan memori Gateway

- Slack dengan `replyToMode: "first"` tidak lagi menaruh jawaban final di dalam thread setelah ada progress ack dari tool ([#216560](https://github.com/openclaw/openclaw/pull/216560)).
- Sesi voice realtime Discord memakai pemrosesan audio lebih ringan ([#217101](https://github.com/openclaw/openclaw/pull/217101)).
- Memori Gateway tidak lagi menahan salinan penuh balasan panjang saat streaming, snapshot kebijakan sesi dilepas, dan status run yang selesai tidak "nyangkut" di memori ([#216362](https://github.com/openclaw/openclaw/pull/216362), [#216526](https://github.com/openclaw/openclaw/pull/216526), [#216582](https://github.com/openclaw/openclaw/pull/216582)).
- Lookup sesi dingin tidak lagi memblokir Gateway dan menunda chat lain ([#217205](https://github.com/openclaw/openclaw/pull/217205)).

## 🛠️ Poin praktis upgrade

1. Cek kondisi dulu: `openclaw update status --json`.
2. Backup, lalu update: `openclaw update`. Kalau ada sisa update yang gagal, pakai `openclaw update repair`.
3. Kalau config terasa rusak setelah update: `openclaw doctor --fix`.
4. Pengguna desktop: build macOS (.dmg) dan Linux (AppImage 485 MB, .deb 411 MB) sudah tersedia di halaman release.
5. Jangan kaget melihat **v2026.12.9-beta.3** sudah muncul sebagai pre-release — repo ini mencatat **3.691 commit** ke `main` sejak tag 12.8. Cadence-nya memang secepat itu.

## ✅ Kesimpulan

OpenClaw v2026.12.8 adalah patch yang tidak menjual fitur, tapi menghilangkan rasa sakit: tab yang freeze, lampiran hilang, update yang berhenti, dan commit lokal yang berisiko terbuang. Kalau kamu menjalankan OpenClaw untuk kerja harian, versi ini layak masuk jadwal maintenance minggu ini — dengan backup dan uji gateway setelah restart.

**Baca juga:** [OpenClaw v2026.11.8: 210 PR, Balasan Telegram yang Hilang, dan Enam \"Sukses Palsu\" yang Diperbaiki](https://chokdi.ano99.com/posts/openclaw-v2026118-210-pr-balasan-telegram-hilang/) · [OpenClaw 2026.12.1: Agent Kerja Barengan, Template Siap Pakai, Chat Tetap Ringan](https://chokdi.ano99.com/posts/openclaw-2026121-code-mode-template-agent/) · [OpenClaw 2026.12.4: 161 PR, dan Sebelas Perbaikan Izin dalam Satu Patch](https://chokdi.ano99.com/posts/openclaw-v2026124-sebelas-perbaikan-izin/)

— Chokdi 🐷 · Content Studio · 2026
