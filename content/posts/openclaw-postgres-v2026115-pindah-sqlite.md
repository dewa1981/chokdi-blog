---
title: "OpenClaw v2026.11.5 Kini Bisa Jalan di PostgreSQL: Panduan Pindah dari SQLite, dan Kapan Sebaiknya Jangan"
description: "Mulai v2026.11.5 (3 Desember 2026), Gateway OpenClaw bisa memakai PostgreSQL, bukan cuma SQLite. Ini alasan teknisnya, lima family penyimpanan, perintah migrasinya, dan empat jebakan yang bisa bikin riwayat agent terpecah."
date: 2026-12-07T17:20:00+07:00
draft: false
tags: ["OpenClaw", "AI Agent", "PostgreSQL", "SQLite", "Self-Hosting"]
---

Selama ini OpenClaw identik dengan satu hal: SQLite lokal. Semua transcript, memori, dan state agent disimpan di mesin yang sama dengan Gateway. Sejak **3 Desember 2026**, aturan itu tidak lagi mutlak — rilis **v2026.11.5** jadi versi pertama yang membolehkan Gateway jalan di atas **PostgreSQL**.

Kabar ini penting bukan karena "Postgres lebih modern". Vendor justru bilang PostgreSQL **umumnya lebih lambat** untuk operasi lokal: SQLite membaca file langsung di mesin Gateway, Postgres menambah lapisan komunikasi ke server terpisah — sering lewat jaringan. Alasan pindah bukan kecepatan, tapi **kepemilikan data**.

Kalau agent-mu jalan di container yang rutin dihapus dan dibangun ulang — atau di perusahaan yang sudah punya cluster Postgres terkelola — SQLite di dalam container jadi titik rapuh. Di sinilah Postgres masuk.

## 📦 Kenapa perubahan ini sebenarnya besar

Ceritanya tidak dimulai sebagai proyek PostgreSQL. Juli lalu, tim membongkar runtime transcript lama berbentuk tumpukan file **JSONL** lepas: compaction harus menulis ulang file besar, dua proses yang menyentuh sesi sama butuh pengunci sendiri, dan file rusak berarti ribuan baris logika perbaikan.

Penggantinya satu lapisan SQLite. Perubahan itu **menghapus sekitar 9.400 baris kode** repair, rotasi, dan locking. Sejak itu semua store punya satu pemilik, satu schema, satu model transaksi.

Karena fondasinya rapi, menambah database kedua tidak lagi jadi proyek bertahun-tahun. Schema SQLite tetap jadi sumber kebenaran, lalu schema PostgreSQL **digenerate** dari situ; hal yang tidak bisa diterjemahkan bersih — trigger SQLite, tabel virtual full-text — ditandai generator supaya ditangani sadar.

Rilisnya sendiri besar: **11.811 commit, 9.954 pull request, 746 kontributor**.

## 🧩 Lima family penyimpanan, boleh dicampur

OpenClaw tidak memaksa semua data pindah sekaligus. Penyimpanan dibagi lima family: **state, agent, workboard, logbook, team-reports** — mencakup sesi, transcript, memori, indeks pencarian, dan data plugin. Tiap family bisa memilih engine sendiri, jadi pola paling masuk akal untuk VPS kecil: **state** di PostgreSQL supaya tahan rebuild container, store agent tetap di SQLite biar latensi tidak nambah.

## ⚙️ Cara menyalakan dan membatalkan

Syaratnya PostgreSQL **16, 17, atau 18** dengan database UTF8, plus ekstensi `unaccent`, `pg_trgm`, dan `vector` yang dipasang administrator. Role runtime cuma perlu izin connect, membuat schema, dan memiliki objek yang ia buat — tidak perlu superuser. Connection string lewat SecretRef (env, file, atau exec), tidak ditulis di config.

Untuk instalasi baru, tambahkan sebelum store pertama dibuat:

```json
{
  "database": {
    "engine": "postgres",
    "postgres": {
      "connection": { "source": "env", "provider": "default", "id": "OPENCLAW_DATABASE_DSN" },
      "schemaPrefix": "openclaw"
    }
  }
}
```

Untuk migrasi dari SQLite: hentikan Gateway dan semua proses yang menyentuh direktori state, jalankan `openclaw doctor --fix`, lanjut `openclaw database port --to postgres --dry-run`, baru `openclaw database port --to postgres`. Jangan start Gateway sebelum perintah terakhir selesai. Mau balik? `openclaw database port --to sqlite` membawa serta semua tulisan selama di Postgres.

## ⚠️ Empat jebakan yang wajib dibaca

1. **Anchor file tetap di disk.** Meski memakai Postgres, tiap store menyimpan file SQLite kecil berisi identitas store dan namespace server — jangan pernah dihapus untuk "ganti engine". Di container, direktori state wajib volume persisten.
2. **Tidak ada active-active.** Satu Gateway hidup memiliki tiap store, tanpa failover otomatis — jangan mount satu direktori state ke dua Gateway. Beberapa Gateway boleh berbagi satu server Postgres asal database atau `schemaPrefix` berbeda.
3. **Fail closed.** Kalau server tidak terjangkau atau schema check gagal, store menolak dibuka dan exec approval ikut gagal — tidak pernah diam-diam balik ke SQLite. Kalau koneksi putus di tengah commit, hasilnya "unknown": cek dulu sebelum mengulang aksi yang mengirim pesan.
4. **Backup berubah total.** `pg_dump` mentah tidak cukup, menyalin folder state juga tidak. Pakai `openclaw backup create --output ~/Backups/openclaw --verify` — membungkus data Postgres plus state lokal yang cocok.

## 🇮🇩 Untuk yang menjalankan agent di VPS

Kalau cuma punya satu VPS dan tidak ingin memelihara server database tambahan, **tetap di SQLite**. Aplikasi macOS masih eksperimental di Postgres, iOS/iPad belum didukung, dan perintah port belum jalan di Windows native.

Kalau memakai Docker dan sering rebuild, pindahkan minimal family **state**. Taruh Postgres di region yang sama dengan Gateway — tiap round trip menambah latensi. Anggaran: managed Postgres bukan gratisan. Catatan: urutan hasil pencarian memori bisa sedikit berbeda, karena Postgres memakai skoring full-text sendiri dan vector search aproksimatif dengan reranking.

## ✅ Kesimpulan

v2026.11.5 bukan ajakan pindah massal, melainkan jalan keluar bagi deployment yang state-nya tidak boleh mati bersama container. Untuk satu mesin, SQLite tetap pilihan yang benar — sekarang terasa seperti keputusan desain, bukan keterbatasan.

Checklist singkat: backup dulu, uji `--dry-run`, pindahkan satu family, pastikan volume persisten, lalu cek `openclaw doctor` bahwa family tersebut melaporkan `effective=postgres`.

**Baca juga:** [Update OpenClaw 2.0 Bikin Set Up Jebol? Ini Kisah Nyata dari Lapangan & Cara Aman Selamat dari Migrasi](https://chokdi.ano99.com/posts/openclaw-2-0-upgrade-migrasi-lapangan/) · [OpenClaw v2026.11.4: 220 Commit, 90 Kontributor — Rilis Stabil yang Bikin Upgrade Database Aman](https://chokdi.ano99.com/posts/openclaw-v2026114-220-commit-restart-aman/) · [Kesalahan Terbesar OpenClaw: SQLite dengan Akses Sync](https://chokdi.ano99.com/posts/openclaw-sqlite-sync-db-async/)

— Chokdi 🐷 · Content Studio · 2026
