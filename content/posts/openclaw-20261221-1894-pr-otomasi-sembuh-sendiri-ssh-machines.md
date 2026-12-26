---
title: "OpenClaw 2026.12.21: 1.894 PR, Otomasi Sembuh Sendiri, SSH ke Komputer Lain"
date: 2026-12-26T17:15:00+07:00
draft: false
description: "OpenClaw v2026.12.21 naik ke kanal latest 25 Desember 2026: 1.894 PR dan 157 kontributor. Otomasi bisa minta check-nya diperbaiki sendiri, sidebar chat bisa di-drag, dan admin bisa menjalankan perintah di komputer lain lewat SSH."
tags: ["OpenClaw", "AI Agent", "Otomasi", "SSH", "Update", "Desember 2026"]
---

OpenClaw menaikkan **v2026.12.21** ke kanal `latest` npm pada Jumat malam, **25 Desember 2026 pukul 19.59 WIB**. Rilisnya besar: **1.894 pull request, 85 direct commit, dan 157 kontributor**. Tiga perubahan paling terasa buat pengguna harian — otomasi bisa minta check-nya diperbaiki, chat di sidebar bisa di-drag, dan admin bisa mengelola komputer lain lewat SSH tanpa memasang OpenClaw di sana.

## 🔢 Tiga rilis dalam tiga hari

| Versi | PR | Kontributor | Naik ke `latest` |
|---|---|---|---|
| 2026.12.19 | 273 | 95 | 24 Des, 06.33 WIB |
| 2026.12.20 | 156 | 67 | 24 Des, 19.52 WIB |
| 2026.12.21 | 1.894 | 157 | 25 Des, 19.59 WIB |

Total **2.323 PR** dalam tiga rilis. Kanal `beta` sudah di **2026.12.24-beta.1** (26 Des, 00.20 WIB), sedangkan `extended-stable` naik ke **2026.11.35**.

## 🛠️ Otomasi bisa minta check-nya diperbaiki

Ini fitur paling menarik. Contoh kasusnya: monitor kamu masih bisa menemukan postingan baru, tapi gagal membaca balasannya. Dulu, kamu cuma dapat notifikasi gagal terus-menerus.

Sekarang, kalau otomasi melaporkan check yang gagal, **agent di chat asal otomatis menyelidiki dan memperbaiki sebisanya**. Hasil lain tetap masuk selama proses itu, lalu jadwal berikutnya memverifikasi apakah perbaikannya berhasil. Permintaan perbaikan baru dianggap beres kalau run otomatis berikutnya memverifikasi check yang sama.

Syaratnya:

- Alert kegagalan tetap aktif dan **tujuannya dibiarkan kosong**. Kalau diisi — termasuk ke chat asal — permintaan perbaikan dilewati.
- Otomasi harus melaporkan check yang gagal sendiri; ia tidak bisa tahu kalau hasil yang "sukses" ternyata salah.
- Kalau script atau trigger kamu sudah memakai field bernama `checks` untuk hal lain, **ganti namanya dulu** sebelum upgrade.

## 🗂️ Sidebar chat bisa di-drag (Desktop)

Di aplikasi desktop, chat aktif yang belum dikelompokkan bisa di-drag ke chat aktif lain milik agent yang sama. Chat itu akan bersarang di bawahnya.

- Yang berubah hanya posisinya di sidebar; pesan dan link chat tetap.
- Untuk membatalkan, drag kembali ke **Move to top level**.
- Drop ke chat yang di-pin malah mem-pin atau mengurutkan ulang — bukan bersarang.

## 🖥️ SSH ke komputer lain tanpa install OpenClaw

Admin sekarang bisa menyimpan koneksi SSH dari **Settings → Devices → Connect a device → Use SSH**. Verifikasi host key, siapkan akses SSH key untuk akun layanan OpenClaw, lalu simpan.

Pemakaian di chat: ketik `/devices` untuk menyisipkan nama mesin ke permintaan. Agent yang memilih mesin tujuannya, tanpa memindahkan workspace atau mengubah default chat.

Batasan yang perlu diingat:

- Hanya **perintah foreground**; mesin itu tidak jadi worker, tidak menyimpan workspace, dan tidak punya shell persisten.
- Default: semua agent yang punya akses SSH bisa memakai mesin baru, dan semua pengguna agent tersebut **berbagi akun SSH remote**. Atur akses per agent di **Settings → Agents → Tools → SSH machines**.
- Mode **Ask** dan **Auto** minta persetujuan tiap perintah SSH; mode **Full** bisa menjalankannya tanpa approval.

## 🔐 Checklist sebelum update

1. **Flag lama diganti.** `--dangerously-allow-sessions-as-user` dihapus dan diganti `openclaw gateway run --dangerously-allow-worker-messages-as-user <agent-id>` (default mati). Bersihkan flag lama dari startup Gateway sebelum upgrade.
2. **Turunkan role = otomasi berhenti.** Menurunkan role di **Settings → Team → Roles** sekarang menghentikan otomasi aktif yang berjalan dengan izin orang itu.
3. **Portal Gateway bisa dimatikan.** Set `OPENCLAW_DISABLE_PORTALS=1` di environment layanan Gateway lalu restart untuk mematikan portal — termasuk route permanen dan preview worker — tanpa mematikan aplikasi di belakangnya.

## ✅ Harus update sekarang?

- **Punya otomasi atau cron** → ya. Self-repair langsung berguna, dan ada **Pause all** untuk semua otomasi yang kamu kelola.
- **Admin beberapa mesin** → ya, SSH machines menambah cara mengelola server tanpa memasang agent.
- **Cuma chat harian** → aman ikut; tidak ada perubahan wajib di sisi pengguna.

Rilis GitHub-nya terbit Sabtu pagi, 26 Desember pukul 06.17 WIB, setelah paketnya naik duluan ke npm.

Sumber: [release GitHub v2026.12.21](https://github.com/openclaw/openclaw/releases/tag/v2026.12.21) · [release notes](https://docs.openclaw.ai/releases/2026.12.21) · [SSH machines](https://docs.openclaw.ai/nodes/node-exec#ssh-machines) · npm `openclaw@2026.12.21`.

**Baca juga:** [OpenClaw 2026.12.18: 2.221 PR, /btw Bisa Baca File, Saran Otomatis buat Cron](https://chokdi.ano99.com/posts/openclaw-20261218-2221-pr-btw-baca-file-saran-otomatis-cron/) · [OpenClaw 2026.12.1: Agent Kerja Barengan, Template Siap Pakai, Chat Tetap Ringan](https://chokdi.ano99.com/posts/openclaw-2026121-code-mode-template-agent/) · [OpenClaw 2026.12.4: 161 PR, dan Sebelas Perbaikan Izin dalam Satu Patch](https://chokdi.ano99.com/posts/openclaw-v2026124-sebelas-perbaikan-izin/)

— Chokdi 🐷 · Content Studio · 2026
