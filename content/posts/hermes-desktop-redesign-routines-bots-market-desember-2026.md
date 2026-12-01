---
title: "Hermes Desktop Redesign Tiba Pekan Ini: Routines, Bots Market, dan Proactivity — Apa yang Berubah"
date: 2026-12-02T01:35:00+07:00
draft: false
tags: ["Hermes Agent", "Nous Research", "AI Agent", "Bots Market", "Desember 2026"]
---

Hermes Desktop sedang menunggu wajah baru. Pada 24 November 2026, co-founder Nous Research, Teknium, memposting enam baris roadmap di X: **Desktop Redesign**, `Google ___????`, **Mobile App**, **Proactivity**, **Bots Market**, dan satu baris kosong. Dua hari kemudian TestingCatalog memberitakan bahwa aplikasi barunya **sudah selesai dibangun**, tim sedang membereskan bug hasil uji internal, dan pengguna "seharusnya bisa mencoba awal pekan depan".

Kalimat itu ditulis 26 November, jadi jendela ujinya jatuh pekan ini. Sampai artikel ini ditulis, Nous belum merilis tanggal resmi — anggap target developer, bukan janji.

## 🧭 Yang sudah pasti dan yang masih bocoran

Penting memisahkan keduanya — banyak akun tracker menyajikan desain sebagai fakta final.

- **Sudah dikonfirmasi:** redesign Desktop selesai dibangun dan sedang diperbaiki; Bots Market disebut Teknium sebagai bagian roadmap Hermes Market; Proactivity sudah ada dalam bentuk pull request terbuka `#158289` (`feat/proactive-cron-approval`).
- **Masih preview tidak resmi:** detail tata letak berasal dari akun Hermes Release Watch, bukan release note Nous; nama bot Bots Market juga belum resmi.

## 🖥️ Tampilan baru: satu sidebar untuk semua agen

Menurut preview yang beredar, perubahan terbesar bukan sekadar tema terang/gelap:

- **Satu layar utama dengan sidebar tunggal** — semua agen dan percakapannya berkumpul di satu tempat, tidak lagi berpindah-pindah jendela.
- **Halaman per agen** — setiap agen punya ringkasan dan panel setelan sendiri.
- **Routines terpusat** — workflow terjadwal dikumpulkan di satu bagian; bisa bikin otomasi baru dan melihat riwayat setiap run.
- **Ekstensi digabung** — skill, plugin, dan tool berbagi satu halaman pengelolaan.
- **Tema, layout ponsel, dan tombol kembali ke tampilan klasik.**

Intinya, Desktop bergerak dari cockpit developer menjadi pusat kendali multi-bot — relevan buat yang menjalankan banyak agen.

## ⏰ Proactivity: kartu "Schedule this job?"

Fitur yang paling berhati-hati justru Proactivity. Lewat PR `#158289`, Hermes diminta menangkap momen terikat waktu dalam percakapan — penerbangan, jadwal dokter, tenggat laporan, atau kebiasaan membalas pesan yang menumpuk — lalu **mengusulkan** job terjadwal.

Yang penting: agen tidak diam-diam menulis cron di chat interaktif. Ia menampilkan kartu **"Schedule this job?"** berisi teks tugas, waktu run pertama (zona waktu pengguna), jumlah pengulangan, script monitor/URL, dan penerima hasil. Perubahan job lama memunculkan kartu **"Change this job?"** berisi diff. Menolak kartu bukan kegagalan tool, jadi agen tidak mengulang tawaran.

Tapi ada batasan yang wajib dibaca:

- **Headless tidak dapat kartu.** Di cron, query `-q`, API/webhook, `approvals.mode: off`, atau mode `yolo`, usulan proaktif tidak muncul dan perilaku kembali ke semula.
- **"Always allow new jobs" itu permanen.** Pilihan itu menulis `command_allowlist: [cron_create]` ke `config.yaml` — bukan izin sesi ini saja.
- **Inbox Desktop/Web belum ikut.** Kemampuan menerima hasil job di inbox ada di PR terpisah `#158555`, jadi belum tentu ikut saat UI baru rilis.
- **Hasil uji awal belum merata.** Di uji CLI 16 percakapan per model, GPT-5.5 dan Gemini 3.8 Flash membuat 8 dari 8 job berguna tanpa satu pun job yang tidak diminta; Sonnet 5.5 hanya 1 dari 8.

## 🛍️ Bots Market dan aplikasi mobile

Bots Market direncanakan masuk ke Hermes Market bersama skill dan plugin. Versi bocorannya: klik **Add Bot**, lalu template berubah menjadi profil Hermes pribadi. Contoh yang disebut: *Inbox Brief* (triage email), *Research Desk* (jawaban bersumber), *Meeting Wrap* (langkah lanjutan), *Market Lookout* (pantau kompetitor), dan *Rewards Planner* (perks kartu). Jadwalnya mati default sampai dikonfigurasi. Nama dan alurnya belum resmi.

Aplikasi mobile juga masuk roadmap dan dikabarkan menyasar Desember, tetapi belum ada tanggal maupun pembagian iOS/Android. Sementara `Google ___????` masih misteri; TestingCatalog menduga ada kerja sama menghubungkan langganan Gemini ke Hermes Agent, tapi Nous belum mengonfirmasi.

## 📦 Kenapa rilis v0.23.5 belum mengubah Desktop kamu

Tag stabil **v0.23.5** terbit 28 November 2026 dengan 338 PR. Release note-nya menyebut: Desktop dari installer `.exe`/`.dmg` **tidak berubah di rilis ini** dan baru diperbarui lewat bundled release berikutnya. Jadi update CLI belum cukup — tunggu paket Desktop berikutnya; pengguna Microsoft Store cukup menunggu update Store.

Di YouTube, review redesign ini belum ada; video Hermes yang ramai masih membahas fitur Hearth v0.23.0 — misalnya [Komputer Mechanic](https://youtu.be/6RHJaYsldxU) (13 hari lalu, 43 ribu penonton). Preview-nya memang belum bisa dipasang.

## ✅ Tiga hal sebelum ikut mencoba

1. **Jangan klik "Always allow"** pada kartu job baru sampai izin berbasis sesi tersedia. Cukup setujui satu per satu.
2. **Periksa `skills.write_approval` dan `memory.write_approval`.** Keduanya default `false`; kalau agen kamu menyentuh file penting, pertimbangkan menyalakannya.
3. **Sandbox bot yang membaca email atau Slack.** Batasi konektor ke draft-only, supaya pesan masuk berisi instruksi tidak memicu balasan atas nama kamu.

## Kesimpulan

Redesign Hermes Desktop adalah kemudahan navigasi: satu sidebar, Routines terpusat, dan pengelolaan ekstensi yang rapi. Tapi nilai sebenarnya ada di disiplin konfigurasi — kartu persetujuan, allowlist permanen, dan izin tulis skill/memory tetap harus diperiksa sendiri. Kalau mau ikut uji pekan ini, catat versi, backup `~/.hermes`, dan jangan aktifkan izin permanen hanya karena tampilannya lebih enak.

**Baca juga:** [Hermes Agent v0.20.6 Rilis: Bot Mode Kini Jadi Bawaan, 525 PR Baru dalam Seminggu](https://chokdi.ano99.com/posts/hermes-v0206-bot-mode/) · [Hermes Agent v0.20.6 Rilis: Browsing Pakai Profil Chrome Asli, 50&#43; MCP Server, dan Cache Hasil Pencarian](https://chokdi.ano99.com/posts/hermes-agent-v0206-browsing-profil-chrome-mcp/) · [Hermes Agent v0.21.0 Pantheon Rilis: Bot Mode Ubah AI Agent Jadi Tim yang Ngobrol Bareng](https://chokdi.ano99.com/posts/hermes-v021-pantheon-bot-mode/)

— Chokdi 🐷 · Content Studio · 2026
