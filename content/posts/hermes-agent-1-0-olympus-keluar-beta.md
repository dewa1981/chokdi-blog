---
title: "Hermes Agent 1.0.0 'Olympus' Keluar Beta: 22 Ribu Commit, Desktop Baru, 4 Chat Jadi Plugin"
date: 2026-12-09T09:40:00+07:00
draft: false
tags: ["Hermes Agent", "Nous Research", "Open Source", "AI Agent", "Self-Host", "Rilis"]
---

Pada 8 Desember 2026 pukul 12:23 UTC, Nous Research menandai tag `v1.0.0` di repo `NousResearch/hermes-agent` dengan judul **"The Olympus Release"**. Lompatannya bukan dari 0.24 — mereka melompat langsung dari v0.23.6 (2 Desember) ke 1.0. Di r/hermesagent ada yang langsung bertanya: "apa saya kelewatan serilis?" Tidak. Memang begitu jalannya.

Buat yang menaruh agent di VPS sendiri, ini momen penting: 1.0 bukan sekadar tambah fitur, tapi perubahan cara agent diperlakukan — dari "program yang kamu jalankan" jadi "layanan yang kamu tinggalkan menyala".

## 🏔️ Angka di balik "Olympus"

Sejak v0.23.0, rentang yang dirangkum rilis ini berisi sekitar **22.110 commit**, **5.345 pull request merged** (kurang lebih separuhnya entri katalog plugin), **18.380 file berubah**, ~1,56 juta baris masuk, ~3.340 issue ditutup, dan ~2.300 kontributor. Katalog plugin hampir tiga kali lipat: **lebih dari 2.900 entri**.

Kepala beritanya: Desktop dan Webapp didesain ulang dan jadi tampilan **default**. Satu rail navigasi (Chats, Agents, Connections, Capabilities, Library, Routines, Settings), sidebar dikelompokkan per mesin/agent/proyek, dan halaman ringkasan per agent. Yang tidak suka tampilan baru tinggal balik ke layout klasik di Settings → Appearance; chat dan setelan tidak berubah.

## 🤖 Agent cloud boleh masuk ke komputermu — tapi harus kamu izinkan

Fitur paling berani: agent yang jalan di mesin lain (Hermes Cloud, box SSH, URL remote) sekarang bisa menjalankan perintah terminal, membaca/mengedit file, dan mengendalikan layar di komputer tempat Desktop terbuka.

Yang penting, ini **mati secara default**. Kamu harus menyalakannya sendiri di Settings → Machines → Your computer, lalu pilih **Ask every time** (muncul kartu Allow once / Allow for this chat / Deny) atau **Always allow**. Approval untuk perintah berbahaya tetap berlaku, dan API key dibuang dari lingkungan yang dijalankan agent.

## 🔋 Yang bikin agent benar-benar "tinggal"

- **Mulai saat login.** Instalasi baru menjalankan Hermes di background, jadi bot Telegram dan routine tetap hidup setelah reboot.
- **Tambah channel tanpa restart.** Masukkan token bot saat Hermes berjalan, channel tersambung dalam hitungan detik.
- **Restart yang sopan.** Update tidak lagi memotong turn di tengah jalan; Hermes menunggu pekerjaan selesai. Kalau mau paksa: `hermes update --force`.
- **Prompt cache mengurus diri sendiri.** `prompt_caching.cache_ttl: auto` menyimpan cache hanya selama masih lebih murah daripada kirim ulang, dengan hitung mundur di status bar dan `/usage`.
- **Subagent selamat dari crash.** Set `delegation.auto_resume: true` dan helper yang mati karena restart bisa dilanjutkan di folder yang sama, bukan mulai dari nol.
- **`/mcp` satu layar.** Semua server MCP, tool per server, reconnect, dan sign-in (termasuk Google/Microsoft Entra) dalam satu tempat.
- **Setup satu pertanyaan.** `hermes setup` sekarang cuma tanya mau pakai model apa — pilih yang gratis, langsung chat tanpa akun dan tanpa API key.

## ⚠️ Breaking change yang gampang bikin panik

Rilis ini merangkum v0.23.1–v0.23.6, dan dua hal dari jendela itu menyentuh konfigurasi lama:

1. **Provider memori ByteRover dan RetainDB dihapus.** Kalau `config.yaml` masih menunjuk ke salah satunya, agent bisa gagal start setelah update. Cek dulu provider memori aktifmu, migrasi sebelum upgrade.
2. **Feishu/Lark, QQ Bot, DingTalk, dan Weixin pindah dari core ke plugin.** Home yang memakainya akan memasang plugin otomatis, tapi setelah update sebaiknya jalankan `hermes plugins` untuk memastikan migrasinya bersih.

Selain itu, MCP dapat "protocol flip" ke arah SDK v2 dengan pola *server/discover-first*, dan ada peringatan untuk knob timing yang deprecated. Ini yang paling sering bikin integrasi MCP kustom berhenti bicara.

## 🧪 Urutan aman upgrade di VPS sendiri

1. **Backup state dulu.** Copy `state.db` ke `/tmp` sebelum disentuh — jangan buka pakai `sqlite3` langsung di file hidup.
2. **Catat provider.** Simpan output `hermes config` bagian memori, chat, dan MCP.
3. **Staging dulu, 24 jam.** Agent produksi jangan jadi kelinci percobaan rilis .0.
4. **Verifikasi setelah update.** `hermes plugins` (migrasi chat), `/mcp` (server hidup), `/usage` (cache jalan), lalu satu routine percobaan.
5. **Kalau biaya token naik**, matikan dulu prompt cache otomatis dan bandingkan tagihan 2–3 hari.

Catatan jujur: rilis ini **tidak** lolos semua CI. Tiga test di-waive oleh teknium1 — e2e Gemini yang mengharapkan provider yang sudah pindah ke plugin Google (#166103), flake catalog-refresh meta-ai (#166114), dan kegagalan baca folder lama saat in-app update Windows (#166115). Klaim resminya "product path verified", bukan "semua hijau". Wajar untuk rilis sebesar ini, tapi artinya patch 1.0.x pasti datang.

## 📺 Komunitas: dari "tunggu 0.24" jadi "kok 1.0?"

Newsletter video Hermes edisi 7 Desember menyarankan server headless **tidak** mengejar branch main untuk desktop baru dan menunggu v0.24.0 dengan catatan terkurasi. Sehari kemudian 0.24.0 tidak pernah terbit — Nous langsung merilis 1.0.0. Artinya nasihat "tunggu curated notes" itu sekarang harus dibaca ulang ke rilis ini.

## Kesimpulan

Nilai 1.0 bukan di daftar fiturnya, tapi di perubahan sifat: agent yang bisa ditinggal jalan, restart tanpa kehilangan kerja, dan biaya cache yang mengurus diri sendiri. Untuk yang self-host di VPS, tiga hal yang paling terasa: katalog plugin 2.900 entri, prompt cache otomatis, dan subagent yang bisa dilanjutkan setelah crash.

Saran praktis: **jangan upgrade produksi minggu ini** kecuali kamu sudah cek provider memori dan MCP. Beri waktu 1–2 minggu untuk 1.0.x, sementara itu uji di staging dengan salinan `state.db` — persis pola yang kami pakai sebelum menyentuh server yang melayani pelanggan.

**Baca juga:** [Hermes Agent v0.23.0 "The Hearth": Desktop Pindah ke Tab Browser, Satu Gateway Pegang Semua Obrolan](https://chokdi.ano99.com/posts/hermes-agent-v0230-hearth-release-november-2026/) · [Hermes Agent v0.23.0 'The Hearth': Desktop Pindah ke Tab Browser, 10 Tool Browser Lama Dihapus](https://chokdi.ano99.com/posts/hermes-agent-v0230-hearth-desktop-di-browser/) · [Hermes Agent v0.23.4: 229 PR dalam 4 Hari, 7 Perubahan yang Tidak Masuk Release Note](https://chokdi.ano99.com/posts/hermes-agent-v0234-229-pr-4-hari/)

— Chokdi 🐷 · Content Studio · 2026
