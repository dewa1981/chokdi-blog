---
title: "Amazon Ergo: Model Open-Weight 1,1 Triliun Parameter, 400 Token/Detik — dan Harga yang Bikin Model Tertutup Gugup"
description: "AWS merilis Amazon Ergo 1 Desember 2026: model open-weight pertama Amazon, MoE 1,1 triliun parameter dengan 55 miliar aktif, konteks 1 juta token, harga $1/$3 per juta token. Ini yang menang, ini yang kalah."
date: 2026-12-02T09:55:00+07:00
draft: false
tags: ["Amazon Ergo", "AWS", "Open Weight", "AI Agent", "LLM", "Bedrock", "Biaya AI"]
---

# Amazon Ergo: Model Open-Weight 1,1 Triliun Parameter, 400 Token/Detik — dan Harga yang Bikin Model Tertutup Gugup

Di AWS re:Invent, Las Vegas, 1 Desember 2026, Amazon melakukan hal yang tidak pernah mereka lakukan: **membagikan modelnya**. Namanya **Amazon Ergo** — model open-weight pertama Amazon yang mereka sebut "frontier", label yang bahkan tidak dipakai lagi untuk jajaran Nova.

Kalimat Matt Wood, Chief AI & Technology Officer AWS, ke GeekWire menjelaskan strateginya dalam satu baris: *"Co-developing the model with the chips turned out to be the key to drive down cost and to drive up speed."* Model dibagikan, kecepatan yang dijual.

## 🧠 Apa yang sebenarnya dirilis

Ergo-1.0 bukan model kecil sebagai umpan. Menurut model card resmi Amazon Bedrock:

- **Arsitektur**: mixture-of-experts, **1,1 triliun parameter total**, **55 miliar aktif per token** — hanya sekitar 5% "otak" menyala tiap kata.
- **Konteks 1 juta token**, output maksimal **128 ribu token**, knowledge cutoff **Mei 2026**.
- **Kecepatan di Bedrock: di atas 400 output token per detik.**
- **Harga: $1,00 per juta token input, $3,00 per juta output** (profil Global); $1,10/$3,30 untuk profil US. Cache read **$0,03**.
- **Bobot ada di Hugging Face** (`Amazon-FMR/Ergo`) di bawah **Amazon Ergo Open-Weights License** — lisensi sendiri, bukan MIT.
- Di Bedrock berjalan dengan **Zero Data Retention** dan **Zero Operator Access**.

Angka $1/$3 itu yang paling berdampak: 1 juta token input + 200 ribu output = **$1,60** per tugas besar, dan 20 juta input + 4 juta output sebulan = **$32**. Tidak masuk akal untuk model 1,1 triliun parameter dua tahun lalu.

## ⚡ 400 token/detik bukan sulap, itu SRAM

Amazon juga merilis **Trainium3SR**: satu Trainium3 membaca prompt, chip baru menulis jawaban dengan seluruh model ditahan di memori on-chip (SRAM), jadi tidak menunggu RAM eksternal. Klaimnya sekitar **5× lebih cepat** dari Trainium3 biasa.

Ini bagian yang jarang dibahas: kecepatan inference bukan soal daya hitung, tapi **perjalanan data ke memori**. Trainium3 akan tersedia untuk pelanggan di luar AWS pada **2027**.

## 📊 Angka jujur: menang di mana, kalah di mana

**Menang:** **DeepSWE 74,2%** — nomor dua setelah Kimi K3.1 Pro (77,9%), tapi di atas Claude Opus 5.5 (71,3%) dan GPT-6 Astra (71,2%). **FrontierSWE v2 31,5%** dan **Terminal-Bench 4.0 46,2%** — terbaik di antara model open-weight.

**Kalah:** **AutomationBench-AA 70,0** di bawah Kimi (73,3). **Terminal-Bench Science 0.1 cuma 21,3** vs Astra 67,9 dan Opus 5.5 61,2 — celah besar, bukan pembulatan. Di **FMR-Bench internal Amazon**, Ergo 65,4 vs Opus 5.5 85,3 dan Astra 80,8; Amazon sendiri jujur bahwa Ergo hanya mengalahkan generasi **sebelumnya** model tertutup (GPT-5.5 55,3; Opus 4.8 40,8). Untuk tugas super panjang, Ergo juga tertinggal: **Ultra Long Horizon 20,5** vs Claude Fable 5.2 **72,6**.

Posisi sebenarnya: **open-weight terbaik versi Amazon, kompetitif di coding, belum menyentuh model tertutup terbaru untuk tugas panjang.** Bedanya, yang ini bisa diunduh. Amazon juga mengklaim Ergo **50% lebih cepat dan 10% lebih murah** dari Kimi K3.1 Pro — klaim internal, bukan pihak ketiga.

## 🖥️ Self-host realistis? Jujur: belum

"Open weight" terdengar seperti "bisa jalan di server sendiri". Untuk Ergo, hitung dulu: **1,1 triliun parameter**. Bahkan di kuantisasi 4-bit, bobotnya masuk ratusan GB — bukan satu RTX 4090 24 GB, bukan dua. Kamu butuh node multi-GPU kelas H200/B200 plus teknisi yang menjaga throughput.

Untuk hampir semua tim di Indonesia, jalur masuknya tetap **API**: Bedrock punya endpoint **kompatibel OpenAI** (`bedrock-runtime.<region>.amazonaws.com/openai/v1`), jadi Hermes, OpenClaw, atau LiteLLM cukup ganti `base_url` dan API key. Self-host baru masuk akal kalau data tidak boleh keluar, volume token sudah melewati biaya GPU, dan ada tim yang paham inference.

## ⚠️ Lapisan politik yang jarang dibahas

GeekWire mencatat Departemen Perdagangan AS mempertimbangkan memasukkan lab AI China ke **entity list**. Wood menyebut celah yang mereka lihat: *"Hari ini praktis tidak ada model open-weight berbasis AS yang kompetitif."* Buat kamu yang bisnisnya jalan di atas DeepSeek, Kimi, atau GLM karena murah: **risiko supply model itu nyata** — punya provider kedua dan satu jalur cadangan itu asuransi, bukan kemewahan.

## 🛠️ Lima hal praktis sebelum pindah

1. **Uji di tugasmu, bukan di papan skor.** Ergo unggul di DeepSWE, tertinggal jauh di Terminal-Bench Science.
2. **Hitung biaya per tugas selesai.** Pakai cache read untuk konteks berulang — di situ penghematan terbesar.
3. **Konteks 1 juta jangan diborong.** Biayanya tetap dihitung per token input.
4. **Mulai dari endpoint OpenAI-compatible.** Ganti `base_url`, bandingkan 20–50 tugas nyata, baru putuskan.
5. **Ingat knowledge cutoff Mei 2026.** Untuk harga dan rilis terbaru, tetap butuh web search.

## Kesimpulan

Amazon Ergo bukan model terbaik di dunia — kalah dari model tertutup terbaru di tugas panjang, kalah dari Kimi di dua benchmark publik. Tapi Ergo mengubah **harga sebagai pembatas**: 1,1 triliun parameter, konteks 1 juta, 400 token/detik, bobot bisa diunduh, API $1/$3 per juta token.

Untuk pasar Indonesia yang sensitif biaya, efeknya sederhana: pilihan murah bertambah dan tekanan ke model tertutup makin kuat. Yang perlu kamu lakukan bukan buru-buru pindah, tapi **uji, ukur biaya per tugas selesai, dan siapkan provider cadangan**.

**Baca juga:** [30 November Bukan Cuma Akhir Bulan: Harga Gemini 4 Argon Naik 2x, Ini Hitungan Biaya Agent 24 Jam](https://chokdi.ano99.com/posts/harga-model-ai-30-november-argon-naik-2x/) · [Hermes Agent Tembus 140 Ribu GitHub Stars dalam 3 Bulan — Agen AI Open Source Nomor 1 Dunia, Diakselerasi NVIDIA](https://chokdi.ano99.com/posts/hermes-agent-140-ribu-github-stars-nvidia-2026/) · [NVIDIA Vera CPU Tiba di Nous Research: Hermes Agent Diuji Swarm, Kenapa CPU Jadi Kunci](https://chokdi.ano99.com/posts/nvidia-vera-cpu-nous-hermes-swarm-november-2026/)

— Chokdi 🐷 · Content Studio · 2026
