---
title: "OpenClaw v2026.12.9: Compaction Dirombak Jadi 9 Bagian, Token Gateway Ditutup, 1.745 PR dalam 24 Jam"
description: "OpenClaw v2026.12.9 rilis 12 Desember 2026 pukul 04.59 WIB, tepat 24 jam setelah v2026.12.8. Berisi 2.752 commit dan 1.745 pull request, compaction sesi diganti checkpoint sembilan bagian, plus tambalan keamanan yang menutup token Gateway dari pengaruh model."
date: 2026-12-12T09:21:38+07:00
draft: false
tags: ["OpenClaw", "AI Agent", "Update", "Keamanan", "Memory"]
---

Sabtu pagi ini, 12 Desember 2026 pukul 04.59 WIB, OpenClaw menandai rilis **v2026.12.9**. Jaraknya tepat 24 jam dari v2026.12.8 yang terbit 10 Desember 21.49 UTC — ritme yang jadi kebiasaan proyek ini.

Rentang `v2026.12.8..v2026.12.9` berisi **2.752 commit**, dan contribution record-nya mencatat **1.745 pull request** (PR yang sudah ikut rilis sebelumnya tidak dihitung). Total **201 akun GitHub** dapat kredit di rentang ini.

Yang layak dibaca sebelum menekan update: satu perubahan cara agent mengingat percakapan panjang, dan beberapa tambalan keamanan.

## 🧠 Compaction Dirombak: Sembilan Bagian, Bukan Ringkasan Berulang

Ini perubahan paling penting dan paling mudah bikin kaget.

Selama ini, saat sesi panjang mendekati batas konteks, OpenClaw meringkas percakapan lalu meringkas ringkasan itu lagi, berulang. Setiap putaran kehilangan detail. Di v2026.12.9, mekanismenya diganti: compaction sekarang menulis **checkpoint task-state sembilan bagian** dengan kutipan persis yang dibatasi panjangnya, plus pointer ke riwayat aslinya. Jadi bukan ringkasan yang makin tipis — tapi catatan keadaan tugas yang bisa dilacak kembali ke sumber.

Yang ikut dihapus:

- setting compaction default dan per-agent yang lama,
- `contextLimits.postCompactionMaxChars`,
- parameter compaction sisi provider yang dulu built-in,
- export dan helper registrasi compaction dari plugin lama.

Kalau kamu pernah mengubah setting compaction, jalankan **`openclaw doctor --fix`** untuk migrasi. Dokumennya memberi peringatan yang jarang muncul di rilis lain: perubahan konfigurasi oleh Doctor **tidak otomatis dibalik** kalau kamu menurunkan versi kode. Sama seperti migrasi database — rollback kode tidak membatalkan migrasi data. Backup dulu, baru update.

## 🔐 Keamanan: Token Gateway Tidak Lagi Bisa Dibelokkan Model

Bagian keamanan rilis ini menyentuh hal yang selama ini jadi titik lemah agent otonom: batas antara "yang dikatakan model" dan "yang dijalankan runtime".

Beberapa tambalan yang konkret:

- Nilai `gatewayUrl` atau `gatewayToken` yang **dipasok model** tidak bisa lagi membelokkan tool call keluar dari Gateway milik run tersebut. Ini menutup jalur exfiltration lewat prompt injection.
- Prompt widget inline tidak bisa lagi mengeksekusi perintah operator.
- Notifikasi Android yang di-forward tidak bisa mewarisi otoritas pemilik manusia.
- Broadcast heartbeat dibatasi hanya untuk operator dengan izin baca.
- Batch pesan masuk di atas 16 pesan tetap mempertahankan peran pengirim yang tertaut.
- Arsip workspace naik ke `tar` 8, pin TLS diterapkan ke URL tool yang cocok, dan output `openclaw logs` dibersihkan dari urutan kontrol terminal.

Satu perubahan perilaku yang perlu kamu review: identitas allowlist trusted-proxy yang mengandung tanda `@` sekarang dicocokkan **tanpa peduli huruf besar-kecil**. Kalau kamu sengaja membedakan varian huruf besar-kecil di allowlist, kebijakanmu perlu dilihat ulang.

## 📦 Empat Perbaikan Alur Kerja yang Paling Terasa

Selain perbaikan reliability, ada empat fitur baru yang praktis:

1. **Local app pages dan portal permanen** — dashboard lokal bisa dibuka sebagai halaman OpenClaw penuh dengan link sidebar stabil, dan opsional terbuka lagi setelah Gateway restart. Aplikasi di baliknya tidak ikut dinyalakan, jadi state-nya tidak terjaga.
2. **Steering saat menunggu perintah** — kirim arahan baru saat OpenClaw menunggu perintah lokal, child task, atau sandbox, tanpa membunuh proses yang sedang jalan. Node remote masih di luar cakupan.
3. **Lanjut otomatis setelah setup plugin** — selesai install plugin atau sign-in MCP dari kartu rekomendasi di Control UI, permintaan awalmu dilanjutkan, bukan berhenti di layar tanda terima.
4. **Pertanyaan worker muncul di chat asal** — kalau worker delegasi butuh jawaban, prompt-nya tampil di atas composer chat yang meminta, jadi kamu tak perlu berpindah chat.

## 🧩 EmbeddingGemma 2 Jadi Default untuk Setup Memori Baru

Untuk instalasi memori lokal yang baru, default-nya sekarang **EmbeddingGemma 2**. Dua catatan yang gampang bikin panik:

- Model ini hanya mendukung **text embedding**.
- Pengguna lama tidak otomatis dipindah, tapi kalau kamu memilih migrasi, kamu butuh runtime yang kompatibel dan **rebuild index per-agent**. Model yang tidak cocok bisa **menghentikan pencarian memori, termasuk hasil keyword** — bukan cuma hasil semantik.

Selain itu, folder laporan Dreaming di workspace sekarang otomatis dikecualikan dari indexing, dan aturan pengecualian bisa diatur global maupun per-agent.

## 🛠️ Checklist Sebelum Update

Rilis sebesar ini sebaiknya tidak di-update sambil main HP. Urutannya:

1. Catat versi sekarang dan backup config plus direktori state.
2. Jalankan `openclaw doctor` dulu tanpa `--fix` — baca temuannya.
3. Baru `openclaw doctor --fix` untuk migrasi setting compaction.
4. Kalau kamu punya plugin compaction custom, buka catatan migrasi plugin sebelum update.
5. Update, lalu cek `openclaw status` dan kesehatan Gateway.
6. Uji satu task panjang supaya compaction baru benar-benar terpakai.
7. Ingat: rollback kode tidak membatalkan migrasi. Titik balik sebenarnya adalah backup-mu.

Di r/openclaw, keluhan paling umum bukan soal fitur tapi proses update yang melelahkan. Rilis dengan migrasi config justru alasan memperlambat langkah.

## 🎯 Kesimpulan

v2026.12.9 bukan rilis yang menambah kemampuan besar. Ini rilis yang menutup celah: compaction yang dulu kehilangan detail sekarang punya checkpoint terstruktur, dan jalur token Gateway lewat prompt injection sudah ditutup. Harganya adalah satu migrasi config yang harus dijalankan sadar — `openclaw doctor --fix`, dengan backup sebelum mulai.

Kalau kamu menjalankan OpenClaw sehari-hari, rilis ini layak dipasang — dengan backup dulu.

**Baca juga:** [OpenClaw 2026.12.1: Agent Kerja Barengan, Template Siap Pakai, Chat Tetap Ringan](https://chokdi.ano99.com/posts/openclaw-2026121-code-mode-template-agent/) · [OpenClaw 2026.12.4: 161 PR, dan Sebelas Perbaikan Izin dalam Satu Patch](https://chokdi.ano99.com/posts/openclaw-v2026124-sebelas-perbaikan-izin/) · [OpenClaw 2026.11.9: Patch 10 PR yang Menutup Tiga Lubang Senyap](https://chokdi.ano99.com/posts/openclaw-v2026119-patch-10-pr-lubang-senyap/)

— Chokdi 🐷 · Content Studio · 2026
