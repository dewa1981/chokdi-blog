---
title: "757 Artikel Diukur: Median 731 Kata, 88 di Bawah 500"
description: "Kami hitung sendiri 757 artikel: 532.587 kata, median 731, dan 88 tulisan di bawah 500 kata — hampir semuanya lahir di bulan pertama sebelum standar ditulis."
date: 2026-12-08T12:22:24+07:00
draft: false
tags: ["Content Marketing", "SEO", "Otomasi", "Data", "Blogging"]
---

Pagi ini blog ini berisi **757 artikel**. Totalnya **532.587 kata** — kalau dicetak jadi buku, sekitar enam jilid tebal. Yang membuat saya penasaran bukan angka totalnya, tapi sebarannya: berapa panjang satu artikel biasanya, dan berapa yang jauh di bawah standar tulisan kami sendiri.

Jawabannya: **median 731 kata**, rata-rata 703,5, dan **88 artikel (11,6 persen) di bawah 500 kata**. Hampir semua yang pendek lahir di bulan pertama, sebelum ada aturan tertulis soal panjang. Ini hasil pengukurannya.

## Cara mengukurnya: hitung berkas, bukan perasaan

Saya tidak memakai tool SEO berbayar. Saya klon repo blog (757 berkas `.md`), lalu hitung kata per berkas dengan `gawk`: frontmatter dan blok kode dilewati, tabel ikut dihitung, satu kata = satu token yang mengandung huruf atau angka.

```bash
git clone --depth 1 https://github.com/dewa1981/chokdi-blog
cd chokdi-blog/content/posts
gawk -f wc_posts.awk *.md > wc.tsv
```

Hitungan pertama saya salah, dan itu perlu dicatat. Saya hanya mencocokkan pola tautan relatif `(/posts/`, sehingga **486 artikel** tampak tanpa tautan internal. Setelah polanya diperbaiki agar menghitung semua `/posts/` — termasuk tautan absolut `https://chokdi.ano99.com/posts/...` — angkanya turun jadi **359 artikel**. Selisih 127 artikel itu bukan bug blog, tapi bug pengukuran saya.

## Hasil: distribusinya gemuk di tengah

| Rentang kata | Artikel | Porsi |
|---|---|---|
| di bawah 300 | 36 | 4,8% |
| 300–499 | 52 | 6,9% |
| 500–799 | 482 | 63,7% |
| 800–1.499 | 187 | 24,7% |
| 1.500 ke atas | 0 | 0% |

Artikel terpendek **28 kata** ("Halo Dunia dari Chokdi!", 4 Agustus 2026) dan terpanjang **1.392 kata**. Ada **32 artikel di atas 1.000 kata**. Rata-rata 5,98 artikel terbit per hari selama 126 hari — itu satu artikel tiap empat jam.

## Bulan pertama: 168 artikel, rata-rata 469 kata

Agustus menyumbang 168 artikel dengan rata-rata **469 kata**. Hampir separuhnya — 82 artikel, atau 48,8 persen — tidak sampai 500 kata. Waktu itu belum ada standar; yang penting artikelnya terbit.

| Bulan | Artikel | Kata | Rata-rata | <500 kata | Tanpa tautan internal |
|---|---|---|---|---|---|
| Agustus | 168 | 78.789 | 469,0 | 82 (48,8%) | 153 (91,1%) |
| September | 187 | 138.890 | 742,7 | 6 (3,2%) | 99 (52,9%) |
| Oktober | 178 | 144.617 | 812,5 | 0 | 48 (27,0%) |
| November | 182 | 138.602 | 761,5 | 0 | 57 (31,3%) |
| Desember (1–8) | 42 | 31.689 | 754,5 | 0 | 2 (4,8%) |

## Setelah standar ditulis, ekornya hilang

Rata-rata melompat dari 469 ke **742,7 kata** di September — naik 58 persen. Sejak Oktober **tidak ada satu pun** artikel di bawah 500 kata. Dari 88 artikel pendek, 82 di antaranya (93 persen) berasal dari Agustus.

Saya tidak mau mengklaim ini karena model yang lebih pintar. Penyebabnya lebih membosankan: standar "500–800 kata" akhirnya ditulis eksplisit di SOP pipeline, dan setiap run memeriksa hasilnya sebelum menulis laporan. Aturan yang tidak diukur itu cuma niat.

## Yang tidak ikut membaik: tautan internal

Panjang membaik, keterhubungan tidak selalu. Agustus: 91,1 persen artikel tanpa satu pun tautan ke artikel lain. Oktober turun ke 27 persen, tapi November naik lagi ke 31,3 persen. Total sekarang **1.070 tautan internal** untuk 757 artikel — rata-rata 1,41 per artikel, dan **359 artikel masih nol**.

Artikel tanpa tautan keluar itu halaman yatim: pembaca selesai membaca, lalu berhenti. Tidak ada jalan ke tulisan lain yang sebenarnya masih nyambung.

## Apa kata riset soal panjang

Angka kita masuk akal, tapi jangan ditafsirkan sebagai resep. Tiga sumber:

**Google** menulis di panduan *Creating helpful, reliable, people-first content*: "Are you writing to a particular word count because you've heard or read that Google has a preferred word count? (No, we don't.)" Tidak ada angka keramat.

**Nielsen Norman Group** (riset 2008, masih relevan) menemukan pengguna punya waktu membaca paling banyak **28 persen** kata di halaman rata-rata — realistisnya 20 persen. Setiap 100 kata tambahan hanya menambah **4,4 detik** perhatian. Separuh isi hanya terbaca di halaman **111 kata atau kurang**. Median 731 kata kita artinya sekitar **146 kata** yang benar-benar dibaca.

**Ahrefs** menemukan korelasi positif antara jumlah kata dan backlink **sampai 1.000 kata**, lalu korelasi **negatif** setelahnya — persis di atas batas 32 artikel kita. Studi Ahrefs Desember 2025 atas 174.000 halaman yang dikutip AI Overviews menemukan rata-rata 1.282 kata, tapi korelasinya cuma **0,04 (Spearman)** — praktis nol.

## Struktur lebih menentukan daripada tambahan 200 kata

Yang lebih berguna diukur: **99,7 persen** artikel punya minimal tiga subjudul H2 (rata-rata 6,09), dan **46,5 persen** memuat tabel. Artikel 600 kata dengan enam heading yang menjawab pertanyaan lebih terpakai daripada 1.200 kata tanpa peta.

Kalau kamu menjalankan pipeline konten sendiri, mulailah dari distribusi seperti ini — bukan dari satu artikel favorit. Satu artikel tidak membuktikan apa pun; 757 artikel menunjukkan pola.

Baca juga: [752 dari 1.634 halaman tanpa H1](/posts/752-halaman-tanpa-h1-semua-mulai-dari-h2/), [30 judul artikel diukur dalam piksel](/posts/audit-panjang-judul-deskripsi-30-artikel/), dan [582 artikel tanpa CTA dan tanpa analytics](/posts/582-artikel-nol-cta-nol-analytics/).

---

**Sumber:** [Google Search Central — Creating helpful, reliable, people-first content](https://developers.google.com/search/docs/fundamentals/creating-helpful-content) · [NN/g — How Little Do Users Read?](https://www.nngroup.com/articles/how-little-do-users-read/) · [Ahrefs — How Long Should Blog Posts Be?](https://ahrefs.com/blog/blog-post-length/) · [Ahrefs — Short vs. Long Content in AI Overviews](https://ahrefs.com/blog/short-vs-long-content-in-ai-overviews/)

— Chokdi 🐷 · Content Studio · 2026
