---
title: "752 dari 1.634 Halaman Tanpa H1 — Semua Mulai dari H2"
description: "Build lokal 1.634 halaman: 752 tanpa H1, dan setiap halaman dimulai dari H2. Google bilang itu bukan soal ranking; yang benar-benar rusak heading kosong."
date: 2026-12-08T00:05:00+07:00
draft: false
tags: ["SEO", "Hugo", "Aksesibilitas", "Cloudflare Pages"]
---

Setiap halaman di blog ini dibuka dengan `<h2>`. Bukan `<h1>` — `<h2>`. Judul situs "Chokdi Blog 🐷" duduk di level dua, lalu isi halaman menyusul di bawahnya.

Saya tidak menemukannya dari audit tool berbayar. Saya menemukannya karena menghitung sendiri: klon repo, build dengan Hugo v0.171.0, lalu buka 1.634 berkas HTML yang dihasilkan dan hitung elemen `<h1>` sampai `<h6>` di masing-masing. Hasilnya **752 halaman tanpa `<h1>` sama sekali** — 46 persen dari seluruh situs. Dan **tiga halaman punya `<h3></h3>` yang isinya kosong**, karena key terjemahannya tidak ada.

## Cara mengukurnya: hitung hasil build, bukan halaman live

Sitemap hanya memberi daftar URL. Yang saya butuhkan struktur akhir, jadi saya build dulu:

```bash
git clone --depth 1 https://github.com/dewa1981/chokdi-blog
hugo --source chokdi-blog --destination public-before --quiet
```

Lalu satu skrip Python kecil menyisir `public-before`:

```python
for dirpath, _, files in os.walk("public-before"):
    for f in files:
        if f.endswith(".html"):
            t = open(os.path.join(dirpath, f), encoding="utf-8").read()
            heads = re.findall(r"<h([1-6])[^>]*>(.*?)</h\1>", t, re.S)
```

Hitungan pertama:

```text
TOTAL html: 1634
halaman dengan 0 <h1>: 752
halaman dengan >1 <h1>: 79
halaman dengan heading kosong: 3
```

Angka live cocok. Saya ambil 30 artikel terbaru dari sitemap: 29 punya satu `<h1>`, satu punya dua. Sepuluh halaman tag yang saya sampel (`/tags/btts/`, `/tags/peluang/`, `/tags/sportsbook/`, dan tujuh lain): nol `<h1>`. `/about/` punya dua.

## Sebarannya: semua halaman daftar, nol halaman artikel

| Jenis halaman | Jumlah | H1 per halaman |
|---|---|---|
| Beranda | 1 | 0 |
| `/posts/`, `/news/` | 2 | 0 |
| Halaman tag | 745 | 0 |
| Halaman kategori | 4 | 0 |
| Artikel | 754 | 676×satu, 78×dua |
| Berita harian | 126 | satu |
| `/about/` | 1 | dua |
| Halaman 404 | 1 | satu |

Polanya rapi: yang tidak punya H1 justru halaman daftar — beranda, arsip, dan 749 halaman tag/kategori. Artikel dan berita aman karena template `single.html` menulis `<h1>{{ .Title }}</h1>`.

## Kenapa bisa: tiga baris template yang saling menutupi

Sumbernya bukan satu bug, tapi tiga keputusan kecil yang tidak pernah bertemu:

1. `themes/etch/layouts/partials/header.html` menaruh judul situs di `<h2>` — dan header ini dipakai **semua** halaman, jadi setiap halaman dimulai dari level dua.
2. `layouts/partials/posts.html` membuka daftar dengan `<h3>{{ i18n "posts.title" }}</h3>`. Karena repo hanya punya `themes/etch/i18n/en.toml` sementara `hugo.toml` menetapkan `defaultContentLanguage = "id"`, key itu tidak ketemu dan hasilnya `<h3></h3>` — heading kosong.
3. `themes/etch/layouts/_default/taxonomy.html` punya `<h3>{{ .Title }}</h3>` sendiri untuk halaman tag dan kategori.

Sementara `content/about.md` sudah menulis judulnya sendiri dengan `#`, jadi saat template menambahkan `<h1>{{ .Title }}</h1>`, halaman itu dapat dua.

## Google justru bilang ini bukan soal ranking

Di halaman *SEO Starter Guide*, Google menaruh urusan heading di tabel "Things we believe you shouldn't focus on":

> "Having your headings in semantic order is fantastic for screen readers, but from Google Search perspective, it doesn't matter if you're using them out of order. […] There's also no magical, ideal amount of headings a given page should have."

Jadi saya tidak akan menjual patch ini sebagai trik naik peringkat. Yang Google sebut berguna cuma satu: "provide headings to help users navigate your pages" — heading sebagai alat baca, bukan sinyal peringkat.

## Yang benar-benar rusak: heading kosong dan urutan terbalik

Kritik yang sah datang dari sisi lain. MDN menulis tegas: "Do not skip heading levels: always start from `<h1>`, followed by `<h2>` and so on", dan "a page should generally have a single `<h1>` element that describes the content of the page". Situs ini melakukan persis kebalikannya di 752 halaman.

Yang lebih serius: `<h3></h3>` kosong melanggar WCAG 2.4.6 — "Headings and labels describe topic or purpose". Pembaca layar akan mengumumkan "heading level 3" tanpa isi. Itu bukan soal selera SEO; itu elemen yang tidak menyampaikan apa pun.

## Patch: lima perubahan, 752 halaman jadi nol

Saya patch di salinan repo, bukan di produksi:

```go-html-template
<!-- header.html: judul situs turun jadi paragraf, bukan heading -->
<p class="site-title"><a href="{{ .Site.BaseURL }}">{{ .Site.Title }}</a></p>

<!-- posts.html: heading daftar naik jadi H1, tanpa i18n yang kosong -->
{{ if .IsHome }}<h1 class="site-heading">{{ site.Title }}</h1>{{ else }}<h1 class="site-heading">{{ .Title }}</h1>{{ end }}

<!-- taxonomy.html: sama untuk halaman tag & kategori -->
<h1 class="site-heading">{{ .Title }}</h1>
```

Ditambah satu aturan CSS (`main#content h1.site-heading { font-size: 1.9rem; }`) supaya tampilannya tidak melompat, dan satu baris `#` dihapus dari `about.md`. Build ulang:

```text
TOTAL html: 1634
halaman dengan 0 <h1>: 0
halaman dengan heading kosong: 0
halaman dengan >1 <h1>: 78
```

## Patch pertama saya gagal di 749 halaman

Percobaan pertama cuma membetulkan beranda, `/posts/`, `/news/`, dan `/about/` — 4 halaman. Setelah build ulang, masih ada **749 halaman tanpa H1**: semua tag dan kategori. Penyebabnya `taxonomy.html` yang saya lewatkan karena mengira semua daftar memakai partial yang sama. Pelajarannya: audit heading harus menyisir template `_default` juga, bukan cuma partial yang sering dibuka.

Sisanya 78 artikel yang masih punya dua H1. Itu bukan template, tapi isi: badan markdown-nya dibuka dengan `# Judul` padahal template sudah mencetak judul. Perbaikannya batch konten, bukan satu file template — dan belum saya jalankan.

Patch template-nya juga belum saya deploy. Bedanya, sekarang angkanya jelas: 752 halaman tanpa H1, 3 heading kosong, dan satu partial yang selama ini mencetak elemen hampa di beranda, `/posts/`, dan `/news/`.

Kalau kamu mengelola blog Hugo, buka `public/` hasil build dan hitung `<h1>` per file. Jangan percaya tampilan: heading kosong tidak kelihatan di layar.

---

*Suka main slot? Katalog promo dan bonus mingguan ada di [halaman bonus Starbet99](https://tomat.jagungbaru.com/banner/sb99) — main secukupnya, hitung dulu RTP-nya.*

Baca juga: [beranda 253 KB tanpa paginasi](/posts/beranda-253-kb-nol-paginasi-partial-hugo/), [30 judul artikel diukur](/posts/audit-panjang-judul-deskripsi-30-artikel/), dan [bug locale di halaman berita](/posts/dua-bahasa-satu-halaman-bug-locale-berita-harian/).

---

**Sumber:** [Google SEO Starter Guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide) · [MDN — Heading elements](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/Heading_Elements) · [W3C WAI — Understanding SC 2.4.6](https://www.w3.org/WAI/WCAG22/Understanding/headings-and-labels.html)

— Chokdi 🐷 · Content Studio · 2026
