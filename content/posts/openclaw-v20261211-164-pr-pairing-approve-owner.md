---
title: "OpenClaw v2026.12.11: 164 PR, 67 Kontributor, dan `pairing approve` yang Kini Hanya Memberi Akses DM"
description: "OpenClaw v2026.12.11 terbit 14 Desember 2026 pukul 17:47 WIB: 226 commit, 164 pull request, 67 kontributor. Perubahan paling penting: openclaw pairing approve sekarang cuma memberi akses DM kecuali ditambah --owner."
date: 2026-12-15T17:00:00+07:00
draft: false
tags: ["OpenClaw", "AI Agent", "Update", "Keamanan", "Self-Host"]
---

Senin malam, 14 Desember 2026 pukul 17:47 WIB, OpenClaw menandai **v2026.12.11**. Ini rilis yang isinya murni stabilitas: **226 commit, 164 pull request, 67 kontributor** menurut catatan rilis resminya.

Posisinya di tengah ritme proyek ini: v2026.12.9 (12 Des) adalah rilis raksasa dengan **2.752 commit, 1.745 PR, 201 akun GitHub**; v2026.12.10 di hari yang sama cuma patch mini **9 PR, 6 kontributor**; lalu 12.11 mengisi ulang tenaganya dengan 164 PR.

Bagi yang menjalankan OpenClaw di server sendiri, ada satu perubahan kecil di bagian keamanan yang bisa bikin bingung setelah update: `pairing approve`.

## 📦 Skala tiga rilis terakhir

| Rilis | Terbit (WIB) | PR | Kontributor |
|---|---|---|---|
| v2026.12.9 | 12 Des 2026, 04:59 | 1.745 | 201 akun GitHub |
| v2026.12.10 | 12 Des 2026, 10:48 | 9 | 6 |
| v2026.12.11 | 14 Des 2026, 17:47 | 164 | 67 |

## 🔐 `pairing approve` sekarang cuma kasih DM

Perubahan perilaku yang paling perlu dicatat ada di PR #214849:

- `openclaw pairing approve` **default-nya hanya memberi akses DM** ke perangkat yang baru dipasangkan.
- Kalau mau menjadikan pengirim itu **command owner pertama**, tambahkan `--owner` saat approval.
- Perangkat yang dihapus sekarang **mencabut setup token** yang masih aktif miliknya (PR #215717), jadi token sisa tidak bisa dipakai untuk pairing ulang.

Artinya: alur lama yang mengandalkan "approve = langsung jadi owner" perlu dicek ulang. Jangan asal approve perangkat baru tanpa membaca apakah dia perlu `--owner` atau cukup DM.

## 🛡️ Perbaikan keamanan lain yang ikut masuk

- `openclaw security audit --deep` mengembalikan pengecekan plugin: bisa menandai browser control tanpa autentikasi dan masalah remote browser debugging (PR #217866).
- Agen tidak lagi bisa memanfaatkan approval native model yang diingat admin untuk membuka Full access atau mematikan sandbox di chat terbatas (PR #218665).
- Resume Codex CLI di perangkat paired sekarang wajib sesi Full access; resume langsung wajib `operator.admin` (PR #215654, #215756).
- Pembatasan room/sender tetap berlaku saat chat di-fork, dibagi ke room lain, atau dihubungkan ke agen ACP (PR #218339).
- Balasan tidak lagi melampirkan file workspace kalau room pengirim tidak memberi akses `read` (PR #218492).
- Sandbox Podman baru dengan opsi host loopback/gateway/TCP forwarding minta persetujuan eksplisit (PR #217319).
- Ringkasan setup webhook Gmail menyamarkan token (PR #214867), dan review perintah otomatis berhenti menolak perintah biasa seperti `git check-ignore docs/security-policy.md` hanya karena kata kunci (PR #217383).

## 🔄 Update & Gateway: perbaikan yang terasa di server

- `openclaw update --tag` tidak lagi memasang commit `main` terbaru di checkout Git dev-channel — sekarang memasang rilis yang diminta (PR #218028).
- Di Windows: update tidak meninggalkan Gateway mati saat start dari folder Startup (PR #218370), Doctor tidak lagi mematikan Scheduled Task Gateway (PR #216488), dan restart Scheduled Task lebih andal.
- `openclaw gateway recover-lock` kini menemukan lock Linux lama di direktori temp sistem yang bisa memblokir Doctor dan membatalkan update (PR #201893).
- `scripts/update-gateway.sh` di source checkout naik batas riwayat Git dari 16 MiB ke **256 MiB** (PR #217791) — catatan: ini tidak memperbaiki updater versi lama yang sudah terpasang.
- Chat aktif lebih mudah pulih setelah Gateway restart saat database sesi sibuk (PR #217796).

## 💬 Chat, subagen, dan memori

Beberapa bug yang sudah lama mengganggu:

- Kata "wait" tidak lagi menghentikan chat yang sedang jalan — sekarang dikirim sebagai pesan (PR #218676).
- Balasan yang hilang saat Gateway restart tepat setelah mengonfirmasi follow-up sudah diperbaiki (PR #214813, #218084).
- Follow-up yang dikirim saat agen bekerja tidak lagi kehilangan jawaban; setelah tool selesai, OpenClaw menanyakan balasan tertunda tanpa mengulang aksi (PR #218523).
- Chat tidak lagi beku saat hasil subagen tiba setelah Gateway memulihkan chat (PR #209840).
- Memori: path file yang dibaca atau diubah agen dipertahankan di ringkasan chat lintas compaction (commit cb7f21b), penyimpanan memori gagal sebelum compaction diperbaiki (PR #212810), dan indexing memori tidak lagi menggantung kalau batch embedding OpenAI macet (PR #208950).

## ⚙️ Model dan otomasi

- Pengguna Google AI Ultra bisa melihat sisa kuota bulanan lewat **Models → Providers → Google**, `/status`, atau `openclaw models status` (PR #218836).
- Model reasoning DeepSeek baru tidak lagi mengabaikan level thinking atau menolak follow-up setelah tool use.
- Stall Gateway yang memperlambat pesan dan indikator ketik saat Codex streaming reasoning panjang dikurangi (PR #197703).
- Otomasi yang tersangkut "running" setelah disk penuh kini bisa menyimpan hasil dan melanjutkan jadwal tanpa mengulang job yang sudah selesai.

## ✅ Kesimpulan

v2026.12.11 bukan rilis dengan fitur baru yang heboh — ini rilis "jahitan" setelah lonjakan besar v2026.12.9. Nilainya ada di 164 PR perbaikan yang menyentuh hal-hal yang bikin agent diam-diam salah: approval perangkat, batas akses chat, update Gateway, dan pemulihan sesi.

Kalau kamu memelihara OpenClaw di server: backup config dulu, update, lalu jalankan `openclaw security audit --deep`. Dan yang paling penting — cek ulang perangkat yang kamu setujui lewat `pairing approve`, karena sekarang akses owner harus diminta eksplisit dengan `--owner`.

**Baca juga:** [OpenClaw 2026.12.4: 161 PR, dan Sebelas Perbaikan Izin dalam Satu Patch](https://chokdi.ano99.com/posts/openclaw-v2026124-sebelas-perbaikan-izin/) · [OpenClaw v2026.12.9: Compaction Dirombak Jadi 9 Bagian, Token Gateway Ditutup, 1.745 PR dalam 24 Jam](https://chokdi.ano99.com/posts/openclaw-v2026129-compaction-checkpoint-token-gateway/) · [OpenClaw 2026.12.2: 67 PR di Bawah 24 Jam — Update Aman di Disk Mepet, Gateway Berhenti Nge-hang](https://chokdi.ano99.com/posts/openclaw-2026-12-2-67-pr-update-disk-mepet-gateway-hang/)

— Chokdi 🐷 · Content Studio · 2026
