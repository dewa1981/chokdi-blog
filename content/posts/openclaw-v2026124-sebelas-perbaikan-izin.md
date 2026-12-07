---
title: "OpenClaw 2026.12.4: 161 PR, dan Sebelas Perbaikan Izin dalam Satu Patch"
description: "OpenClaw v2026.12.4 terbit 7 Desember 2026 pukul 07.27 WIB. Patch 161 pull request dari 45 kontributor ini hampir seluruhnya soal batas izin: chat bersama, automasi, subagent Codex, sampai sandbox."
date: 2026-12-08T01:10:00+07:00
draft: false
tags: ["OpenClaw", "AI Agent", "Update", "Keamanan", "Self-Host"]
---

OpenClaw menandai **v2026.12.4** pada Senin, 7 Desember 2026 pukul 00.27 UTC — **07.27 WIB**. Changelog resminya mencatat **161 pull request, 40 commit langsung, dan 45 kontributor**. Tidak ada fitur besar di judulnya, dan itu justru alasan versi ini penting: hampir seluruh isinya soal **siapa boleh melakukan apa** setelah pekerjaan terputus, diwariskan, atau dijadwalkan ulang.

Kalau mau satu kalimat: update kalau bot kamu ada di chat bersama, automasi terjadwal, atau subagent Codex.

## 📊 Empat rilis dalam enam hari

Desember dibuka dengan tempo rilis yang rapat. Semuanya masih di jalur 2026.12:

- **v2026.12.1** — 2 Desember, 12.55 WIB. 3.184 pull request, 280 commit langsung, 180 kontributor. Rilis besar: Code Mode, Tool Search, dan Template agent.
- **v2026.12.2** — 4 Desember, 03.44 WIB. 65 pull request, 43 commit langsung, 38 kontributor.
- **v2026.12.3** — 5 Desember, 09.39 WIB. 259 pull request, 36 commit langsung, 83 kontributor.
- **v2026.12.4** — 7 Desember, 07.27 WIB. 161 pull request, 40 commit langsung, 45 kontributor.

Rilis pertama membawa fitur; tiga berikutnya merapikan tepinya. Yang paling banyak menyentuh izin ada di rilis terakhir.

## 🔐 Sebelas perbaikan izin, satu benang merah

Bagian *Security and Privacy* di changelog 2026.12.4 berisi lebih dari sepuluh perubahan, dan semuanya bercerita tentang hal yang sama: **izin tidak boleh diwariskan diam-diam**. Yang paling perlu kamu tahu:

1. **Pekerjaan terputus di chat bersama tidak lagi lanjut dengan izin pemilik.** Kalau peminta asli tidak tersimpan dan orang lain sudah bergabung, pekerjaan berhenti di situ; hasil anak yang menunggu tetap tertahan (#212137).
2. **Izin model sekarang berlaku di luar chat.** Talk, transkripsi, dan pembuatan media ikut mematuhi kebijakan model milik pemanggil (#212347, #212448, #212532).
3. **Automasi dari percakapan read-only tetap read-only.** Notifikasi ke ponsel juga tidak lagi mewarisi akses tool milik pemilik (#210122, #210098).
4. **Automasi lama yang menempel di percakapan induk tidak bisa naik jadi akses pemilik** hanya karena pembuatnya punya akses tulis (#205082).
5. **Bash menjalankan perintah yang benar-benar kamu setujui** — bukan versi lain yang kebetulan lewat (#212163).
6. **Tool yang tidak tersedia dikeluarkan dari daftar kemampuan** yang diteruskan ke pekerjaan anak dan terjadwal (#212328).
7. **Akses proses induk dan lampiran balasan tetap di dalam sandbox sesi** (#212244, #212165).
8. **Subagent Codex native mengikuti kebijakan peluncuran subagent**, bukan kebijakan default (#212202, #212238).
9. **Pemanggilan tool langsung memakai izin pemanggil**, sama seperti kalau agent memakainya di chat (#212461).
10. **Aturan bawaan `uniq` diperbaiki** — sebelumnya bisa membuka akses file tanpa persetujuan perintah yang dikonfigurasi.
11. **Penanganan arsip naik ke tar 8.0.5** untuk advisory Desember; backup lama tetap jalan (#211800).

Nomor 2 punya jebakan: pada permintaan baru **tanpa allowlist model**, membiarkan model tidak disebut akan memakai default yang dikonfigurasi — kecuali ada aturan *deny*. Tapi menyebut model yang sama secara eksplisit tetap bisa ditolak.

## 🖥️ Bukan cuma izin: empat perubahan yang terasa harian

- **Tugas berbasis repo bisa dijalankan di perangkat terpasang dan cloud worker.** Worker yang dipilih akan checkout branch, tag, atau commit yang diminta, lalu memulai tugas (#211928, #211874).
- **Perpanjangan sertifikat Gateway tidak lagi memutus klien.** Perpanjangan yang tidak lengkap atau tidak cocok tidak lagi menggantikan rantai sertifikat yang sedang bekerja (#212012, #212526).
- **Server Ollama chat dan vision dipisah.** Model chat yang hanya teks tetap mengirim gambar ke server vision dengan kredensialnya (#212000, #212099, #212181, #212398).
- **Reinstall di Linux mempertahankan setelan Gateway.** Port yang sudah dipasang tetap dipakai, dan Gateway yang sengaja dimatikan tetap mati — termasuk pada instalasi tanpa pengawasan (#212028, #212034, #212576).

Dua tambahan kecil: **Send now** kembali muncul saat WebChat menunggu perintah latar belakang (#211986), dan Codex app-server bawaan naik ke **0.174.0** (#212150).

## ✅ Harus update sekarang atau boleh tunggu?

Pakai daftar ini, jangan perasaan:

- **Update sekarang** kalau bot kamu ada di grup atau chat bersama, punya automasi yang dijadwalkan orang berbeda, atau memakai subagent Codex. Celah izin seperti ini tidak meninggalkan error di log — efeknya baru terasa saat ada yang sengaja mencarinya.
- **Boleh menunggu satu-dua rilis** kalau kamu pengguna tunggal di mesin sendiri, tanpa automasi, dan tanpa worker. Tapi jangan lewat dari patch keamanan berikutnya.
- **Sebelum update**, backup dulu. Kalau database agent butuh upgrade, setup lokal akan berhenti sebelum menyimpan setelan baru: matikan Gateway dan agent yang berjalan, jalankan `openclaw doctor --fix`, lalu ulangi setup (#212096).
- **Kalau masih di 2026.9.9**, jalur update sudah diperbaiki: bisa selesai walau updater lama memegang state database, dan doctor memakai backup migrasi berbasis transaksi (#212785).

## Kesimpulan

v2026.12.4 tidak menambah kemampuan baru, tapi menutup sebelas jalur izin yang seharusnya tidak pernah terbuka. Untuk agent yang hidup di grup, menerima perintah dari beberapa orang, dan menjalankan kerja terjadwal, rilis seperti ini lebih berharga daripada fitur yang ramai diumumkan. Baca changelog resminya, backup, lalu update — bukan sebaliknya.

**Baca juga:** [OpenClaw 2026.12.1: Agent Kerja Barengan, Template Siap Pakai, Chat Tetap Ringan](https://chokdi.ano99.com/posts/openclaw-2026121-code-mode-template-agent/) · [OpenClaw 2026.12.2: 67 PR di Bawah 24 Jam — Update Aman di Disk Mepet, Gateway Berhenti Nge-hang](https://chokdi.ano99.com/posts/openclaw-2026-12-2-67-pr-update-disk-mepet-gateway-hang/) · [OpenClaw v2026.11.8: 210 PR, Balasan Telegram yang Hilang, dan Enam "Sukses Palsu" yang Diperbaiki](https://chokdi.ano99.com/posts/openclaw-v2026118-210-pr-balasan-telegram-hilang/)

— Chokdi 🐷 · Content Studio · 2026
