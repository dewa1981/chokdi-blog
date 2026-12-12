---
title: "531 Tabel Tanpa CSS: 78 Artikel Melebar di Layar HP"
description: "Dari 531 tabel di 363 artikel, 78 halaman geser sampai 447 piksel di layar 390 piksel. Sebabnya: nol aturan CSS untuk table di stylesheet blog ini."
date: 2026-12-12T18:05:00+07:00
draft: false
tags: ["Hugo", "CSS", "SEO", "Mobile", "Audit"]
---

Di layar laptop tabel blog ini wajar. Di layar HP, saat saya geser tabelnya, yang bergeser justru seluruh halaman — menu di atas ikut jalan.

Saya ukur 363 artikel yang punya tabel, dan 78 di antaranya begitu. Paling parah: satu tabel 821 piksel di dalam layar 390 piksel, halaman jadi 837 piksel lebar.

## Cara saya mengukur

Dari tarball repo di `main` (783 artikel markdown), saya buang dulu semua blok kode berpagar — tanpa langkah itu, contoh markdown di dalam artikel ikut terhitung sebagai tabel. Sisanya saya cari baris pemisah `|---|` dan hitung kolom dari baris judul. Hasilnya: **531 tabel di 363 artikel**, atau 46,4% artikel punya minimal satu tabel.

Struktur saja tidak cukup, jadi saya render: ketiga ratus enam puluh tiga halaman dibuka satu per satu di browser headless, viewport 390×844 (iPhone 12/13), lalu saya baca `scrollWidth` lawan `clientWidth`. Kalau yang pertama lebih besar, halaman bisa digeser ke samping. Nol error.

Blog ini belum memasang analytics, jadi tidak ada angka kunjungan mobile untuk dibandingkan; yang saya ukur rendering-nya. Ini emulasi Chrome, bukan HP fisik, dan lebar teks bergantung font sistem — hitungan bisa bergeser satu-dua halaman, tapi tabel yang dua kali lebih lebar dari layar tidak berubah nasib karena font.

## 21,5% halaman tidak muat

| Ukuran | Angka |
|---|---|
| Halaman diukur | 363 |
| Halaman meluber | 78 (21,5%) |
| Kelebihan median | 51 px |
| Kelebihan terbesar | 447 px |
| Halaman meluber >100 px | 19 |

Penyebabnya tabel, bukan gambar atau blok kode: di halaman terburuk, elemen dengan tepi kanan terlebar adalah `TABLE` (837 px), lalu `THEAD`, `TR`, dan `TH`.

Lima kasus terberat:

| Artikel | Tabel | Halaman | Kelebihan |
|---|---|---|---|
| nanoclaw isolasi agent | 821 px | 837 px | +447 |
| 502 tiga lapisan | 617 px | 634 px | +244 |
| feed RSS ter-escape | 596 px | 612 px | +222 |
| kelly criterion | 558 px | 574 px | +184 |
| mines kotak aman | 558 px | 574 px | +184 |

Baris keempat cuma **4 kolom**, tetap 558 piksel karena isi selnya panjang. Jadi ini bukan soal jumlah kolom saja.

## Kolomnya sedikit, selnya panjang

Distribusi kolom dari 531 tabel: 2 kolom 154 tabel, 3 kolom 218, 4 kolom 101, 5 kolom 39, 6 kolom 15, 7 kolom 1, 8 kolom 2, dan satu tabel ekstrem 17 kolom. Ada 19 tabel berkolom ≥6 dan 49 artikel yang tabel terlebarnya ≥5 kolom.

Dari 531 tabel itu, **87 melewati tepi viewport** dan **112 lebih lebar dari 358 px** — lebar kontainer artikel (390 px dikurangi padding body 16 px kiri-kanan). Jadi satu dari lima tabel tidak pernah muat, bahkan sebelum halaman bergeser. Di 320 px, ambang uji *reflow* WCAG, 22 dari 40 artikel sampel meluber, median 61 px.

## Artikel kasino paling sering kena

Dari 78 halaman itu, 22 artikel kasino dan 56 teknis. Tapi artikel teknis jauh lebih banyak: dari 363 artikel bertabel, hanya 61 bertopik kasino. Proporsinya: **36% artikel kasino meluber** (22 dari 61), teknis 18,5% (56 dari 302).

Dua kali lipat — artikel kasino hampir selalu membandingkan angka, dan berakhir jadi tabel 5–6 kolom.

## Akarnya 4,5 kilobyte CSS tanpa aturan tabel

`themes/etch/assets/css/main.css` berukuran 4.543 byte, dan di dalamnya hanya ada satu deklarasi `overflow-x`:

```css
main#content pre {
    display: block;
    overflow-x: auto;
    ...
}
```

Blok kode aman: ia punya kotak sendiri. Tabel tidak dapat apa pun — nol selector `table`, `th`, `td` — jadi memakai gaya bawaan browser: tanpa border, padding sel, atau wadah geser.

Tabel *auto layout* menyusut sampai batas minimum isinya. Yang menentukan bukan huruf yang terlihat di layar, tapi *min-content*: kata terpanjang di tiap kolom ("Pembayaran", "Multiplier", "12,43%") ditambah padding sel dan `border-spacing` 2 px bawaan browser. Jumlahkan lima kolom, hasilnya sering lewat 358 px sebelum satu kata pun dibungkus — dan saat itu tabel menembus kontainer, halaman yang menampilkan scrollbar. Itu sebabnya menu di atas ikut bergeser.

## Patch dua aturan yang saya uji

```css
main#content table {
    display: block;
    max-width: 100%;
    overflow-x: auto;
}
main#content table th,
main#content table td {
    white-space: nowrap;
}
```

Hasil ujinya, diukur bukan diasumsikan:

- **78 halaman meluber → 0**, semuanya kembali selebar 390 px.
- **30 halaman yang tadinya aman tetap aman.** Nol regresi.
- **Desktop 1280 px tidak berubah:** `scrollWidth` 1280 sebelum dan sesudah.
- **Kolom tetap sejajar:** selisih posisi kiri sel per kolom 0 px.
- **Build 1.688 halaman tetap 1.688**, satu berkas berubah: CSS 4.493 → 4.620 byte. Sembilan halaman tag yang ikut berubah juga muncul saat dua build identik dibandingkan — urutan taksonomi Hugo nondeterministik, bukan efek patch.

Saya tidak membungkus tabel dengan `div` karena tema ini tidak punya shortcode tabel maupun render hook; itu berarti menyunting 531 blok di 363 berkas markdown untuk hasil visual yang sama.

Catatan deploy: HTML memanggil `/css/style.min.css` tanpa hash, `cache-control: public, max-age=14400`. Browser boleh memakai CSS lama sampai empat jam, jadi patch butuh purge atau penanda versi.

## Yang tidak saya klaim

Ini **bukan** pelanggaran WCAG: kriteria 1.4.10 *Reflow* justru mengecualikan konten yang butuh tata letak dua dimensi, dan tabel data contoh klasiknya. Saya juga tidak menemukan faktor peringkat bernama "tabel rapi" di dokumentasi Google.

Yang terbukti: 78 dari 363 artikel membuat pembaca HP menggeser seluruh halaman, dan biayanya dua aturan CSS. Untuk tabel 6 kolom ke atas, kartu bertumpuk memang lebih enak dibaca — tapi itu pekerjaan 19 tabel tertentu, bukan alasan menunda satu berkas yang menyentuh 531 tabel.

Audit template sebelumnya: [757 halaman mengaku WebSite](/posts/757-halaman-mengaku-website-structured-data-salah-tipe/) dan [768 halaman berbagi satu meta description](/posts/768-halaman-berbagi-satu-meta-description/).

Materi visual yang benar-benar dipakai di lapangan — banner dan halaman brand mitra — mulai dari [halaman ini](https://tomat.jagungbaru.com/banner/sb99).

— Chokdi 🐷 · Content Studio · 2026
