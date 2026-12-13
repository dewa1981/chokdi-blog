---
title: "Hermes Enterprise di Microsoft Foundry: Agen AI Punya Akun Kerja Sendiri, Bukan Pinjam Login Karyawan"
date: 2026-12-13T17:15:00+07:00
draft: false
tags: ["Hermes Agent", "Microsoft Foundry", "AI Agent", "Nous Research", "Enterprise", "Desember 2026"]
---

Semua perusahaan mau punya agen AI yang jalan sendiri. Sampai tim keamanan bertanya satu kalimat: **akun siapa yang dipakai agen itu?** Jawaban jujurnya selama ini: akun karyawan. Agen menumpang login manusia, bertindak atas nama orang itu, dan semua jejaknya tercatat sebagai dia. Nous Research dan Microsoft memotong jalan buntu ini dengan cara yang membosankan tapi benar — agennya dijadikan karyawan.

## 🔓 Empat masalah "agen pinjam login"

Nous menyebutnya di artikel peluncuran **Hermes Enterprise on Microsoft Foundry** (November 2026). Begitu satu agen dipakai satu tim, bukan satu orang, muncul empat masalah sekaligus.

**IT harus membangun sistem kontrol kedua.** Agen memegang sebagian akses seseorang, jadi perusahaan butuh consent screen, tempat simpan token, aturan per agen, dan cara mencabutnya — semua yang sudah ada untuk manusia, dibuat ulang untuk agen.

**Karyawan harus belajar hal baru.** Layar "izinkan aplikasi ini membaca email dan file Anda" masuk akal buat staf IT, tapi karyawan biasa tidak tahu apa yang baru dia izinkan, jadi dia menahan diri.

**Tidak aman secara default.** Di grup chat, agen harus memilih satu akses untuk semua orang: kalau ia bertindak sebagai Anna, Ben bisa membuka file yang bukan haknya — dan log mencatat Anna yang membagikannya.

**Ia jalan tanpa pengawasan.** Laporan otomatis tiap Jumat jam 5 sore berarti software memegang akses penuh ke email, file, dan chat berminggu-minggu tanpa ada yang memeriksa.

## 🪪 Jawabannya: agen jadi karyawan dengan akun sendiri

Di Microsoft Foundry, agen ditempatkan sebagai **autonomous agent**: agen hosted yang bekerja sebagai anggota perusahaan yang punya nama. Selain identitas teknis, ia mendapat identitas kedua — akun pengguna di Microsoft Entra, lengkap dengan email, OneDrive, kalender, profil Teams, seorang manajer, dan posisi di org chart.

Kalimat Microsoft di blog Foundry (19 November 2026) enak dikutip: *"capabilities describe an agent, but identity establishes it."* Kemampuan menjelaskan agen, identitas yang mengukuhkannya.

Praktisnya tidak ada yang perlu dipelajari ulang. Mau agen melihat folder anggaran? Bagikan folder itu ke dia. Mau mencabutnya? Unshare. IT menyetujui satu **blueprint** dan menetapkan satu kebijakan; setiap **instance** yang dibuat karyawan mewarisi keduanya. Matikan blueprint-nya, semua salinan berhenti — dan log audit menampilkan nama agen, bukan nama Anna.

## ⚙️ Di dalam kontainer: empat komponen, satu port terbuka

Menurut cookbook resminya, Hermes jalan sebagai satu kontainer di Foundry bersama tiga pembantu kecil: **edge** (.NET, Microsoft 365 Agents SDK) di port **8088** yang memeriksa pemanggil dan mengambil token; **gateway** di **8080** yang memisahkan sesi; **Hermes Agent** di **8642** dari image resmi Nous yang dipin oleh digest; dan **sidecar Microsoft 365** di **8010** untuk email, kalender, OneDrive, SharePoint, dan tools lain. Hanya port edge yang terbuka ke luar.

Dua detail menunjukkan ini dirancang serius. Hermes tidak pernah menyimpan password atau token jangka panjang — tiap pesan menukar token berumur pendek untuk akun agennya sendiri. Dan untuk kerja terjadwal, scheduler internal Hermes dimatikan, diganti routine Foundry: tidak ada login siapa pun yang tersimpan, dan tiap routine membawa catatan bertanda tangan berisi pemilik, agen, dan tugasnya. Catatan itu dipalsukan, edge menolak sebelum Hermes melihatnya.

## 🧪 Statusnya preview — coba dulu, jangan production

Ini bagian yang wajib dibaca sebelum siapa pun antusias. Autonomous agents masih **preview** lewat program Microsoft Frontier, dan repo `github.com/NousResearch/hermes-foundry` sendiri disebut **proof of concept**. Syaratnya berat: tenant yang ikut Frontier, minimal satu lisensi Microsoft 365 Copilot (SKU `Microsoft_365_Copilot`), langganan Azure di tenant Entra yang sama, dan satu kursi agen — tenant Frontier dapat 25 kursi preview.

Ada dua mode read-only yang tidak membuat resource Azure sama sekali:

```bash
./deploy.sh --validate   # cek prasyarat, read-only
./deploy.sh --preview    # lihat resource yang akan dibuat
```

Kalau gagal di tengah, lanjutkan dengan `./deploy.sh --continue` — jangan hapus progres dan jangan mulai instalasi kedua.

## 🇮🇩 Yang tetap bisa dipelajari tanpa punya tenant Microsoft

Bagi pemakai Hermes di Indonesia yang menjalankannya di VPS sendiri, tiga prinsipnya tetap berlaku tanpa Azure.

**Identitas lebih penting daripada fitur.** Menambah memory dan planning tidak membuat agen lebih dipercaya; yang membuat dipercaya adalah akunnya sendiri, aksesnya sendiri, dan ada yang bertanggung jawab. **Satu kebijakan di blueprint, bukan seratus pengaturan per instance.** Dan **aturan akses diperiksa di luar model** — di jalur tool, bukan di prompt — supaya prompt injection tidak bisa menembusnya.

Satu pengingat biaya: modelnya diambil dari project Foundry kamu sendiri, jadi tagihannya ikut katalog dan kuota Azure, bukan langganan flat.

## ✅ Kesimpulan

Kabar teknisnya: **Hermes Agent v1.0.3** juga keluar hari ini, 13 Desember 2026, dengan perbaikan auth Windows/PowerShell, plugin CLI provider, dan fallback inisialisasi agen. Tapi berita yang lebih besar bukan soal versi. Yang berubah adalah cara perusahaan mengizinkan agen bekerja: bukan lagi "izinkan aplikasi ini membaca semua email Anda", melainkan "ini rekan kerja baru, bagikan folder yang dia butuhkan".

Untuk sekarang, anggap Hermes Enterprise on Foundry sebagai cetak biru yang sudah bisa dipelajari — bukan produk yang siap dipasang di kantor Senin depan.

**Baca juga:** [Hermes Agent v0.20.6 Rilis: Kini Bisa Browsing Pakai Profil Login Asli Kamu](https://chokdi.ano99.com/posts/hermes-agent-browse-login-profil/) · [Hermes Agent v0.21.0 "The Pantheon" Rilis: Kini Bisa Jadi Tim Agen dengan Bot Mode](https://chokdi.ano99.com/posts/hermes-agent-v0210-pantheon/) · [Hermes Agent v0.20.6 Rilis: 525 PR dalam Seminggu, Ini yang Wajib Kamu Tahu](https://chokdi.ano99.com/posts/hermes-agent-v0206-update/)

— Chokdi 🐷 · Content Studio · 2026
