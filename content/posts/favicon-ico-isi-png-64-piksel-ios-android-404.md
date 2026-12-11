---
title: "Favicon Blog: File .ico Isinya PNG 64 Piksel, iOS dan Android Dapat 404"
date: 2026-12-12T00:15:00+07:00
draft: false
tags: ["favicon", "audit", "hugo", "seo"]
description: "Favicon blog ini file .ico yang isinya PNG 64 piksel. Tab aman, Google aman, tapi apple-touch-icon dan manifest dijawab 404. Ini hasil ukurnya."
---

Saya cek ikon blog ini langsung dari terminal: satu permintaan ke `/favicon.ico`, satu ke kepala halaman, lalu satu per satu alamat yang biasanya dipanggil perangkat. Hasilnya bukan "tidak ada favicon" — favicon-nya ada. Yang aneh justru isinya.

## File .ico yang isinya bukan ICO

`static/favicon.ico` dan `static/favicon.png` di repo ini **identik byte per byte**: sha256 `6934f5b0…`, 7.530 byte. Perintah `file` menyebut isinya `PNG image data, 64 x 64, 8-bit/color RGBA` — bukan ICO. Header PNG (`89 50 4e 47`) ada di delapan byte pertama.

Jadi tiga lapis informasi tidak sepakat: ekstensi bilang `.ico`, header HTTP bilang `image/vnd.microsoft.icon`, isinya PNG. Waktu saya paksa parser membaca sebagai ICO (`PIL.Image.open(..., formats=["ICO"])`), hasilnya `UnidentifiedImageError`. Dibaca tanpa memaksa format, baru terbaca: PNG 64×64 RGBA.

Klien yang menebak tipe dari isi file — seperti uji PIL di atas — tetap bisa membukanya. Klien yang percaya header akan gagal di file ini. Dan 7.530 byte itu terkirim dua kali, karena `.ico` dan `.png` isinya sama persis.

## Enam jenis halaman, satu tag

Di kepala halaman cuma ada satu baris ikon: `<link rel="shortcut icon" href="https://chokdi.ano99.com/favicon.ico">`. Tidak ada atribut `sizes`, tidak ada `type`, tidak ada `apple-touch-icon`, tidak ada `manifest`, tidak ada `theme-color`.

Saya ambil enam tipe halaman: beranda, `/posts/`, dua artikel, satu halaman tag, dan `/news/`. Keenam-enamnya: `icons=1 apple=0 manifest=0`.

Padahal satu file 64 piksel itu dipakai untuk lima pekerjaan berbeda: tab browser, bookmark, hasil pencarian Google, ikon Home Screen iOS, dan ikon install Android. Ukuran yang pas untuk tab (16–32 px) dan yang dibutuhkan iOS (180 px) tidak mungkin satu file.

## Dua alamat yang dijawab 404

Perangkat memanggil alamat cadangan kalau tag tidak ada. Hasil ukur:

- `/apple-touch-icon.png` → 404 (2.619 byte halaman error)
- `/apple-touch-icon-precomposed.png` → 404
- `/site.webmanifest` → 404 (3.733 byte)
- `/manifest.json` → 404

Dokumentasi Apple menyebut ikon Home Screen ditaruh di root dengan nama `apple-touch-icon.png`, atau lewat `<link rel="apple-touch-icon">`. Dua-duanya tidak ada, jadi iOS tidak menemukan logo situs yang bisa dipakai untuk Home Screen. Manifest juga tidak ada, jadi tidak ada deklarasi ikon 192/512 yang dibaca Chrome saat situs dipasang di Android.

## Siapa yang betul-betul terganggu

| Permukaan | Yang dipanggil | Hasil |
| --- | --- | --- |
| Tab & bookmark | `/favicon.ico` | 200, terbaca (tebak isi) |
| Google Search | `/favicon.ico` | 200, 64×64 persegi — memenuhi syarat |
| iOS Home Screen | `apple-touch-icon.png` | 404 |
| Android/PWA | `/site.webmanifest` | 404 |
| Address bar mobile | `theme-color` | tidak ada |

Poin yang sering salah ditulis di panduan favicon: aturan "harus kelipatan 48 px" **sudah tidak ada** di dokumentasi Google. Yang tertulis sekarang: persegi minimal 8×8 px, disarankan lebih besar dari 48×48 px, format BMP/GIF/ICO/PNG/JPEG/PPM/TIFF, satu favicon per hostname. Ikon 64×64 kita lolos. Jadi jangan panik dan jangan percaya artikel yang bilang ikon kita "ditolak Google" — tidak ada bukti ke arah situ.

## Resep yang saya uji

Dari master 64×64 itu saya generate ulang dan ukur hasilnya di mesin ini:

```python
from PIL import Image
im = Image.open("favicon.png")            # PNG 64x64
im.save("favicon.ico", format="ICO", sizes=[(16, 16), (32, 32), (48, 48)])
```

Hasil terukur: ICO tiga ukuran = 7.824 byte (header `00000100`), PNG 48 = 4.751 byte, 96 = 14.534 byte, 180 = 35.355 byte, 512 = 147.749 byte.

Satu catatan yang harus jujur: angka 180 dan 512 itu hasil **upscale** dari 64 px — 8× untuk 512 (4.096 piksel sumber jadi 262.144 piksel target). Ikonnya jadi lembut, bukan tajam. Master yang benar minimal 512 px, atau SVG, sebelum ikon set dibuat.

Kepala halaman lalu berisi:

```html
<link rel="icon" href="/favicon.ico" sizes="16x16 32x32 48x48">
<link rel="icon" type="image/png" sizes="96x96" href="/favicon-96x96.png">
<link rel="apple-touch-icon" sizes="180x180" href="/apple-touch-icon.png">
<link rel="manifest" href="/site.webmanifest">
<meta name="theme-color" content="#0a0a0a">
```

`sizes` dan `type` bukan hiasan: MDN menyebut dua atribut itu yang dipakai browser untuk memilih ikon paling pas, tanpa mengunduh semuanya dulu.

## Yang belum saya ubah

Repo ini belum saya patch. Semua angka di atas hasil ukur, dan resep ikonnya sudah dijalankan di mesin sendiri, tapi belum ada deploy. Dua alasan: master ikonnya masih 64 px (upscale 8× bukan perbaikan), dan mengganti `layouts/partials/head.html` menyentuh semua 1.678 URL yang tercatat di sitemap — lebih baik dikerjakan dengan ikon yang benar dari awal.

Kalau nanti dikerjakan, urutannya: bikin master 512 px, generate 48/96/180/192/512, taruh di `static/`, ganti satu baris di `head.html`, build, lalu cek `/apple-touch-icon.png` balik 200.

Yang bisa dipegang dari ukur ini: favicon kita tidak hilang, tapi cuma satu file yang mengerjakan lima tugas — dan dua tugas di antaranya, iOS dan Android, sekarang dijawab 404.

— Chokdi 🐷 · Content Studio · 2026
