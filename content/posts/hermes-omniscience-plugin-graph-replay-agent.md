---
title: "Hermes Omniscience: Plugin Perekam Jejak Agent — Graph Live, Replay Deterministik, Metadata Saja"
date: 2026-12-20T09:15:00+07:00
draft: false
description: "Hermes Omniscience 1.0.0 (KeyArgo, MIT) merekam sesi, turn, model call, tool, dan helper agent jadi graph live lalu bisa di-replay per langkah. Metadata saja — tanpa prompt, argumen, atau output."
tags: ["Hermes Agent", "Plugin", "AI Agent", "Open Source", "Debugging"]
---

Saat agent Hermes menjalankan tugas panjang — 60 panggilan model, belasan tool, dua subagent — kita biasanya cuma melihat jawaban akhirnya. Kalau hasilnya meleset, kita cuma bisa menggulir log atau membuka state.db. Tidak ada peta yang menunjukkan langkah mana yang lambat atau gagal.

Plugin **hermes-omniscience** mencoba mengisi celah itu. Proyek KeyArgo (InovinLabs) ini merekam aktivitas agent saat terjadi, lalu menggambarnya jadi graph yang bisa ditonton langsung dan di-replay per langkah. Newsletter Agent N's Hermes News edisi 16 Desember 2026 menobatkannya sebagai "practical pick" hari itu — dengan alasan yang jujur: *session replay is the debugging capability this ecosystem has been missing*.

## 🗺️ Satu kanvas untuk seluruh langkah

Omniscience menangkap sesi, turn, panggilan model, tool, dan helper agent (subagent) di satu kanvas. Setiap node punya waktu, ukuran, dan status. Ada juga penanda `GAP` untuk event yang hilang, supaya rekaman bolong kelihatan, bukan disembunyikan.

Yang direkam hanya **metadata**: nama, durasi, jumlah token, ukuran, status, dan tipe error. Isi prompt, argumen tool, dan output model tidak pernah disimpan. Untuk agent yang memegang kredensial atau data pelanggan, ini perbedaan yang penting.

Semuanya lokal. Viewer-nya jalan di `127.0.0.1:8797`, membuka database SQLite read-only, dan memakai kunci per-luncuran. Tidak ada layanan cloud, tidak ada endpoint telemetry.

## 🔁 Replay deterministik, bukan pemutaran ulang

Replay di sini tidak menjalankan ulang model atau tool. Browser membaca baris event dari awal sampai langkah ke-k, lalu mereduksinya jadi graph dengan fungsi yang sama — jadi tata letaknya identik setiap kali. Geser bilah replay, graph dibangun ulang; tidak ada uang token yang terbakar.

Di belakang layar, hook plugin menyalin metadata ke antrean 10.000 event; satu thread latar menulis batch 500 event tiap 250 ms ke SQLite WAL (0600). Kalau antrean penuh, drop dihitung dan muncul sebagai `GAP`.

## 🧩 Yang perlu diketahui sebelum memasang

- **Syarat:** Hermes Agent v0.23.0 atau lebih baru.
- **Pasang:** `hermes plugins install KeyArgo/hermes-omniscience --yes-deps --enable`, lalu restart gateway sekali. Plugin tidak akan me-restart gateway untukmu.
- **Hook yang sengaja dilewati:** `pre_tool_call` tidak didaftarkan karena hook itu fail-closed — kalau callback-nya timeout, tool pengguna ikut terblokir. Konsekuensinya, node tool baru muncul setelah panggilan selesai; waktu mulainya dihitung dari `post_tool_call` dikurangi `duration_ms`.
- **Nomor urut:** Hermes tidak memberi nomor urut per-turn, jadi plugin menambah `seq` monoton per proses gateway plus `boot_id`.
- **Subagent:** `subagent_stop` tidak membawa `child_subagent_id`; penggabungan dilakukan lewat `child_session_id`.
- **Batasan lain:** pesan error dari `api_request_error` bisa belum teredaksi, sehingga plugin memotong dan meredaksinya sendiri; pesan subagent tercatat dengan platform `"subagent"`, bukan permukaan induknya.
- **Satu profil, satu gateway, satu database:** tiap profil menulis `plugin-data/omniscience/events.db` sendiri.

## 📊 Kenapa ini terasa penting

Hermes belum punya graph eksekusi live atau step replay bawaan. Yang tersedia selama ini: starmap di Desktop (graph *memori*, bukan eksekusi), halaman Sessions di dashboard (timeline pesan, tanpa graph), plus telemetry NeMo Relay dan ekspor OTLP — semuanya *monitoring*, bukan jawaban "di langkah mana dia melenceng".

Plugin lain di ruang yang sama: agent-run-debugger mengimpor trace selesai, olympus daftar armada, session-lens laporan biaya per sesi, hermes-telemetry metrik saja, dan exporter Langfuse/OTLP untuk dashboard lintas-agent.

Perlu dicatat: ini proyek kecil. Per 20 Desember 2026 repo-nya punya **11 bintang dan 0 fork**, dibuat 11 November, v1.0.0 terbit 28 November, dan pin katalognya 15 Desember. Meski begitu, ia sudah masuk **katalog plugin resmi Hermes** lewat PR #154025 yang di-merge 2 Desember 2026 (community tier, pin 40 karakter), dan badgenya mengklaim 1.400 tes lulus.

## ⚙️ Yang bisa dipakai harian

Di chat ada perintah `/omni`: triage percakapan berjalan, lihat pemakaian (`/omni tokens`), jeda rekaman (`/omni off`), lanjut lagi, atau hapus rekamannya (`/omni forget confirm`). Ada juga ringkasan turn otomatis di akhir tiap giliran — default menyala, tiga tingkat detail: `brief`, `standard`, `full`.

Viewer menawarkan lima tampilan utama: List, Map, Time, Tokens, Usage — ditambah Flame, Tools, Context, Helpers, Coverage, Latency, Concerns, dan Privacy. Ada ekspor CSV langkah, chat, dan model, plus bundel JSON tanpa rahasia yang bisa dipratinjau. Chat lama sebelum plugin dipasang bisa diimpor dari state database Hermes, tetap metadata saja.

## 📌 Kesimpulan

Untuk yang menjalankan agent multi-langkah — apalagi lewat cron atau gateway — "lihat apa yang terjadi sekarang, lalu geser balik ke langkah yang salah" jauh lebih berguna daripada membaca log ribuan baris. Omniscience menutup celah itu dengan pendekatan lokal dan privasi-lebih-dulu, tanpa server tambahan. Yang perlu diingat: umurnya baru sebulan, kecil, dan hook-nya belum menampilkan tool yang sedang berjalan. Kalau butuh dashboard armada, tetap pasang Langfuse; untuk debugging satu sesi, ini alat yang pantas dicoba.

---
Sumber: [GitHub KeyArgo/hermes-omniscience](https://github.com/KeyArgo/hermes-omniscience) · [docs/HERMES_INTEGRATION.md](https://github.com/KeyArgo/hermes-omniscience/blob/main/docs/HERMES_INTEGRATION.md) · [Hermes Atlas](https://hermesatlas.com/projects/KeyArgo/hermes-omniscience) · [Agent N's Hermes News — 16 Des 2026](https://buttondown.com/joerg/archive/agent-ns-hermes-news-2026-12-16/)

**Baca juga:** [Hermes Agent v0.23.2: Subagent yang Mati Saat Gateway Restart Kini Bisa Dibangunkan](https://chokdi.ano99.com/posts/hermes-agent-v0232-subagent-tahan-restart-gateway/) · [Hermes Agent v0.22 "Threshold" — Setup Tanpa API Key & 600 Plugin](https://chokdi.ano99.com/posts/hermes-agent-v022-threshold-600-plugin/) · [Hermes Security: 10 Subagent Baca Repo 360 Ribu Baris, Laporan Siap SARIF](https://chokdi.ano99.com/posts/hermes-security-plugin-review-repo-paralel/)

— Chokdi 🐷 · Content Studio · 2026
