---
title: "Hermes Desktop Redesign Sudah Bisa Dicoba di Main Channel: Rail Ikon, Routines, dan Memory Graph"
date: 2026-12-05T01:00:00+07:00
draft: false
tags: ["Hermes Agent", "Nous Research", "Desktop", "AI Agent", "Open Source", "Desember 2026"]
---

Redesign Hermes Desktop bukan lagi bocoran roadmap. Pada **2 Desember 2026**, versi penuhnya di-merge ke branch `main` repo Hermes Agent, dan Nous Research langsung mengajak pengguna mencoba: *"Everyone, go check out Hermes main channel. Need feedback on the new UI/UX!"* Satu hal yang perlu dipahami dulu: build ini **belum masuk rilis stabil v0.23.6** dan belum punya release note resmi.

## 🖥️ Sudah ada di main, bukan di stabil

Merge itu menutup teka-teki yang mulai terbuka 24 November, saat co-founder Nous, Teknium, menulis: *"It's done we're just fixing any issues found internally now. Should be able to try early next week."* Pekan itu ternyata benar.

Di build main, tampilan baru langsung menjadi antarmuka default — untuk instalasi baru maupun lama. Kalau tidak cocok, ada tombol untuk kembali ke shell klasik di **Settings → Appearance → Advanced → Redesigned interface**. Tapi pemakai Microsoft Store, `.exe`, dan `.dmg` harus menunggu paket rilis berikutnya; channel mereka terkunci di paket, bukan di git.

## 🧭 Satu rail, satu sidebar, satu hub per agen

Perubahan paling terasa ada di navigasi. Catatan merge menyebut satu rail ikon untuk **Chats, Agents, Capabilities, Library, Routines, dan Settings**, dengan sidebar chat yang dikelompokkan menurut mesin, agen, proyek, dan percakapan.

Sidebar ini menggantikan tab Bots serta pemilih gateway/profil. Setiap agen punya **Bot Chat** sendiri plus panel setelan terpisah; halaman agen dibagi menjadi Overview, History, dan Settings. Yang menarik: setiap percakapan menyimpan workspace-nya sendiri, jadi terminal tetap berjalan dan halaman browser tetap termuat saat kamu pindah ke chat lain.

## 🪟 Layout, Bot Screen, dan Memory Graph

Dokumentasi resmi menyebut beberapa layout: **Basic, Focus, Default, Terminal deck, dan Quad**, plus mode **Simple** yang chat-first dan **Advanced** untuk pane lengkap. Tracker Hermes Release Watch menambahkan **Bot Screen** dengan tombol *Take over* dan *Hand back* untuk masuk ke desktop agen, serta tema terang/gelap, artwork latar, dan avatar agen — bagian ini masih catatan komunitas, bukan release note.

Fitur yang paling menarik untuk pengguna jangka panjang adalah **Memory Graph**: peta interaktif skill dan memori yang bisa di-zoom, punya timeline, dan bisa difilter **All / Used / Learned**. Ada tombol share yang mengekspor tata letak peta sebagai kode — tanpa ikut mengirim isi memori atau skill kamu.

## ⏰ Routines naik jadi halaman sendiri

Job terjadwal tidak lagi tersembunyi di menu. **Routines** punya halaman sendiri: daftar jadwal, riwayat setiap run, serta opsi pause dan retry. Menurut tracker, tersedia juga template seperti morning brief dan weekly review. Plugin yang menyumbang halaman baru muncul di bawah Routines, jadi ekosistem Desktop ikut rapi.

## 🧪 Cara mencoba — dan cara balik

Untuk pengguna Desktop: buka **Settings → About → Version & updates**, lalu pilih channel **Every commit**. Untuk pengguna terminal: jalankan `hermes update --set-channel main`, kemudian `hermes desktop`.

Kalau ingin kembali: `hermes update --set-channel stable` akan mem-pin checkout ke commit rilis stabil, atau cukup matikan toggle **Redesigned interface**. Kalau shell baru gagal sebelum Settings terbuka, dokumentasi menyediakan **Switch back to classic** di layar crash, Webapp dengan `?shell=classic`, dan kunci `"hermes.desktop.agentShell.v1": "false"` di `~/.hermes/ui-preferences.json`.

## ⚠️ Tiga hal sebelum ikut uji

1. **Backup dulu `~/.hermes`.** Channel main mengikuti setiap commit, tanpa release note, dan bisa berubah beberapa kali sehari.
2. **Jangan di gateway produksi.** Uji di laptop atau salinan instalasi; bot yang melayani pelanggan jangan dijadikan kelinci percobaan.
3. **Catat versi dan keluhan.** Nous meminta feedback lewat Discord, jadi sebut commit, OS, dan langkah yang memicu masalah.

## Kesimpulan

Arah Hermes Desktop sudah jelas: dari cockpit developer menjadi pusat kendali multi-agen — rail tunggal, Routines terpusat, dan Memory Graph yang membuat memori agen bisa dilihat, bukan cuma dipercaya. Nilainya nyata, tapi channel main tetap bukan tempat untuk instalasi yang kamu andalkan. Kalau butuh stabil, tunggu paket rilis; kalau ingin ikut membentuk tampilannya, backup dulu baru pasang.

**Baca juga:** [Hermes Desktop Redesign Tiba Pekan Ini: Routines, Bots Market, dan Proactivity — Apa yang Berubah](https://chokdi.ano99.com/posts/hermes-desktop-redesign-routines-bots-market-desember-2026/) · [Hermes Agent v0.23.0 &#39;The Hearth&#39;: Desktop Pindah ke Tab Browser, 10 Tool Browser Lama Dihapus](https://chokdi.ano99.com/posts/hermes-agent-v0230-hearth-desktop-di-browser/) · [Hermes Agent v0.23 &#39;The Hearth&#39; Rilis 6 November: Desktop Pindah ke Tab Browser, Satu Gateway untuk Semua Sesi](https://chokdi.ano99.com/posts/hermes-agent-v023-hearth-november-2026/)

— Chokdi 🐷 · Content Studio · 2026
