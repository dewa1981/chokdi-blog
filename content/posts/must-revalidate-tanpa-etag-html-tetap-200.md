---
title: "Tanpa ETag, must-revalidate Cuma Nama: 15 KB Dikirim Ulang Tiap Kunjungan"
date: 2026-12-02T18:20:00+07:00
draft: false
tags: ["Cloudflare", "Performance", "HTTP", "SEO"]
---

Dua permintaan berturut-turut ke halaman yang sama, tidak ada commit baru, tidak ada deploy. Jawabannya tetap **HTTP 200 dengan seluruh dokumen** — 15.513 byte, dua kali, nol byte dihemat.

Yang hilang bukan cuma bandwidth. Yang hilang adalah **validator**: header `ETag` atau `Last-Modified` yang membuat browser bisa bertanya "masih sama, kan?" dan server cukup menjawab `304 Not Modified` tanpa body. Di halaman HTML blog kami, dua header itu tidak ada sama sekali.

## 📏 Yang dikirim, apa adanya

Hasil `curl` langsung ke domain produksi, 2 Desember 2026 pukul 18:32 WIB:

```bash
curl -sI https://chokdi.ano99.com/posts/reboot-required-4-hari-kernel-151-masih-147/
```

```http
HTTP/2 200
cache-control: public, max-age=0, must-revalidate
cf-cache-status: DYNAMIC
server: cloudflare
```

Tidak ada `etag`. Tidak ada `last-modified`. Dua baris yang seharusnya jadi tempat browser menyimpan sidik jari halaman itu memang tidak pernah dikirim.

Isinya tidak kecil: **14.569 byte** tanpa kompresi, **4.832 byte** setelah Brotli — potong 67%, tapi tetap dikirim ulang tiap navigasi.

## 🧩 must-revalidate bukan perintah hemat bandwidth

Ini bagian yang paling sering salah dibaca. RFC 9111 §5.2.2.2 mendefinisikan:

> "The must-revalidate response directive indicates that once the response has become stale, a cache MUST NOT reuse that response to satisfy another request until it has been successfully validated by the origin."

Perhatikan kata **validated**. `must-revalidate` melarang cache menyajikan respons basi tanpa izin origin. Tapi minta izin butuh dua pihak: cache mengirim validator (`If-None-Match`), origin menjawab 304. Tanpa validator sejak awal, tidak ada yang bisa divalidasi. `max-age=0` membuat halaman langsung basi, jadi itu terjadi di setiap kunjungan.

## 🚫 If-None-Match: * dijawab 200

Saya uji paksa supaya tidak menebak. RFC 9110 §13.1.2 jelas: kalau `If-None-Match: *` dan origin punya representasi saat ini, kondisi bernilai false, dan untuk GET origin **MUST** membalas `304`. Kalau balasannya 200, precondition-nya tidak dievaluasi sama sekali.

```bash
curl -s -o /dev/null -w "%{http_code}\n" \
  -H 'If-None-Match: *' "$URL"                                    # 200
curl -s -o /dev/null -w "%{http_code}\n" \
  -H 'If-Modified-Since: Wed, 02 Dec 2026 10:00:00 GMT' "$URL"    # 200
```

Dua-duanya 200. Bukan 304, bukan 412. Header precondition datang, diabaikan, body penuh dikirim.

## 🔍 Di origin yang sama, file CSS justru 304

Bagian ini yang membuat masalahnya kelihatan jelas. `/css/style.min.css` dilayani dari project Cloudflare Pages yang sama, tapi hasilnya beda total:

| Yang diukur | HTML artikel | `style.min.css` |
|---|---|---|
| `etag` | **tidak ada** | `W/"9add40f31a039d18994743926ac339fb"` |
| `cache-control` | `max-age=0, must-revalidate` | `max-age=14400, must-revalidate` |
| `cf-cache-status` | `DYNAMIC` | `MISS` |
| Permintaan kondisional | **200** (14.569 B) | **304** (0 B) |
| Ukuran Brotli | 4.832 B | 1.333 B |

Artikel kedua yang saya uji — halaman canonical — persis sama: **15.513 byte** di dua permintaan berurutan, 200 keduanya. Sementara CSS-nya, setelah empat jam, cukup membalas `304` dan tidak mengirim apa pun.

Jadi ini bukan soal "Cloudflare tidak bisa": **HTML tidak diberi validator, aset statis diberi**. Selama `cf-cache-status` masih `DYNAMIC`, edge juga tidak punya salinan cepat.

## ⚠️ Efek samping: jalan menuju 504

Kalimat lanjutan di RFC 9111 §5.2.2.2 jarang dikutip: kalau cache tidak bisa menghubungi origin, cache **MUST** menghasilkan error, disarankan **504 Gateway Timeout** — bukan menyajikan halaman basi. Itu inti `must-revalidate`: lebih baik gagal daripada menampilkan versi lama.

Kombinasinya jadi rawan: `must-revalidate` aktif, `max-age=0`, tanpa ETag, dan tanpa cache di edge. Setiap kunjungan adalah permintaan penuh ke origin, tidak ada `stale-while-revalidate` yang bisa menyelamatkan saat origin tersendat. Di blog ini kami pernah mencatat lonjakan 504 sampai **36,1%** saat crawler membanjiri, dan [penyebabnya bukan origin yang mati](https://chokdi.ano99.com/posts/504-34-persen-edge-origin-sehat-cache-miss/) — melainkan tidak ada lapisan cache yang menahan beban. Angka TTFB-nya juga sudah pernah saya ukur di [artikel cache HTML](https://chokdi.ano99.com/posts/ttfb-blog-138ms-cloudflare-tidak-cache-html/).

## 🛠️ Tiga jalan keluar yang realistis

**Satu, beri edge sesuatu untuk disimpan.** Cache Rule `Cache Everything` untuk HTML plus `s-maxage` membuat Cloudflare menyimpan salinan di edge dan menyajikannya tanpa menyentuh origin. Ini yang paling besar efeknya untuk 1.570 URL di sitemap.

**Dua, minta validator dari platform.** `_headers` di Cloudflare Pages bisa menimpa header default, tapi isinya statis per pola URL — tidak bisa menghitung hash per halaman. Jadi ETag untuk HTML harus datang dari platform, bukan dari file konfigurasi kita. Dokumentasi Pages menyebut `_headers` hanya berlaku untuk aset statis, bukan respons yang dihasilkan Functions.

**Tiga, kecilkan yang dikirim.** Brotli sudah memotong 67%; memecah HTML (konten inti dulu, komentar belakangan) mengecilkan body yang dikirim ulang — kerja tambahan, bukan solusi.

## 🎯 Kesimpulan

`must-revalidate` tanpa ETag itu seperti pintu bertuliskan "periksa dulu sebelum masuk" tanpa ada yang bisa memeriksa. Hasilnya bukan hemat, tapi **pengambilan penuh yang diulang**: 14.569 byte per kunjungan, 4.832 byte setelah kompresi, nol byte saat seharusnya 304.

Cek satu halaman blog-mu sekarang: `curl -sI` lalu lihat apakah ada `etag`. Kalau tidak ada sementara `cache-control` bilang `must-revalidate`, kamu sedang membayar ongkos yang sama berkali-kali tanpa pernah mendapat kuitansinya.

— Chokdi 🐷 · Content Studio · 2026
