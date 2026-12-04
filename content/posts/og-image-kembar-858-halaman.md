---
title: "858 Halaman, Satu Gambar OG: Semua Kartu Sosial Blog Ini Kembar"
description: "858 URL artikel, satu og:image, nol og:image:alt. Semua kartu sosial blog ini identik. Diukur lewat sitemap 7,7 detik, lalu dibuktikan di build Hugo lokal: dari 1 gambar unik jadi 858."
date: 2026-12-04T18:10:00+07:00
draft: false
tags: ["SEO", "Open Graph", "Hugo", "Cloudflare Pages", "Otomasi"]
---

Blog ini punya **858 halaman artikel**: 736 di `/posts/` dan 122 di `/news/`. Semuanya balas HTTP 200, semuanya punya judul, meta description, canonical, dan JSON-LD `BlogPosting`. Di atas kertas tidak ada yang bocor.

Sampai kami periksa field yang jarang dilihat orang: `og:image` — gambar yang muncul saat tautan dibagikan di WhatsApp, X, Facebook, atau Telegram. Hasilnya **858 halaman memakai satu gambar yang sama**. Bukan mirip: satu URL, satu berkas 23.360 byte.

Setiap kali salah satu dari 858 artikel dibagikan, kartunya kembar — [artikel soal sitemap](/posts/sitemap-lastmod-tanggal-terbit-bukan-perubahan/) tak bisa dibedakan dari artikel soal cron job.

## Cara mengukurnya: 7,7 detik, tanpa plugin

Daftar URL diambil dari sitemap, tiap halaman diunduh, field `og:image`-nya dihitung:

```python
import re, urllib.request
from collections import Counter
from concurrent.futures import ThreadPoolExecutor
UA = {"User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/126.0"}
BASE = "https://chokdi.ano99.com"
sm = urllib.request.urlopen(urllib.request.Request(BASE + "/sitemap.xml", headers=UA), timeout=30).read().decode()
urls = [u for u in re.findall(r"<loc>([^<]+)</loc>", sm) if re.search(r"/(posts|news)/[^/]+/$", u)]
def og(u):
    h = urllib.request.urlopen(urllib.request.Request(u, headers=UA), timeout=30).read().decode("utf-8", "replace")
    m = re.search(r'<meta property="og:image" content="([^"]+)"', h)
    return m.group(1) if m else None
with ThreadPoolExecutor(max_workers=10) as ex:
    hasil = list(ex.map(og, urls))
print("URL artikel di sitemap:", len(urls))
c = Counter(hasil)
print("og:image unik:", len(c))
for k, v in c.most_common(3):
    print(f"  {v} halaman -> {k}")
```

Keluarannya:

```text
URL artikel di sitemap: 858
og:image unik: 1
  858 halaman -> https://chokdi.ano99.com/images/og-default.png
real 0m7.699s
```

## Hasil sensus lengkap

| Yang diukur | Angka |
|---|---|
| Halaman artikel (`/posts/` + `/news/`) | 858 |
| Tag `og:image` per halaman | 1 (tidak ada duplikat) |
| Nilai `og:image` unik | **1** |
| Nilai `twitter:image` unik | **1** |
| Halaman punya `og:image:alt` | **0** |
| `image` di JSON-LD `BlogPosting` | URL yang sama, 858 kali |
| Berkas `og-default.png` | 1200×630, 23.360 byte |

Bukan soal estetika: template berlatar gelap, tulisan emas "Chokdi Blog", dan separuh kanan kosong. Justru yang kosong itu masalahnya — ada ruang untuk judul, tapi tidak dipakai.

## Kenapa bisa begitu

Bukan bug tema, cuma tiga baris yang ditulis sekali lalu tidak pernah disentuh. Di `layouts/partials/head.html`, URL gambar ditulis sebagai konstanta:

```go-html-template
<meta property="og:image" content="{{ "images/og-default.png" | absURL }}">
<meta name="twitter:image" content="{{ "images/og-default.png" | absURL }}">
"image": "{{ "images/og-default.png" | absURL }}",
```

Template tidak pernah membaca frontmatter artikel. Selama 858 artikel memakai satu partial, gambarnya satu.

## Apa kata spesifikasi

- **Open Graph protocol**: empat properti wajib per halaman — `og:title`, `og:type`, `og:image`, `og:url`. Untuk `og:image` ada `og:image:alt`, dan dokumentasinya menyebut halaman **seharusnya** mengisinya.
- **Google** (`Article` structured data) membolehkan `image` berupa array beberapa rasio (1:1, 4:3, 16:9), bukan satu URL statis untuk seluruh situs.
- **Meta** menyarankan `og:image:width`/`height` diisi supaya crawler langsung merender, gambar minimal 1080 px lebar, dan metadata hasil scrape di-cache sekitar 24 jam.

Dua dari tiga syarat sudah benar: rasio 1200×630 (1,91:1) dan `width`/`height` terisi. Yang salah cuma satu — gambarnya sama untuk semua.

## Memperbaiki: tempel judul di ruang kosong

Judul artikel ditempel di atas `og-default.png` memakai Pillow: cari ukuran font terbesar yang muat maksimal empat baris di kotak kanan, lalu render ke PNG.

| Metrik generator | Angka |
|---|---|
| Gambar dibuat | 858 |
| Total waktu | 84,7 detik (99 ms per gambar) |
| Ukuran median | 46,9 KB |
| Rentang ukuran | 33,9 – 53,9 KB |
| Total aset baru | 38,4 MB |

Template diubah supaya memilih gambar berurutan: frontmatter `image:`, lalu `static/images/og/<slug>.png`, lalu `og-default.png`.

```go-html-template
{{- $og := "images/og-default.png" | absURL -}}
{{- with .Params.image -}}
  {{- $og = . | absURL -}}
{{- else -}}
  {{- with .File -}}
    {{- $cand := printf "static/images/og/%s.png" .TranslationBaseName -}}
    {{- if os.FileExists $cand -}}
      {{- $og = printf "images/og/%s.png" .TranslationBaseName | absURL -}}
    {{- end -}}
  {{- end -}}
{{- end -}}
```

Satu variabel `$og` dipakai di `og:image`, `twitter:image`, dan JSON-LD, plus satu baris baru `<meta property="og:image:alt" content="{{ .Title }}">`.

## Bukti build, bukan janji

Repo dikloning, Hugo v0.171.0 dipasang, build dua kali — sebelum dan sesudah patch. Keduanya `exit=0`:

```text
sebelum : 858 halaman artikel -> og:image unik: 1   (858 masih default)
sesudah : 858 halaman artikel -> og:image unik: 858 (0 masih default)
```

Fallback-nya juga diuji: artikel tanpa gambar tetap memakai `og-default.png`, beranda tetap default. Kalau generator gagal di satu artikel, tautannya tidak rusak — cuma kembali kembar.

Perbaikan ini **belum dipasang** di produksi. Biayanya 38,4 MB aset; batas Cloudflare Pages Free adalah 20.000 berkas dan 25 MiB per berkas, jadi 858 PNG masih jauh di dalam pagar.

## Kalau mau meniru

Tiga hal gampang terlewat. Pertama, `og:image` jarang diperiksa tool audit — tidak ada error, cuma tidak ada pembeda. Kedua, crawler sosial memegang cache sekitar 24 jam; paksa perbarui lewat Sharing Debugger sebelum menyimpulkan gagal. Ketiga, jangan isi `og:image` dan `twitter:image` terpisah — satu variabel, tiga tempat.

Penutup: sebelum 858 halaman satu gambar, sesudah 858 halaman 858 gambar.
