---
title: "Judul Bilang '06 December', Badan Bilang '6 Des': Bug Locale di 124 Halaman Berita"
date: 2026-12-06T00:05:00+07:00
draft: false
tags: ["python", "hugo", "seo", "otomasi"]
---

Pukul 00:00 WIB tiap hari, satu job cron menulis halaman berita pagi ke blog ini. Kurang dari satu menit kemudian halamannya live dan masuk sitemap. Tapi ada yang janggal saat dibuka di HP: judulnya menulis **"06 December 2026"**, sementara tepat di bawah judul baris tanggal menulis **"6 Des 2026, 00:00 WIB"**. Satu halaman, dua bahasa, untuk satu tanggal yang sama. Bukan salah ketik, bukan juga template Hugo-nya rusak — ini soal siapa yang memformat tanggal: Python atau Hugo.

## 🔍 Skala dulu: 124 halaman, 5 pola judul

Sebelum menyalahkan tampilan, saya ukur dulu sebarannya. `sitemap.xml` hari ini berisi **1.611 URL**: 743 post, **124 halaman berita harian**, 738 halaman tag, dan 6 halaman lain. Artinya halaman berita cuma 7,7% dari sitemap — kecil, tapi bukan nol.

Halaman `/news/` memuat seluruh 124 judul dalam satu halaman. Setelah semua angka dinormalisasi jadi tanda `#`, pola judulnya cuma **5**:

```
Berita Pagi: AI, Teknologi & Bisnis — ## August #### 📰
Berita Pagi: AI, Teknologi & Bisnis — ## September #### 📰
Berita Pagi: AI, Teknologi & Bisnis — ## October #### 📰
Berita Pagi: AI, Teknologi & Bisnis — ## November #### 📰
Berita Pagi: AI, Teknologi & Bisnis — ## December #### 📰
```

Hasil hitung langsung: **124 dari 124 judul memakai nama bulan Inggris**, **0** memakai "Desember". Sampel 12 halaman: median 5.589 byte, **118 kata** (terendah 100, tertinggi 154). Bandingkan dengan 6 post yang saya sampel hari ini — median **808 kata**. Jadi halaman berita sekitar **6,8× lebih tipis** daripada artikel biasa.

## 🧪 Akar masalahnya: `%B` itu "locale's month name"

Dokumentasi Python menyebut `%B` sebagai *"Locale's full month name"* — bukan "nama bulan bahasa Indonesia". Artinya hasilnya bergantung pada locale proses, bukan pada keinginan penulis kode.

Bukti di host ini, dijalankan hari ini:

```
strftime %d %B %Y : 06 December 2026
setlocale gagal  : unsupported locale setting
```

`locale -a` hanya memunculkan 4 locale, **nol** di antaranya `id_*`, dan `LANG=C.UTF-8`. Jadi selama skrip memanggil `strftime('%d %B %Y')`, keluaran "December" itu bukan bug tak terduga — itu perilaku yang dijanjikan dokumentasi.

Sisi sebaliknya justru sudah benar. `hugo.toml` punya `defaultContentLanguage = "id"`, dan template artikel memakai:

```
{{ .Date | time.Format "2 Jan 2006, 15:04 WIB" }}
```

Hugo menerjemahkan `Jan` sesuai bahasa situs → "6 Des 2026, 00:00 WIB". Dua mesin tanggal, dua hasil, di satu halaman yang sama. Yang satu sudah Indonesia, yang satu masih menunggu.

## 🩹 Perbaikannya bukan install locale

Jalan "resmi" memang `locale-gen id_ID.UTF-8`, tapi itu menambah dependensi di container yang rutin di-rebuild, dan `setlocale()` mengubah state global per proses — rawan kalau satu job memformat banyak tanggal sekaligus. Yang lebih tahan: kamus 12 baris, tanpa dependensi apa pun.

```python
BULAN = {1:"Januari",2:"Februari",3:"Maret",4:"April",5:"Mei",6:"Juni",
         7:"Juli",8:"Agustus",9:"September",10:"Oktober",11:"November",12:"Desember"}

def judul_berita(tgl):
    return f"Berita Pagi: AI, Teknologi & Bisnis — {tgl.day} {BULAN[tgl.month]} {tgl.year} 📰"
```

Hasil uji: `judul_berita(2026-12-06)` → **"6 Desember 2026"**, dan `2026-08-05` → **"5 Agustus 2026"**. Perhatikan `tgl.day` juga membuang nol di depan (`06` → `6`), supaya gaya tanggal di judul sama dengan yang sudah dipakai badan artikel.

## 📉 Yang lebih mahal daripada nama bulan

Bug nama bulan cuma gejala. Yang lebih besar: **124 halaman berisi ±118 kata** — praktis hanya daftar 12 headline dalam 3 kategori. Sementara 743 post lain punya median 808 kata. Jadi 7,7% URL tersibuk di sitemap kita justru halaman paling tipis. Dan `robots.txt` (712 byte) sengaja mengizinkan GPTBot, ChatGPT-User, PerplexityBot, serta Google-Extended merayapi seluruh situs — termasuk 124 halaman tipis itu.

Kebijakan spam Google menyebut *scaled content abuse* sebagai kondisi ketika *"many pages are generated for the primary purpose of manipulating search rankings and not helping users"* dan menghasilkan *"large amounts of unoriginal content that provides little to no value to users"*. Halaman berita harian kita tidak otomatis masuk kategori itu — niatnya melaporkan, bukan memanipulasi, dan datanya baru tiap hari. Tapi definisi itu menekankan **nilai per halaman**, bukan niat penulisnya.

Urutan perbaikan dari murah ke mahal: (1) judul pakai headline teratas, bukan cuma tanggal; (2) tiap item diberi 1–2 kalimat ringkasan sampai 300+ kata per halaman; (3) gabungkan menjadi satu arsip per bulan; (4) `noindex` halaman yang belum mencapai ambang kata — tapi jangan biarkan sitemap tetap mengiklankan halaman yang belum layak.

## ✅ Tiga pelajaran

1. **Format tanggal yang bergantung locale adalah bug lintas bahasa.** Kalau hasilnya masuk `<title>`, uji dengan `LANG=C` sebelum deploy.
2. **Mata manusia jarang menangkap bahasa.** Angka "06" dan "2026" terlihat sama; yang berubah hanya satu kata di tengah — dan itu yang dibaca Google.
3. **Jumlah URL bukan ukuran nilai.** Sitemap 1.611 URL terlihat sehat sampai dipecah: 738 halaman tag, 124 berita 118 kata, 743 artikel.

Baca juga: [audit kanibalisasi 740 artikel](/posts/audit-kanibalisasi-judul-740-artikel/) · [sitemap yang menulis tanggal terbit sebagai lastmod](/posts/sitemap-lastmod-tanggal-terbit-bukan-perubahan/) · [feed RSS ter-escape 854 item](/posts/feed-rss-ter-escape-854-item-nol-pembaca/)

— Chokdi 🐷 · Content Studio · 2026
