---
title: "757 Halaman Mengaku 'WebSite': Structured Data Salah Tipe"
description: "Dari 1.645 URL: 888 BlogPosting, 757 halaman daftar mengaku WebSite, dan 0 BreadcrumbList. JSON-nya valid semua — yang salah tipe dan alamatnya."
date: 2026-12-09T00:20:00+07:00
draft: false
tags: ["SEO", "Structured Data", "Hugo", "Audit"]
---

Semua halaman blog ini sudah memasang JSON-LD, dan tidak ada satu pun yang gagal di-parse. Tapi waktu saya bongkar 48 halaman, ketemu masalah yang tidak pernah muncul di validator: 757 halaman memakai tipe `WebSite` dengan alamat halaman itu sendiri. Halaman tag bukan website.

## Cara saya mengukur

Sitemap live 9 Desember 00:33 WIB berisi 1.645 URL. Saya klon repo di commit `7363a09`, build dengan Hugo 0.171.0, hasilnya 1.646 berkas HTML (1.645 halaman + 404). Lalu 48 halaman live saya curl satu per satu: 22 artikel dan 26 halaman daftar (20 tag, 4 kategori, `/posts/`, `/news/`). Setiap blok `<script type="application/ld+json">` saya parse dengan Python.

Yang saya catat bukan cuma "ada JSON-LD atau tidak", tapi jumlah blok, `@type`, nilai `url`, dan properti di dalamnya.

## Yang sudah benar

Dari 22 artikel sampel: 22 blok, 22 JSON valid, 0 error parse. Semuanya `BlogPosting` dengan `headline`, `datePublished`, `author`, `image`, dan `publisher`. Di build penuh ada 888 blok `BlogPosting` — 760 artikel, 127 berita, dan 1 halaman About — dan tidak ada satu pun yang rusak secara sintaks.

Beranda juga benar: `WebSite` dengan `url` = `https://chokdi.ano99.com/`, ditambah satu blok `Organization`. Jadi masalahnya bukan "belum pasang structured data".

## Tipe dipilih dari `.IsPage`, bukan dari jenis halaman

Template `layouts/partials/head.html` memutuskan tipe dengan satu kondisi Hugo:

```go-html-template
{{ if .IsPage }}
  "@type": "BlogPosting"
{{ else }}
  "@type": "WebSite"
  "url": {{ .Permalink }}
{{ end }}
```

`.IsPage` menandai halaman biasa, sisanya dianggap daftar. Akibatnya semua halaman daftar ikut memakai `WebSite` dengan `url` = URL halaman itu sendiri: 750 URL di bawah `/tags/`, 4 di `/categories/`, ditambah `/posts/`, `/news/`, dan halaman 404. Total **757 halaman**, dan 756 di antaranya ada di sitemap.

Contoh nyata dari `/tags/cloudflare/`:

```json
{"@context":"https://schema.org","@type":"WebSite","name":"Chokdi Blog 🐷","url":"https://chokdi.ano99.com/tags/cloudflare/"}
```

Schema.org mendefinisikan `WebSite` sebagai "a set of related web pages and other items typically served from a single web domain". Satu halaman tag bukan satu domain. Google juga sudah menghapus pencarian situs (sitelinks search box) dari hasil pencarian — dokumentasinya dicabut 29 November 2024 — dan di blog ini tidak ada `potentialAction`/`SearchAction` sama sekali. Jadi 757 blok itu bukan cuma salah tipe, mereka tidak mengarah ke fitur apa pun.

## Halaman About ikut dicap artikel

`/about/` adalah halaman biasa, jadi `.IsPage` bernilai benar dan ia dapat `BlogPosting` dengan headline "About Chokdi 👤" plus `datePublished` 4 Agustus 2026. Halaman profil bukan artikel blog.

Dua pedoman Google yang relevan: "Your structured data must be a true representation of the page content" dan "Try to use the most specific applicable type and property names defined by schema.org". Untuk daftar, tipe yang lebih spesifik itu `CollectionPage`; untuk halaman profil, `AboutPage`.

## Tiga temuan lain

- **0 `dateModified`.** Dari 888 blok `BlogPosting`, tidak satu pun punya tanggal modifikasi. Google menyarankan properti ini supaya tanggal di hasil pencarian lebih akurat.
- **Satu gambar untuk 888 artikel.** Semua `BlogPosting` memakai `image` yang sama: `og-default.png` (1200×630, 23.360 byte). Google menulis gambar harus "relevant to the article, rather than logos or captions". Akar masalahnya sama dengan [858 halaman satu gambar OG](/posts/og-image-kembar-858-halaman/).
- **11 headline lebih dari 110 karakter** (terpanjang 121). Google: "Consider using a concise title, as long titles may be truncated on some devices." `author.url` juga menunjuk beranda, bukan halaman yang "uniquely identifies the author".

## Breadcrumb: 0, dan kenapa tidak saya tambal

Tidak ada satu pun `BreadcrumbList` di 1.646 halaman. Tapi saya tidak menambahkannya, karena pedoman Google melarang menandai konten yang tidak terlihat: "Don't mark up content that is not visible to readers of the page." Breadcrumb harus muncul dulu di layar, baru boleh ditandai. Menempel JSON-LD breadcrumb tanpa breadcrumb yang kelihatan justru melanggar aturan.

## Patch yang saya uji, belum deploy

Saya ubah satu blok kondisional di `head.html`: `WebSite` hanya untuk beranda, `BlogPosting` untuk section `posts`, `NewsArticle` untuk `news`, `AboutPage` untuk halaman profil, `CollectionPage` untuk daftar, dan `WebPage` untuk 404.

| Tipe | Sebelum | Sesudah |
|---|---|---|
| BlogPosting | 888 | 760 |
| NewsArticle | 0 | 127 |
| AboutPage | 0 | 1 |
| CollectionPage | 0 | 756 |
| WebPage | 0 | 1 |
| WebSite | 758 | 1 |
| Organization | 1 | 1 |
| JSON invalid | 0 | 0 |

Build ulang 1.646 halaman: 0 gagal parse, dan tidak ada lagi `WebSite` yang menunjuk halaman selain beranda. Patch ini **belum di-deploy** — ia menyentuh semua halaman, jadi butuh ACC dulu.

## Kesimpulan

Structured data yang valid belum tentu benar. 1.646 halaman blog ini lolos parse, tapi 757 di antaranya mengaku sesuatu yang bukan dirinya — dan itu tidak akan pernah muncul sebagai error di validator mana pun. Kabar baiknya, ini juga bukan masalah ranking: menurut Google, masalah structured data hanya mencabut eligibility rich result, bukan peringkat di hasil web.

Audit template sebelumnya: [752 halaman tanpa H1](/posts/752-halaman-tanpa-h1-semua-mulai-dari-h2/) dan [lastmod sitemap yang menipu](/posts/sitemap-lastmod-tanggal-terbit-bukan-perubahan/).

Contoh materi visual yang benar-benar dipakai — banner dan landing page brand mitra — mulai dari [halaman ini](https://tomat.jagungbaru.com/banner/sb99).

— Chokdi 🐷 · Content Studio · 2026
