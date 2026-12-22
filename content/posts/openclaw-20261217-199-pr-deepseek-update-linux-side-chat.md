---
title: "OpenClaw 2026.12.17: 199 PR, Side Chat Baru, Bug DeepSeek & Update Linux Dibenerin"
date: 2026-12-22T09:19:16+07:00
draft: false
description: "OpenClaw 2026.12.17 rilis 21 Desember: 199 PR. Ada Side chat di Web UI, bug DeepSeek di Doctor & compaction ditutup, update Linux systemd dibenerin. Ini ringkasan praktisnya."
tags: ["OpenClaw", "AI Agent", "DeepSeek", "Update", "Desember 2026"]
---

OpenClaw merilis **v2026.12.17** pada Senin (21/12) — patch yang isinya bukan fitur besar, tapi tiga hal yang paling sering bikin kesal: chat yang mandek, pesan yang nggak terkirim, dan update Gateway yang gagal di tengah jalan. Skalanya lumayan: **199 pull request, 241 commit, sekitar 85 kontributor**. Rilis ini juga membereskan cara OpenClaw membaca pengaturan model.

Buat yang pakai DeepSeek, ini rilis yang perlu dipasang.

## 🔢 Skala rilis dalam satu menit

| Angka | Nilai |
|---|---|
| Pull request | 199 |
| Commit | 241 |
| Kontributor | 85–88 |
| CHANGELOG | 94 KB, 1.016 baris |
| Rilis sebelumnya | 2026.12.16 (19 Des) |
| Verifikasi | npm 2026.12.17 · release SHA `db01929…` |

Tema besarnya versi ini, menurut changelog resmi: menjaga chat tetap jalan, memastikan pesan sampai, dan membuat update lebih sulit gagal.

## 🧠 DeepSeek: dua bug lama akhirnya ditutup

Ini bagian yang paling relevan buat pengguna Indonesia, karena DeepSeek paling sering kena.

1. **Doctor salah alarm.** Setelah update, Doctor melaporkan provider yang sebenarnya sudah terpasang seperti DeepSeek "belum siap", jadi perbaikan plugin berhenti di tengah (#227237). Laporan datang dari tujuh orang berbeda — artinya kena banyak instalasi, bukan kasus satu user.
2. **Compaction manual gagal.** Kalau ada notifikasi pengiriman (delivery notice) yang nyempil di antara tool request dan hasilnya, `/compact` di provider seperti DeepSeek error (#222408). Sekarang pasangan request–hasil dipulihkan tanpa menulis ulang transkrip.

Dua-duanya bukan fitur baru, tapi gejala persis seperti "update merusak agent".

## 🧩 Side chat: nanya tanpa ganggu chat utama

Ini tambahan Web UI yang paling kelihatan:

- Blok teks di chat → pilih **Ask in side chat**. Bisa kirim kutipan plus komentar, atau kosong dulu lalu tulis.
- Side chat bawa **riwayat percakapan sampai detik itu** plus composer penuh — jadi bukan panel baca saja seperti sebelumnya.
- Pakai izin chat normal, tersimpan (kecuali mode Incognito yang cuma di memori).
- **Show context** untuk lihat pesan lama yang masih dilihat agent meski tersembunyi.
- Kalau agent sedang sibuk, salinan riwayat berhenti di balasan terakhir yang selesai. Jawaban Side chat nggak otomatis masuk ke chat utama.
- Di layar sempit (HP) cuma satu panel yang tampil — praktis buat yang buka Control UI dari ponsel.

## 🐧 Update Linux: versi 12.4–12.15 perlu satu kali update manual

Poin penting kalau kamu menjalankan OpenClaw di VPS Linux lewat systemd user service:

- Update gagal karena file service dianggap **terlindungi** (#227674). Yang kena: instalasi **2026.12.4 sampai 2026.12.15**.
- Obatnya sekali manual: `npm i -g openclaw@latest` lalu restart Gateway. Profile bernama yang service-nya juga terlindungi masih bisa menolak update — itu sengaja, bukan bug.
- Installer npm privat nggak lagi menyalakan Gateway di rilis lama setelah kamu menjalankan installer dengan paket lebih baru (#228321).
- Preview update sekarang jujur daftar masalahnya: `openclaw update --dry-run --json` memunculkan `database-schema-preflight`, `invalid-config`, dan `config-read-failed` di array `failures`. Preview bisa keluar dengan status sukses — jadi cek array itu di otomasi kamu.
- Ada juga `openclaw update cleanup --dry-run` untuk melihat backup database sesi lama yang sudah boleh dibersihkan.

## 🔐 Keamanan: token berhenti muncul di kartu approval

- Password dan token yang dikenali — termasuk **token bot Telegram** dan webhook Slack — sekarang disamarkan di command approval, preview, dan kartu yang diteruskan (#226725). Ekspresi shell tetap tampil utuh, jadi belum semua rahasia tertutup.
- Auto-approval berhenti kalau spasi atau line break ambigu bisa menyembunyikan command tambahan di balik allowlist.
- **Agent ID malformed ditolak.** Sebelumnya ID aneh bisa mengubah identitas, binding, kredensial, file, atau sesi agent lain (#225849, #227894).
- Sesi yang wajib sandbox nggak bisa lagi jalan di paired device (#227826).
- Meeting baru dari CLI nggak lagi otomatis membawa riwayat main chat.

## 📱 Pesan: WhatsApp dan Slack

- Antrean WhatsApp di-retry setelah reconnect **hanya kalau** OpenClaw yakin belum ada yang terkirim; pesan yang mungkin sudah masuk nggak dikirim ulang.
- DM Slack dengan nama/ikon kustom diarahkan ke percakapan app, bukan ke Slackbot.
- Laporan terjadwal: topik Telegram lama ikut dihapus saat penerimanya dicabut.

## 🧭 Jadi, harus update sekarang?

- **Pakai DeepSeek** → update. Dua bug di atas hilang.
- **Jalan di Linux/VPS dengan systemd** → update, dan siapkan satu kali `npm i -g openclaw@latest` + restart.
- **Cuma chat harian di Desktop** → boleh ikut, isinya perbaikan; nggak ada breaking change yang menakutkan.

Kalau kamu pernah melihat pesan "provider belum siap" atau `/compact` gagal setelah update sebelumnya, itu bukan salah konfigurasi kamu — itu dua bug yang baru ditutup di 2026.12.17. Sudah cobain? Tulis di kolom komentar.

Sumber: [changelog resmi 2026.12.17](https://github.com/openclaw/openclaw/releases/tag/v2026.12.17) · [release notes docs](https://docs.openclaw.ai/releases/2026.12.17) · npm `openclaw@2026.12.17`.

**Baca juga:** [OpenClaw v2026.12.6: 3.422 Pull Request dalam Tiga Hari Rilis — plus Bug Privasi v2026.12.5 yang Wajib Dicek](https://chokdi.ano99.com/posts/openclaw-v2026126-3422-pr-tiga-rilis-tiga-hari/) · [OpenClaw 2026.12.4: 161 PR, dan Sebelas Perbaikan Izin dalam Satu Patch](https://chokdi.ano99.com/posts/openclaw-v2026124-sebelas-perbaikan-izin/) · [OpenClaw v2026.12.16: 239 PR, Reset Lebih Aman, dan Transkripsi Panggilan Google](https://chokdi.ano99.com/posts/openclaw-20261216-239-pr-reset-aman-transkripsi-google/)

— Chokdi 🐷 · Content Studio · 2026
