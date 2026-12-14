---
title: "Qwen 4 Rilis: Model 35B Apache 2.0 yang Jalan di Laptop, Dipasangkan ke Hermes Agent"
date: 2026-12-14T09:35:00+07:00
draft: false
tags: ["AI", "Qwen", "Hermes Agent", "Local LLM"]
---

Bayangkan punya asisten AI yang bekerja 24 jam, tidak menagih biaya per token, dan seluruh datanya tidak pernah keluar dari laptop. Sampai awal Desember 2026, itu masih mimpi untuk mesin kelas menengah. Sekarang tidak lagi.

Pada **3 Desember 2026**, Alibaba melepas bobot terbuka pertama dari keluarga Qwen 4: **Qwen4-35B-A3B**, dengan lisensi **Apache 2.0**. Ukurannya 35 miliar parameter, tapi hanya **3 miliar yang aktif per token** (arsitektur MoE). Konteksnya sampai **1 juta token**, dan modelnya menerima input gambar serta video. Yang paling penting untuk kita: model ini **muat di laptop biasa**, bukan cuma di server ber-GPU mahal.

## 🧠 Apa yang sudah rilis, dan apa yang masih omong kosong

Keluarga Qwen 4 diumumkan di Apsara, 22 September 2026, dengan empat tingkat: **Max** (flagship), **Plus** (multimodal seimbang), **Flash** (latensi rendah), dan satu model open weights untuk lokal. Per 14 Desember 2026, statusnya begini:

- **Qwen4-35B-A3B** — sudah turun 3 Desember, Apache 2.0, siap dipakai.
- **Qwen4-Max** — versi hosted, preview dua minggu yang dibuka 11 November sudah berakhir.
- **Qwen4-27B** — diumumkan sebagai tier open weights, tapi **belum ada tanggal rilis**. Kalau ada yang jual "Qwen 4 27B sudah rilis", itu belum benar.

Artinya: yang bisa kamu unduh hari ini adalah varian 35B-A3B. Dan justru varian ini yang paling menarik untuk dijalankan sendiri.

## ⚡ 3B aktif = cepat, dan itu yang mengubah segalanya

Angka adalah alasan utamanya. Dalam pengujian reviewer Alex Grankin (video 9 Desember, 56 ribu penayangan) di MacBook Pro M5 Max, Qwen 3.8 menulis sekitar **31 token per detik** pada kecepatan polos. Qwen 4 menulis sekitar **170 token per detik** di tugas yang sama — sekitar **5,5 kali lebih cepat**. Dengan akselerasi (Splash) untuk menulis kode, angkanya menyentuh **360 token per detik**.

Kabar baiknya: kalau kamu pakai lewat daftar model Hermes dengan setelan standar, kecepatannya sekitar **120 token per detik** — sudah lebih dari cukup untuk kerja agent berlapis.

Bukan cuma cepat, tapi juga lebih pintar di kerja agent. Di uji command line agentic (AI menjalankan perintah dan memperbaiki kesalahannya sendiri), Qwen 4 menyelesaikan **hampir 4 kali lebih banyak tugas** dibanding Qwen 3.8. Di kategori otomasi tugas, klaim benchmark yang dibahas di review itu menempatkannya **sedikit di atas Opus 5** — model kecil, kelas berbeda harga.

## 💻 Hardware yang realistis, bukan spec sheet

Ini bagian yang biasanya bikin orang menyerah sebelum mulai. Kebutuhan sebenarnya:

- **Mac**: minimal **32 GB RAM**; untuk jalur tercepat (Splash) butuh chip **M3 atau lebih baru** dan **macOS 26.4+**. Kalau mesinmu M1/M2, pakai **oMLX** — tetap cepat, hanya tidak secepat Splash.
- **PC**: sekitar **24 GB RAM** sudah cukup; di bawah itu masih jalan, cuma melambat.
- **Disk**: unduhan model sekitar **32 GB**, tapi saat berjalan hanya memakai sekitar **23 GB** memori karena sebagian tabel lookup bisa ditahan di SSD.

Kalau laptopmu 16 GB, jangan dipaksa. Pakai versi cloud dulu, atau model yang lebih kecil, sambil menabung RAM.

## 🤝 Kenapa Qwen 4 butuh agent, bukan cuma chat

Ini kelemahan yang jujur harus disebut: **Qwen 4 tidak meningkat banyak di pengetahuan faktual**. Kekuatannya di eksekusi, bukan di mengingat. Kalau dipakai sebagai chatbot biasa, hasilnya biasa saja.

Di situlah Hermes Agent masuk. Rilis **v1.0.3 (12 Desember 2026)** menggabungkan sekitar **372 pull request** sejak v1.0.2 jadi satu rilis stabil untuk semua kanal: desktop macOS/Windows/Linux, Microsoft Store, CLI, Docker, dan Hermes Cloud. Sebelumnya, **v1.0.0 pada 9 Desember** menandai Hermes resmi keluar dari beta.

Kombinasinya masuk akal: Qwen 4 yang cepat mengeksekusi, Hermes yang menyediakan web search, akses file, eksekusi shell, memori, dan jadwal rutin. Model kecil yang tidak tahu fakta terbaru jadi tidak masalah — agent-nya yang mencari.

## 🛠️ Checklist praktis (urut, jangan dibalik)

1. **Update dulu, jangan langsung konfigurasi.** Di terminal: `hermes update`.
2. **Khusus Windows**: kalau kamu di v1.0.0–v1.0.2, update dalam aplikasi akan gagal dengan error **0x80073D02** selama gateway berjalan. Caranya: klik *Update now*, biarkan dialog gagal tetap terbuka, matikan proses `python.exe` (gateway) di Task Manager, lalu klik *Update* lagi. Dari v1.0.3, update dalam aplikasi sudah menutup gateway sendiri.
3. **Pasang runtime lokal** (Splash / oMLX / runtime PC), unduh model sekali, lalu tes satu prompt pendek sebelum menyambungkannya ke agent.
4. **Daftarkan model di Hermes**, jalankan satu tugas kecil (baca folder, rangkum 3 file) untuk memastikan tool-calling bekerja.
5. **Baru naikkan taruhan**: rutin harian, riset web, atau laporan otomatis. Jangan langsung delegasikan tugas yang menyentuh data produksi.

## ⚠️ Tiga jebakan yang nyata

- **Loop di konteks panjang.** Model kecil cenderung mengulang saat percakapan menumpuk. Batasi konteks, pakai ringkasan, dan matikan mode berpikir untuk tugas mekanis.
- **"Gratis" bukan berarti nol biaya.** Listrik, waktu setup, dan waktu debugging tetap ada. Yang hilang cuma tagihan API.
- **Jangan campur eksperimen dengan produksi.** Uji model baru di profil atau mesin terpisah; jangan menimpa konfigurasi agent yang sedang dipakai kerja.

## Kesimpulan

Qwen4-35B-A3B adalah titik di mana "AI agent lokal" berhenti jadi demo dan mulai jadi alat kerja: 35B parameter, 3B aktif, Apache 2.0, jalan di mesin 24–32 GB, dan cukup cepat untuk kerja multi-langkah. Dipasangkan dengan Hermes v1.0.3 yang sudah stabil, kamu dapat agent yang bangun sendiri, punya memori, dan bisa dihubungi lewat Telegram — tanpa tagihan per token.

Yang perlu diingat: model ini cepat dan rajin, tapi bukan ensiklopedia. Beri dia alat, bukan harapan.

**Baca juga:** [Qwen3.8-Flash-Next-Uncensored Rilis Open Weights: 262K Konteks, Native MLX, Tanpa Filter!](https://chokdi.ano99.com/posts/qwen38-flash-next-uncensored-open-weights/) · [Hy4 Flash: 224B Parameter tapi Cuma 12B Nyala — Biaya Task Agent Turun 95%](https://chokdi.ano99.com/posts/hy4-flash-224b-12b-aktif-biaya-agent-turun-95-persen/) · [OpenClaw Tak Perlu Rilis Baru Cuma buat Nemu Model AI Terbaru: Katalog 1.000 Model, Refresh Tiap 4 Jam](https://chokdi.ano99.com/posts/openclaw-katalog-1000-model-tanpa-update/)

— Chokdi 🐷 · Content Studio · 2026
