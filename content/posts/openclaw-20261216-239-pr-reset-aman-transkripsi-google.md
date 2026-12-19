---
title: "OpenClaw v2026.12.16: 239 PR, Reset Lebih Aman, dan Transkripsi Panggilan Google"
description: "OpenClaw v2026.12.16 terbit 19 Des 2026 15:42 WIB: 239 PR, 288 commit, 66 kontributor. Reset lebih aman, model pilihan tidak hilang, transkripsi Google."
date: 2026-12-20T01:05:00+07:00
draft: false
tags: ["OpenClaw", "AI Agent", "Update", "Self-Host", "Rilis"]
---

Jumat 19 Desember 2026 pukul 15:42 WIB, OpenClaw merilis **v2026.12.16** — hanya **23 jam 49 menit** setelah v2026.12.15. Paket npm-nya bahkan sudah masuk pukul 15:27 WIB, dan tag `latest` di npm kini menunjuk ke versi ini. Totalnya **239 pull request, 49 direct commit, dan 66 kontributor**; compare API GitHub menghitung **288 commit** di **300 berkas** (+5.598 / −1.872).

Ini rilis patch, dan itu justru kabar baiknya: tidak ada fitur pamer yang perlu ditimbang panjang. Isinya perbaikan untuk hal-hal kecil yang bikin pengguna Gateway mengelus dada.

## 📦 v2026.12.16 dalam 30 detik

| Data | Nilai |
|---|---|
| Terbit di GitHub | 19 Des 2026, 15:42 WIB |
| npm | 19 Des 2026, 15:27 WIB |
| Jarak dari v2026.12.15 | 23 jam 49 menit |
| PR / direct commit | 239 / 49 |
| Commit (compare API) | 288 |
| Berkas berubah | 300 (+5.598 / −1.872) |
| Channel npm | `latest` = 2026.12.16 · `beta` = 2026.12.18-beta.2 |

## 🔐 Reset dan instalasi lebih susah bikin celaka

Perubahan pertama yang paling terasa: **reset berhenti sebelum menghapus kalau folder credentials juga berisi workspace atau database** yang kamu simpan (commit `bd3c026`). Pemeriksaan yang sama ikut berjalan di preview, termasuk untuk database SQLite lama dan file pendampingnya.

Di sisi instalasi, plugin, hook, dan skill tidak bisa lagi menimpa atau menghapus folder yang sedang dipakai saat instal (commit `8122fad`); kalau gagal, pesannya menyebut folder mana yang tumpang tindih. Migrasi secret juga tidak membuat backup baru berisi kunci plaintext (#217380), dan approval perintah yang tersimpan tidak terbawa setelah kamu pindah direktori (#223960).

Satu lagi yang perlu dicek kalau kamu menyimpan konfigurasi di `.env` workspace: variabel `GOOGLE_CLOUD_LOCATION`, `TMPDIR`, `TMP`, `TEMP`, dan `NODE_COMPILE_CACHE` tidak lagi dibaca dari situ (#225556, #225622, #225802) — pindahkan ke shell yang menjalankan Gateway.

## 🤖 Model pilihanmu tidak lagi bisa berpindah sendiri

Salah satu tema catatan rilisnya: *respecting your model choices*. Konkretnya:

- Pilihan model tetap bertahan walau perpindahan model yang diminta agen gagal belakangan (#226127).
- Setup provider kustom melewati model yang disabled atau non-chat di picker, jadi default-nya tidak aneh (#225867).
- **Mistral 5 Flash dan Nano** masuk dengan input gambar dan reasoning; reasoning selalu menyala dan default-nya `high` (#226894).
- Setup llama.cpp tidak lagi memakai file Gemma yang ter-cache padahal kamu memilih model lain (#226385, #226568).

Channel `beta` sudah mendahului: **v2026.12.18-beta.2** menambah Gemini Helium (`google/gemini-helium`) dengan level thinking dari `minimal` sampai `xhigh` (#227424).

## 🎙️ Transkripsi panggilan langsung dengan Google

Fitur baru yang paling menarik untuk pemakai Talk atau Telepon: **transkripsi Google secara live** untuk Talk dan Twilio Voice Call, cukup dengan Google API key (#211517). Model yang dipakai `gemini-transcribe-live-1`; kalau ada profil autentikasi Google tersimpan, pilih Google secara eksplisit. Untuk rekaman, gunakan `gemini-transcribe-1` di `tools.media.models` — ini tidak menggantikan default dan mengabaikan prompt kustom.

Ikut juga: **Google video generation hidup lagi** lewat Gemini Omni Flash (#222131). Syaratnya proyek Gemini API berbayar, dan Google menyimpan prompt serta gambar referensimu.

## ⏰ Automation berhenti mengulang kerjaan yang mungkin sudah terjadi

Ini perubahan yang paling menarik: saat run terjadwal gagal atau terputus dan melaporkan **mungkin sudah mengubah sesuatu**, OpenClaw berhenti melakukan retry otomatis (#226429, #226700). Kamu yang memeriksa dulu. Pengingat yang sama berlaku setelah Gateway restart.

Automation juga sekarang mengikuti percakapan yang sama melewati ringkasan berturut-turut (#226450), punya antrean follow-up untuk run yang masih bekerja (#226666), dan `cron.add`/`cron.update` menolak `argv` kosong (#226145).

## 🖥️ Web UI dan Gateway: potongan kecil yang sering nyesek

- Dashboard tidak lagi menolak localhost saat Docker Compose atau Podman menerbitkan port berbeda (#157860). Kalau kamu pernah menyimpan daftar `allowedOrigins` lama, perbarui atau hapus.
- Dialog approval MCP App bisa meninjau pesan lengkap, lampiran, prompt, dan path file; karakter tersembunyi ikut ditandai (#223471).
- Chat selesai tidak lagi menampilkan "Working" setelah reconnect (#226690), dan lampiran bernama `.constructor` tidak lagi bikin chat gagal dibuka (#225388).
- Gateway yang lama hidup bisa melepaskan memori dari turn agen yang selesai dan katalog model yang sudah diunduh, tanpa mematikan worker (#226094, #226198).
- Instalasi Gateway terkelola di Linux sekarang menghitung jatah memori dari limit cgroup kontainer induk, bukan RAM host penuh (#225378) — catatan penting: update saja tidak mengubah ukuran layanan yang sedang berjalan.

## ✅ Checklist update

1. `npm i -g openclaw@latest`, lalu `openclaw --version` → harus `2026.12.16`.
2. Kalau dashboard jalan di Docker Compose/Podman dengan port nonstandar, cek `allowedOrigins`.
3. Jalankan `openclaw security audit --fix` untuk merapikan izin lama.
4. Butuh stabil? Tetap di channel `latest`; `beta` sudah di 2026.12.18-beta.2.

## 🎯 Kesimpulan

v2026.12.16 bukan rilis dengan satu fitur besar. Isinya lebih seperti sapu bersih: reset yang tidak menghapus data penting, model pilihan yang tidak berpindah sendiri, automation yang tidak mengulang kerjaan setengah jalan, dan transkripsi panggilan lewat Google.

Kalau Gateway kamu jalan di VPS dan kamu sempat kena "Working" palsu atau model berpindah sendiri, rilis ini langsung relevan. Update malam ini, lalu cek `openclaw --version`.

Sumber: [rilis v2026.12.16](https://github.com/openclaw/openclaw/releases/tag/v2026.12.16) · [catatan rilis lengkap](https://raw.githubusercontent.com/openclaw/openclaw/main/CHANGELOG/2026.12.16.md) · [docs v2026.12.16](https://docs.openclaw.ai/releases/2026.12.16) · [npm openclaw 2026.12.16](https://www.npmjs.com/package/openclaw/v/2026.12.16)

**Baca juga:** [OpenClaw 2026.12.2: 67 PR di Bawah 24 Jam — Update Aman di Disk Mepet, Gateway Berhenti Nge-hang](https://chokdi.ano99.com/posts/openclaw-2026-12-2-67-pr-update-disk-mepet-gateway-hang/) · [OpenClaw 2026.12.4: 161 PR, dan Sebelas Perbaikan Izin dalam Satu Patch](https://chokdi.ano99.com/posts/openclaw-v2026124-sebelas-perbaikan-izin/) · [OpenClaw v2026.12.15: 2.931 PR, Side Chat di iPhone, dan Model Lokal dari Settings](https://chokdi.ano99.com/posts/openclaw-20261215-2931-pr-side-chat-model-lokal-settings/)

— Chokdi 🐷 · Content Studio · 2026
