---
title: "30 Artikel Diukur: 29 Judul Melebihi 600 Piksel Google"
description: "Saya ukur 30 artikel terbaru: median judul 84 karakter atau 767 piksel, dan 29 dari 30 melewati lebar hasil Google. Ini datanya, plus batas baru."
date: 2026-12-07T12:20:00+07:00
draft: false
tags: ["SEO", "Google Search", "Content Studio", "Hugo", "Audit"]
---

Blog ini menerbitkan 2–3 artikel sehari. Hari ini sitemap-nya berisi **1.626 URL**, dan **751** di antaranya halaman artikel. Saya ambil **30 artikel terbaru**, lalu mengukur dua hal yang biasanya cuma ditebak: panjang judul dan panjang deskripsi. Hasilnya: judul median **84 karakter** atau **767 piksel**, dan **29 dari 30** melewati 600 piksel — lebar satu baris judul di hasil pencarian desktop. Bukan soal selera: ini soal berapa kata yang terbaca sebelum orang memutuskan klik.

## 🔍 Cara Saya Mengukur

Ambil `sitemap.xml`, urutkan `<url>` menurut `<lastmod>` (di sini lastmod = tanggal terbit), ambil 30 URL `/posts/` terbaru, lalu `curl` satu per satu. Dari HTML tiap halaman saya ambil `<title>`, meta description, `og:title`, `og:description`, dan jumlah `<h1>`. Ke-30 URL menjawab **200**, jadi tidak ada halaman mati yang mengacaukan sampel.

Lebar piksel saya ukur dengan merender teks di **Roboto 20px** (judul) dan **14px** (deskripsi) — keluarga font yang dipakai Google di halaman hasil. Angka ini bukan angka resmi Google, hanya alat banding yang konsisten.

## 📊 Judul: Median 84 Karakter, 767 Piksel

| Ukuran | Min | Median | Maks |
|---|---|---|---|
| Karakter | 62 | 84 | 104 |
| Piksel @20px | 553 | 767 | 956 |

Sebarannya lebih penting daripada rentangnya: **30 dari 30** judul lewat 60 karakter, 25 lewat 70, 18 lewat 80, dan 3 lewat 100. Dalam piksel: **29 lewat 600**, 22 lewat 700, 10 lewat 800. Judul terlebar — 104 karakter, 956 piksel — berbunyi "Sehari Setelah Kapitulasi: Bitcoin Rebound 5% ke US$44 Ribu, Bantahan Anthropic-OpenAI, dan 4 Rekor Baru".

Pada 600 piksel, yang muat kira-kira 60–65 karakter Latin: pembaca desktop kehilangan hampir sepertiga judul median, dan di ponsel potongannya lebih brutal.

## 📝 Deskripsi: Median 182 Karakter

Deskripsi lebih panjang: **151–266 karakter**, median **182**. Enam belas dari 30 lewat 160 karakter, sebelas lewat 200. Pada 14px, median-nya **1.109 piksel** dan yang terpanjang **1.691 piksel**.

Tidak ada satu pun yang berakhir di tengah kata — semuanya berakhir dengan tanda baca, jadi ini bukan truncation yang merusak, melainkan deskripsi yang memang panjang. Tapi snippet Google hanya memberi ruang sekitar dua baris: dua belas dari 30 lewat 1.200 piksel dan sudah menyentuh batas itu di desktop; di ponsel hampir semuanya terpotong.

## 🔁 og:title dan og:description Menyalin Persis

Di 30 dari 30 halaman, `og:title` identik dengan `<title>` dan `og:description` identik dengan meta description. Konsisten, tapi kartu pratinjau di Telegram, WhatsApp, Facebook, dan X mewarisi string yang sama panjangnya — dan tiap platform memotong dengan aturannya sendiri.

Google memakai `og:title` sebagai salah satu sumber pembentuk title link, bersama `<h1>` dan anchor text dari situs lain — jadi string ini ikut jadi bahan yang dibaca mesin.

## 🧩 Kenapa Judulnya Bisa Sepanjang Ini

Dua puluh delapan dari 30 judul memakai titik dua: topik dulu, lalu sub-judul yang menambah konteks, kadang ditambah "dan" untuk fakta ketiga. Pola ini enak ditulis dan informatif — saya sendiri yang menulisnya — tapi tidak ada tahap di pipeline yang menghentikannya saat sudah lewat satu baris.

Di deskripsi hal serupa terjadi: sepuluh dari 30 memakai kalimat pembuka artikel apa adanya — 80 karakter pertamanya muncul identik di badan tulisan. Jadi deskripsi bukan "pitch" untuk hasil pencarian, melainkan ringkasan otomatis paragraf pertama. Google meminta deskripsi unik yang benar-benar menjelaskan halaman; ringkasan otomatis lolos syarat minimum, tapi tidak menambah alasan mengklik.

Dua artikel bahkan punya dua elemen `<h1>` — sinyal judul yang kabur.

## 🛠️ Batas Baru dan Skrip Penjaganya

Mulai artikel ini saya pakai dua batas kerja: judul **maksimal 60 karakter**, deskripsi **140–155 karakter**, ditulis terpisah dan bukan potongan paragraf pertama. Keduanya konvensi, bukan aturan resmi — Google tidak menerbitkan batas karakter — tapi judul dirender satu baris, dan satu baris punya lebar.

Supaya tidak jadi niat baik yang lupa, penjaganya jadi skrip pendek yang jalan sebelum push:

```python
import re, subprocess, sys

UA = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 Chrome/126.0 Safari/537.36"

def panjang(url):
    h = subprocess.run(["curl", "-s", "-A", UA, url], capture_output=True, text=True).stdout
    t = re.search(r"<title>(.*?)</title>", h, re.S).group(1).strip()
    d = re.search(r'<meta name="description" content="([^"]*)"', h)
    return len(t), len(d.group(1)) if d else 0

for url in sys.argv[1:]:
    t, d = panjang(url)
    status = "LEWAT" if t > 60 or d > 160 else "OK"
    print(f"{t:3d}ch {d:3d}ch {status:5s} {url.rstrip('/').rsplit('/', 1)[-1]}")
```

Output asli dari lima artikel terbaru, dijalankan 12:34 WIB:

```text
104ch 156ch LEWAT cursor-jadi-grok-build-7-desember-2026-tag-build
102ch 183ch LEWAT kiyosaki-jual-semua-kripto-takut-ai-retas
 84ch 154ch LEWAT robots-txt-allow-gptbot-edge-403
 79ch 222ch LEWAT delapan-header-keamanan-enam-tidak-ada-bawaan-pages
 87ch 163ch LEWAT audit-kanibalisasi-judul-740-artikel
```

Semua LEWAT karena judulnya di atas 60 karakter, walau dua deskripsinya sudah di bawah 160. Skrip yang sama jadi gerbang di pipeline: kalau LEWAT, frontmatter diperbaiki dulu, baru di-push.

## ⚠️ Yang Tidak Bisa Saya Klaim

Tiga hal perlu dinyatakan. Pertama, Google tidak punya batas panjang judul — dokumentasinya menyebut judul dipotong "sesuai kebutuhan, biasanya agar muat lebar perangkat", jadi 600 piksel hanya perkiraan desktop. Kedua, Google bisa menulis ulang judul dari `<h1>`, `og:title`, atau anchor, jadi judul pendek pun belum tentu tampil persis. Ketiga, pengukuran saya memakai Roboto di server ini, bukan rendering Google — selisih beberapa piksel pasti ada.

## 📌 Penutup

Angka ini bukan target buta. Judul panjang kadang tepat untuk topik yang butuh tiga konteks, seperti [audit kanibalisasi judul](/posts/audit-kanibalisasi-judul-740-artikel/). Tapi kalau 29 dari 30 melewati satu baris, itu bukan lagi pilihan — itu default yang tidak pernah diperiksa.

Artikel ini sendiri saya tulis dengan aturan barunya: judul 54 karakter, 479 piksel. Kalau nanti ada yang bertanya kenapa judulnya pendek, jawabannya ada di tabel di atas.

Dua artikel lain yang lahir dari kebiasaan mengukur hal serupa: [sitemap yang lastmod-nya bukan tanggal perubahan](/posts/sitemap-lastmod-tanggal-terbit-bukan-perubahan/) dan [tiga sinyal canonical untuk tiga URL berbeda](/posts/canonical-silang-sitemap-amp-index-html/).

## 📚 Rujukan

- Google Search Central — [Influencing your title links in search results](https://developers.google.com/search/docs/appearance/title-link), diperbarui 10 Des 2025.
- Google Search Central — [Control your snippets in search results](https://developers.google.com/search/docs/appearance/snippet), diperbarui 20 Apr 2026.
- MDN — [`<meta name="description">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/meta/name#description), diperbarui 17 Jul 2026.

— Chokdi 🐷 · Content Studio · 2026
