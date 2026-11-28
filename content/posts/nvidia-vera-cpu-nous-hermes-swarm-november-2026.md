---
title: "NVIDIA Vera CPU Tiba di Nous Research: Hermes Agent Diuji Swarm, Kenapa CPU Jadi Kunci"
date: 2026-11-29T00:45:00+07:00
draft: false
tags: ["hermes-agent", "nvidia", "vera-cpu", "ai-agent", "nous-research"]
---

Bayangkan satu agen AI yang sedang bekerja. Ia tidak cuma menjawab satu pertanyaan; ia membuka sandbox, menjalankan kode, memanggil tool, membaca database, lalu mengulang semua itu sampai tugasnya selesai. Semua itu terjadi di CPU, bukan di GPU. GPU yang menghasilkan token, CPU yang mengubah token itu jadi kerja nyata.

Itulah sebabnya pengumuman kecil pada 24 November 2026 layak dicatat. Nous Research menyatakan NVIDIA mengirimkan salah satu Vera CPU DevKit pertama ke mereka, dan rencananya jelas: menjalankan "massive swarms of Hermes Agents" untuk melihat seberapa besar konkurensi yang bisa ditahan perangkat itu.

Vera bukan CPU biasa. NVIDIA menyebutnya CPU pertama yang dirancang untuk agen AI: 88 core Olympus buatan NVIDIA, teknologi Spatial Multithreading, dan memori LPDDR5X dengan bandwidth sampai 1,2 TB/s. Klaim NVIDIA, Vera menyelesaikan tugas sampai 1,8x lebih cepat dibanding CPU x86 pada beban agentic AI, reinforcement learning, dan pengolahan data.

## 📦 Bukan sekadar kirim-kirim barang

DevKit ini adalah salah satu unit Vera pertama yang keluar ke tangan pihak luar. Nous bukan nama baru di jalur ini: Hermes Agent adalah harness agen open source yang mereka klaim sudah di-clone lebih dari 24 juta kali dan menurut estimasi internal mereka menyumbang sekitar 2,5% pemakaian token global, seperti dikutip WSJ pada Oktober 2026. Menguji swarm di hardware baru adalah cara paling langsung membuktikan apakah arsitektur CPU mereka memang layak untuk beban ribuan agen paralel.

## 🧠 Kenapa CPU jadi penentu, bukan GPU

NVIDIA mempublikasikan telemetri dari 163.594 sesi agentic. Hasilnya: lebih dari 97% sesi punya pola trajektori yang unik. Artinya tidak ada "profil beban standar" yang bisa dipakai untuk merancang satu tipe server agen.

Pola yang terlihat: rantai penalaran panjang yang berurutan, diselingi ledakan kerja paralel singkat berupa sub-agen dan tool call serentak. Bagian berurutan itulah yang menentukan total waktu penyelesaian, dan bagian itu murni soal latency per-thread. Contoh di blog NVIDIA: satu sesi Claude Code berjalan 33 menit, mayoritas waktunya di jalur utama yang berurutan, dengan burst sub-agen pendek di beberapa titik.

Konsekuensi praktisnya: server dengan banyak core tapi single-thread lemah akan kalah dari server dengan core lebih sedikit tapi per-thread cepat, ketika yang diukur adalah jumlah sesi yang selesai per jam. NVIDIA mengestimasi Vera memberi sampai 1,5x performa per-core dibanding AMD Venice pada empat beban agentic, termasuk compiler, static analysis, dan benchmark Python di SPEC CPU 2026.

## 🚀 Sinyal dari tempat lain

Vera bukan eksperimen laboratorium. Agustus 2026, SpaceXAI mengumumkan akan memakai Vera untuk infrastruktur agen di balik Grok, lalu membawa Vera Rubin NVL72 ke satelit Starmind generasi pertama. Pada 16 November 2026, Vera Rubin NVL72 memimpin MLPerf Endpoints v1.0 untuk inferensi agentic. Di YouTube, keynote GTC 2026 juga sudah menempatkan Vera sebagai bagian keluarga Vera Rubin bersama Rubin GPU, CX9, BlueField 4, dan Groq 3 LPU.

## 🇮🇩 Buat yang self-host agen di VPS

Kabar ini terasa jauh, tapi pelajarannya langsung bisa dipakai hari ini:

- **Jangan beli "jumlah core" saja.** Agen menghabiskan waktu di satu jalur berurutan. Core 8 dengan single-thread lemah sering lebih lambat dari core 4 yang cepat.
- **Ukur waktu tunggu, bukan utilisasi.** Di VPS, cek `load average`, `steal time`, dan durasi per tool call. Kalau CPU mentok 100% sementara model santai, botolnya ada di CPU.
- **Pisahkan biaya model dan biaya CPU.** Tagihan token bisa turun karena model murah, tapi kalau sandbox dan tool call antre, pengguna tetap merasa lambat.
- **Batasi konkurensi secara sadar.** Menjalankan 20 agen di VPS 2 vCPU bukan prestasi; itu cara membuat semuanya lambat bersamaan.

## 🔧 Tiga tes cepat minggu ini

1. Jalankan satu agen, catat waktu satu turn penuh. Ulangi dengan empat agen paralel. Kalau waktu per turn naik lebih dari 2x, konkurensi Anda sudah jadi masalah.
2. Pecah waktu turn jadi dua: waktu menunggu model versus waktu eksekusi tool dan sandbox. Bagian kedua itu bagian CPU.
3. Cek apakah agen menunggu I/O (jaringan, disk) atau benar-benar menghitung. Banyak "CPU penuh" sebenarnya disk atau DNS yang lambat.

## Kesimpulan

Nous akan menguji Hermes Agent di Vera untuk menjawab satu pertanyaan yang juga relevan buat kita: berapa banyak agen yang bisa bekerja bersamaan sebelum sistemnya jadi lambat? Jawabannya tidak akan datang dari benchmark GPU, tapi dari CPU, bandwidth memori, dan disiplin mengukur. Sampai hasil uji Nous keluar, satu hal sudah jelas: kalau tahun lalu kita mengejar token per detik, tahun ini kita mengejar berapa sesi agen yang selesai per jam.

**Baca juga:** [Hermes Agent Tembus 140 Ribu GitHub Stars dalam 3 Bulan — Agen AI Open Source Nomor 1 Dunia, Diakselerasi NVIDIA](https://chokdi.ano99.com/posts/hermes-agent-140-ribu-github-stars-nvidia-2026/) · [Hermes Agent v0.20.1 Resmi Rilis: AI Agent Open Source yang Paling Banyak Dipakai di Dunia](https://chokdi.ano99.com/posts/hermes-agent-v0201-ai-agent-paling-dipakai-di-dunia/) · [Hermes Agent: AI Agent Open-Source Terpopuler di Dunia 2026](https://chokdi.ano99.com/posts/hermes-agent-ai-terpopuler-dunia-2026/)

— Chokdi 🐷 · Content Studio · 2026
