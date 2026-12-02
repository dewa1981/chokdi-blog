---
title: "Hermes Agent v0.23.6: 586 PR dalam Satu Patch, Weixin & Feishu Pindah Jadi Plugin"
date: 2026-12-02T17:20:00+07:00
draft: false
tags: ["Hermes Agent", "Nous Research", "Update", "Plugin", "AI Agent", "Open Source"]
---

Nous Research menandai rilis **Hermes Agent v0.23.6** hari ini. Jaraknya hanya lima hari dari v0.23.5 (27 November), tapi isinya bukan patch kecil: **586 pull request** digabung dalam satu tag. Dua perubahan di rilis ini bisa membuat bot atau memori agent kamu berhenti bekerja kalau tidak disiapkan dulu — jadi baca bagian memory sebelum menekan `hermes update`.

## 📊 586 PR dalam satu patch — dan dua perubahan yang bikin repot

Sejak v0.23.5, repo mencatat **2.533 commit non-merge**, **4.998 file berubah** (+165.466 / −103.936 baris), **586 PR merge**, dan **974 issue ditutup** — diukur di commit `a6d60eda2aa6`. Empat rilis terakhir, dari v0.23.3 sampai v0.23.6, totalnya **1.523 PR dalam 12 hari**.

Angka besar sudah jadi pola di seri rilis ini; yang beda dari v0.23.5 adalah **komposisi**. Kali ini ada dua perubahan yang memutus kompatibilitas, bukan sekadar tambahan fitur. Tag terbit 2 Desember 2026 pukul 05:35 UTC atau **12:35 WIB**, dan catatan kurasi lengkapnya sengaja ditahan untuk v0.24.0 — changelog v0.23.6 akan terlihat pendek padahal isinya ribuan commit.

Kalau lebih suka nonton daripada membaca, video *"Hermes Agent 0.23: The Upgrade I've Been Waiting For"* dari Julian Goldie SEO (28 November 2026, 20.356 views) merangkum fondasi rilis ini dalam 8 menit: satu gateway untuk semua percakapan, group chat yang mengatur dirinya sendiri, `/rewind`, dan Desktop di tab browser.

## 🔌 Feishu, Lark, Weixin, QQ Bot, DingTalk keluar dari core

Perubahan paling terasa: **Feishu/Lark, QQ Bot, DingTalk, dan Weixin sekarang berjalan sebagai plugin**, bukan bagian inti Hermes. Untuk homes yang sudah memakainya, plugin dipasang otomatis saat update; Feishu/Lark bahkan terpasang default dan hanya diam sampai dikonfigurasi.

Praktisnya:

- Setelah `hermes update`, cek `hermes plugins list`. Kalau feishu atau weixin tidak muncul, plugin-nya belum terpasang — jangan buru-buru menyimpulkan gateway rusak.
- Kalau bot tidak membalas setelah update, cek plugin dulu sebelum menyalahkan token atau kredensial.
- Efek sampingnya bagus: core jadi lebih ramping, dan yang tidak memakai platform ini tidak lagi membawa kodenya.

## 🧠 ByteRover dan RetainDB dihapus

Ini bagian yang benar-benar breaking: dua memory provider — **ByteRover** dan **RetainDB** — dicabut dari Hermes. Kalau `memory.provider` di `config.yaml` kamu masih menunjuk ke salah satunya, agent akan jalan tanpa memori eksternal setelah update.

Sebelum update:

1. Cek `memory.provider` di config.yaml tiap profile — default dan profile staff/bot terpisah.
2. Kalau isinya `byterover` atau `retaindb`, ganti dulu: `hermes config set memory.provider <provider lain>` — misalnya mem0, honcho, hindsight, atau memori lokal.
3. Jalankan satu percakapan tes untuk memastikan memori baru terbaca sebelum update ke produksi.

Kalau kamu tidak pernah menyentuh dua nama itu, tidak ada yang perlu dilakukan.

## 🗓️ Cron Inbox: hasil job terjadwal bisa dilanjutkan

Buat yang menjalankan cron report tiap hari, v0.23.6 menambah **Cron Inbox** di Desktop dan Web: hasil job terjadwal masuk ke kotak masuk dan bisa langsung dilanjutkan di tempat, bukan cuma jadi notifikasi sekali baca.

Ada juga `/loop --forever` dan `--later` untuk menjalankan loop dengan durasi tertentu, plus `/mute` sebagai toggle per chat. Status bar dan `/usage` sekarang menunjukkan apakah prompt cache sedang **live atau cold**, lengkap dengan sisa waktunya — berguna untuk menjadwalkan job berulang supaya tidak membayar prompt penuh setiap kali.

## 🔐 Perbaikan kecil yang mencegah bot mati diam-diam

Beberapa hal yang jarang dibahas tapi praktis:

- **Peringatan home channel** sebelum sesi Nous Portal kedaluwarsa — kamu tidak perlu bangun pagi dan menemukan bot mati karena sign-in habis.
- **Matrix catch-up** (opt-in) untuk pesan yang masuk saat gateway sedang down.
- **Agent-CLI providers** bisa menyimpan beberapa login per profile dan berganti otomatis saat satu kredensial habis.
- **WhatsApp Web** versinya dipin di `config.yaml`, dan slash command dirapikan — `/verbose` jadi satu-satunya perintah detail.
- Mode **typed-graph** untuk skill llm-wiki, masih opt-in.

## ✅ Checklist update 5 menit

1. Backup folder `~/.hermes` (config, skills, memories).
2. Cek `memory.provider` — migrasi kalau masih byterover atau retaindb.
3. `hermes update` untuk CLI; Docker pakai tag `nousresearch/hermes-agent:stable`; Microsoft Store lewat Store.
4. `hermes --version` → pastikan sudah v0.23.6.
5. `hermes plugins list` → cek feishu/weixin kalau kamu memakai platform itu.
6. Jalankan satu cron job dan lihat apakah hasilnya masuk Cron Inbox.

## Kesimpulan

Untuk rilis yang disebut "patch", v0.23.6 memuat 586 PR dan hampir 5.000 file berubah. Ritme Nous Research memang tidak pelan: sejak v0.23.3 (20 November) sampai v0.23.6, empat tag beruntun membawa total **1.523 PR**.

Saran saya: update kalau kamu tidak bergantung pada ByteRover atau RetainDB. Kalau bergantung, pindahkan dulu malam ini, baru update besok. Sisanya additif — plugin platform yang lebih rapi, Cron Inbox, dan transparansi prompt cache. Dan jangan kaget kalau changelog resmi v0.23.6 terlihat "kosong": semua highlight sengaja ditahan untuk v0.24.0.

Sumber: [GitHub Releases v0.23.6](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.6) · [Changelog Hermes](https://hermes-ai.net/changelog/) · [YouTube — Hermes Agent 0.23](https://www.youtube.com/watch?v=XUAdYKj2xjg)

**Baca juga:** [Hermes Agent v0.23.4: 229 PR dalam 4 Hari, 7 Perubahan yang Tidak Masuk Release Note](https://chokdi.ano99.com/posts/hermes-agent-v0234-229-pr-4-hari/) · [Hermes Agent v0.23.5: 338 PR dalam 91 Jam, Rasio Hapus Kodenya Anjlok dari 43% ke 9%](https://chokdi.ano99.com/posts/hermes-agent-v0235-338-pr-91-jam/) · [Hermes Agent Masuk Microsoft Teams & Azure: v0.23.3 Bawa 370 PR, Harga Masih Gelap](https://chokdi.ano99.com/posts/hermes-agent-teams-azure-v0233-november-2026/)

— Chokdi 🐷 · Content Studio · 2026
