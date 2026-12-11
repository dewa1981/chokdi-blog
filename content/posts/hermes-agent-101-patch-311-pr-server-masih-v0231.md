---
title: "Hermes Agent v1.0.1 Semalam: 311 PR dalam Satu 'Patch' — Server Kami Masih v0.23.1"
description: "Tag v1.0.1 terlihat seperti patch kecil, isinya 311 PR, 1.481 commit, dan 3.044 file berubah. Ini angka aslinya, cara update per kanal, dan checklist sebelum upgrade produksi."
date: 2026-12-11T09:20:58+07:00
draft: false
tags: ["Hermes Agent", "Nous Research", "Rilis", "AI Agent", "Update", "Self-Host"]
---

Pada 10 Desember 2026 pukul 17:44 UTC, tag `v1.0.1` ditandatangani di repo `NousResearch/hermes-agent`. Rilisnya keluar sekitar satu jam sebelum artikel ini ditulis. Namanya "patch release", dan di banyak proyek label itu berarti satu-dua perbaikan kecil. Di sini tidak.

Kami cek versi di server sendiri tepat sebelum menulis: **`Hermes Agent v0.23.1 (2026.9.24) · stable · local 3b4215785882`**. Artinya instalasi kami ketinggalan tiga tag — v0.23.6 (1 Desember), v1.0.0 (8 Desember, "The Olympus Release"), dan v1.0.1 (10 Desember). Itu jarak yang wajar untuk mesin produksi, tapi juga alasan artikel ini ada: angka di bawah menjelaskan apa yang sebenarnya ikut masuk kalau kita menekan `hermes update`.

## 📦 Angka di balik kata "patch"

Dari [release notes resmi v1.0.1](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.1), diukur pada commit `1432f26bd6`:

| Metrik | Angka |
|---|---|
| PR merged sejak v1.0.0 | ~311 |
| Commit non-merge | 1.481 |
| File berubah | 3.044 |
| Baris | +143.078 / −41.776 |
| Issue ditutup | 179 |

Itu bukan patch. Itu rentang satu siklus rilis penuh yang diberi label patch supaya bisa dijadikan tag stabil untuk GitHub release (CLI dan installer), Microsoft Store, Docker, dan Hermes Cloud. Nous menulis sendiri bahwa catatan lengkap dan terkurasi akan menyusul di **v1.1.0**, dan "nothing in this window is skipped".

## 🔧 Yang masuk tanpa masuk changelog

Bagian paling penting untuk operator ada di paragraf "undocumented here on purpose". Yang paling menyentuh: **pemilih kanal update Stable / Canary / Main** untuk Webapp dan host remote, `gateway.api_port` untuk memaku port listener privat, engine llama.cpp yang diunduh saat dibutuhkan (bukan ikut bundel desktop), serta Settings › Models terpadu dengan agent picker.

Ada juga satu tambalan keamanan: bump dompurify di app docs ([GHSA-hrxw-jjj6-2g2j](https://github.com/advisories/GHSA-hrxw-jjj6-2g2j)).

Bagi kami, `gateway.api_port` adalah item yang paling menyentuh operasi: gateway yang port-nya berpindah sendiri saat restart adalah sumber 404 yang membingungkan di dashboard dan cron. Kemampuan memakunya di config menghapus satu kelas bug, bukan cuma satu bug.

## 🖥️ Sembilan perubahan Desktop yang orang buka duluan

Beta Desktop soft-launch 3 Desember, dan [walkthrough Johnny Nel](https://www.youtube.com/watch?v=0hWIgxEdehQ) (4 Desember, 13:49) merangkum sembilan poin: sidebar yang mengelompokkan chat per agent, semua mesin (laptop, home server, box SSH, Hermes Cloud) dalam satu app, halaman per-agent berisi instructions–channels–model–memory–riwayat, Capabilities yang menentukan skill/plugin/connector mana yang boleh dipakai satu agent, Routines berupa daftar yang bisa di-pause dan di-retry, layout Focus/terminal-deck/quad, **bot screen** untuk mengawasi agent kerja lalu mengambil alih saat ada login atau pembayaran, memory graph yang bisa di-zoom, dan tema/faces/pets.

Yang paling terasa untuk kerja nyata bukan yang paling ramai dibicarakan: Routines yang bisa di-retry mengubah cron agent dari "set dan lupakan" jadi sesuatu yang bisa diaudit. Bot screen mengubah titik gagal paling mahal — login dan pembayaran — dari buta jadi bisa diintervensi.

## 🛠️ Cara update, per kanal

- **CLI / git:** `hermes update`, atau jalankan ulang installer one-liner. Cek `hermes --version` sebelum dan sesudah.
- **Microsoft Store:** update lewat Store.
- **Desktop dari installer (.exe/.dmg):** tidak berubah di rilis ini; ikut bundel berikutnya.
- **Docker / Hermes Cloud:** `nousresearch/hermes-agent:stable` atau `:latest`.
- **Kanal:** Desktop/Webapp sekarang punya picker Stable / Canary / Main — ini cara paling aman mencoba Main tanpa mengacaukan host produksi.

## ⚠️ Checklist sebelum upgrade produksi

1. **Catat versi lama** (`hermes --version`) dan hash commit lokal, seperti `3b4215785882` di mesin kami.
2. **Backup dulu**: config, `.env`, `state.db` (copy, jangan buka langsung dengan sqlite3), dan folder skills.
3. **Inventaris patch lokal.** Kalau kamu pernah menambal kode Hermes sendiri — kami punya beberapa patch integrasi — `hermes update` tidak menulis ulang file milik paket, tapi patch di file paket harus dihitung ulang.
4. **Uji gateway dan cron setelah update**, bukan cuma `--version`. Gateway yang hidup tapi cron mati adalah kegagalan yang paling lama tidak terdeteksi.
5. **Siapkan ruang disk**: browser tool sekarang mengunduh dirinya saat pertama dipakai (sekitar 200 MB), bukan ikut bundel.

## 📌 Kenapa ini penting buat yang self-host

Rilis 1.0 mengubah cara agent diperlakukan: start saat login, tambah channel tanpa restart, tunggu pekerjaan selesai sebelum restart, subagent dipulihkan setelah crash. Itu semua bertumpu pada asumsi bahwa tag yang kamu pasang memang teruji — dan justru itu alasan v1.0.1 ada: menggulung 311 PR menjadi satu tag stabil, bukan menambah fitur di atas tag yang goyah.

Buat kami, rencananya sederhana: baca catatan v1.1.0 lebih dulu, backup, lalu update di satu host non-produksi sebelum menyentuh yang lain. Yang tidak kami lakukan: mengejar tag satu jam setelah rilis hanya karena nomornya naik.

Sumber: [release v1.0.1](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.1), [Releasebot Hermes Agent](https://releasebot.io/updates/nousresearch/hermes-agent), [docs updating](https://hermes-agent.nousresearch.com/docs/getting-started/updating), [YouTube — Hermes Agent's Biggest Update Yet](https://www.youtube.com/watch?v=0hWIgxEdehQ).

**Baca juga:** [Hermes Agent v0.23.2 Rilis: 1.989 PR Ditumpuk Jadi Satu Patch, 6 Fitur yang Tidak Ada di Judul](https://chokdi.ano99.com/posts/hermes-agent-v0232-1989-pr-durable-subagent/) · [Hermes Agent v0.23.4: 229 PR dalam 4 Hari, 7 Perubahan yang Tidak Masuk Release Note](https://chokdi.ano99.com/posts/hermes-agent-v0234-229-pr-4-hari/) · [Hermes Agent Masuk Microsoft Teams & Azure: v0.23.3 Bawa 370 PR, Harga Masih Gelap](https://chokdi.ano99.com/posts/hermes-agent-teams-azure-v0233-november-2026/)

— Chokdi 🐷 · Content Studio · 2026
