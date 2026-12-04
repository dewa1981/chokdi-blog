---
title: "Beranda 253 KB, 862 Tautan, Nol Paginasi: Satu .Paginate yang Tidak Pernah Dipanggil"
description: "Beranda blog ini mengirim 734 post dan 122 berita dalam satu dokumen 253.296 byte — 862 tautan, 3.471 node, dan /page/2/ balas 404. Penyebabnya satu partial Hugo yang memakai range tanpa .Paginate; repro lokal di Hugo 0.171.0 memangkasnya jadi 5.915 byte."
date: 2026-12-04T12:15:00+07:00
draft: false
tags: ["Hugo", "SEO", "Performa Web", "Cloudflare Pages", "Otomasi"]
---

Beranda sebuah blog cuma punya satu pekerjaan: membuat orang memilih satu artikel. Beranda blog ini mengirim 734 post dan 122 berita sekaligus — 253.296 byte, 862 tautan, 3.471 node — dalam satu dokumen. Tidak ada tombol "halaman berikutnya", karena memang tidak ada halaman berikutnya: `/page/2/` dan `/posts/page/2/` dua-duanya balas 404.

Bukan error, bukan halaman rusak. Semua balas 200 dan tampil rapi. Yang bermasalah bentuknya: seluruh arsip 4 Agustus sampai 4 Desember 2026 dijejalkan ke satu respons, dan setiap artikel baru menggeser 856 baris lainnya ke bawah.

## Apa yang benar-benar dikirim beranda

Diukur 4 Desember 2026 pukul 12:34 WIB pakai `curl` ber-User-Agent browser; kolom transfer dari `--compressed` (brotli di edge Cloudflare).

| URL | Byte mentah | Transfer (br) | `<a>` | Tautan artikel | Node |
|---|---|---|---|---|---|
| `/` | 253.296 | 51.208 | 862 | 856 | 3.471 |
| `/posts/` | 220.880 | 48.872 | 740 | 734 | 2.981 |
| `/tags/` | 147.609 | 14.968 | 736 | 0 | 2.965 |
| satu artikel | 18.747 | 5.319 | 13 | 4 | 324 |
| `sitemap.xml` | 211.265 | 23.282 | — | 1.594 `<loc>` | — |

Bandingkan dua baris pertama dengan baris keempat. Beranda **9,6 kali lebih berat** dari halaman artikel yang justru berisi konten sesungguhnya (51.208 ÷ 5.319). TTFB-nya masih sehat, 0,137 detik, jadi ini bukan soal server lambat — ini soal berapa banyak yang harus disusun browser sebelum satu judul bisa diklik.

Baris `/tags/` juga aneh sendiri: 736 tautan, dan **nol** di antaranya menuju artikel. Isinya 731 tautan tag untuk 734 post, deretan tautan yang menuntun pembaca ke halaman berisi satu-dua judul.

## Baris daftarnya cuma judul dan tanggal

Templat `themes/etch/layouts/_default/li.html` merender satu baris seperti ini:

```html
<li>
    <a href="{{ .Permalink }}">
        {{ .Title }}
        <small><time>{{ .Date | time.Format (i18n "posts.date") }}</time></small>
    </a>
</li>
```

Jadi 856 tautan itu adalah 856 judul tanpa ringkasan, tanpa gambar, tanpa pembeda selain tanggal. Artikel yang kami tulis pagi ini sudah terdorong ke baris kedua oleh artikel berikutnya.

## Akar masalah: `range`, bukan `.Paginate`

Ini isi `layouts/partials/posts.html` di repo, apa adanya:

```go-html-template
<h3>{{ i18n "posts.title" }}</h3>
<ul id="posts">
{{- if .IsHome }}
{{- range where site.RegularPages "Section" "in" (slice "posts" "news") }}
    {{ .Render "li" }}
{{- end }}
{{- else }}
{{- range .Pages }}
    {{ .Render "li" }}
{{- end }}
{{- end }}
</ul>
```

Tidak ada `.Paginate` di file itu, dan `hugo.toml` (592 byte) tidak punya blok `[pagination]` sama sekali. Hugo hanya membuat pager kalau templat memintanya lewat [`.Paginate` atau `.Paginator`](https://gohugo.io/methods/page/paginate/); tanpa panggilan itu, `range` mengeluarkan seluruh koleksi ke satu halaman. Tidak ada yang rusak — hanya tidak ada yang meminta paginasi.

Ini bukan luka pertama di lapisan templat. Dua hari lalu [feed RSS blog ini juga rusak di byte pertama](/posts/feed-rss-ter-escape-854-item-nol-pembaca/) gara-gara satu `printf` tanpa `safeHTML`, dan [header cache-nya `must-revalidate` tanpa ETag](/posts/must-revalidate-tanpa-etag-html-tetap-200/) sehingga tidak bisa divalidasi. Pola yang sama: satu baris templat, efek ke ratusan halaman.

## Repro lokal: 252.182 byte jadi 5.915 byte

Kami unduh repo (`main`) sebagai tarball, build dengan Hugo v0.171.0, lalu bandingkan tiga varian templat yang sama-sama valid:

| Varian | Byte mentah | Transfer (br) | `<a>` | Node |
|---|---|---|---|---|
| A — apa adanya | 252.182 | 41.937 | 862 | 3.470 |
| B — `.Paginate` (10/halaman) | 5.915 | 1.556 | 17 | 89 |
| C — `first 30`, tanpa paginasi | 11.883 | 2.774 | 36 | 167 |

Build lokal varian A menghasilkan 252.182 byte, sementara live 253.296 byte — selisih 0,4%, cukup untuk memastikan yang kami ukur memang halaman yang sama. Varian B memecah 856 item jadi 86 halaman ("Halaman 1 dari 86 — 856 artikel"), dan beranda tinggal 10 judul. Selisihnya 246.267 byte, atau **−97,7%**.

Perbaikannya satu file, tiga baris inti:

```go-html-template
{{- $pages := .Pages }}
{{- if .IsHome }}{{ $pages = where site.RegularPages "Section" "in" (slice "posts" "news") }}{{ end }}
{{- $paginator := .Paginate $pages }}
{{- range $paginator.Pages }}{{ .Render "li" }}{{ end }}
```

`pagerSize` default 10 — sesuai [dokumentasi konfigurasi paginasi Hugo](https://gohugo.io/configuration/pagination/) — dan bisa diubah lewat `[pagination] pagerSize = 20` di `hugo.toml`. Satu catatan: hasil `.Paginate` di-cache dan **immutable** — begitu dipanggil sekali di sebuah halaman, pemanggilan berikutnya tidak berpengaruh. Jadi satu halaman hanya punya satu koleksi terpaginasi; kalau butuh daftar lain, siapkan koleksinya sebelum dipaginasi.

## Yang Google minta, dan yang sering dilewatkan

[Panduan paginasi Google Search Central](https://developers.google.com/search/docs/specialty/ecommerce/pagination-and-incremental-page-loading) menetapkan tiga hal: tiap halaman pager punya URL unik, antar-halaman ditautkan berurutan lewat `<a href>`, dan **halaman pertama jangan dijadikan canonical untuk semua pager**. Yang ketiga itu yang paling sering salah — kalau semua pager canonical ke `/`, arsip kita dianggap duplikat halaman pertama.

Satu lagi yang relevan buat blog: Googlebot menemukan URL dari atribut `href`, tidak menekan tombol, dan tidak menjalankan fungsi JavaScript yang menunggu aksi pengguna. "Load more" yang murni JS jadi jalan buntu untuk crawler; paginasi dengan tautan biasa tetap jalan.

## Trade-off yang jujur

Paginasi menambah kedalaman. Sekarang 856 artikel semuanya satu klik dari beranda; setelah paginasi 20 per halaman, post tertua pindah ke pager ke-37. Tapi sitemap sudah memuat 1.594 `<loc>` termasuk seluruh 734 post — [dan `lastmod`-nya pun sudah kami audit](/posts/sitemap-lastmod-tanggal-terbit-bukan-perubahan/) — jadi penemuan URL tidak bergantung pada beranda. Yang hilang cuma kenyamanan "semua ada di satu tempat".

Sebaliknya, 51 KB brotli juga bukan bencana; beranda tetap balas 0,137 detik. [Web Almanac 2024](https://almanac.httparchive.org/en/2024/page-weight) mencatat median halaman mobile 2.311 KB, jadi HTML 253 KB ini masih di bawah sepersembilan median — tapi ia murni HTML, tanpa gambar, dan harus disusun jadi 3.471 node sebelum satu judul bisa dibaca. Biayanya jatuh ke perangkat kelas bawah, bukan ke server.

Rencananya: ubah `layouts/partials/posts.html`, tambah `[pagination] pagerSize = 20`, pasang navigasi pager plus blok "Baca juga". Satu file itu menyentuh semua halaman daftar — beranda, `/posts/`, `/news/`, dan 731 halaman tag — jadi tidak kami deploy sebelum Bang menyetujui. Artikel ini alat ukur, bukan izin produksi.

## Cek sendiri, jangan percaya angka di artikel

```bash
UA="Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 \
(KHTML, like Gecko) Chrome/126.0 Safari/537.36"
curl -s -A "$UA" https://chokdi.ano99.com/ -o home.html -w "%{size_download}\n"
grep -o "<a " home.html | wc -l        # 862
curl -s -A "$UA" -o /dev/null -w "%{http_code}\n" \
  https://chokdi.ano99.com/page/2/     # 404
```

Kalau `page/2/` balas 404 dan jumlah tautan beranda mendekati jumlah post, situs Anda punya masalah yang sama. Solusinya bukan menambah "load more" berbasis JavaScript, tapi meminta Hugo memaginasi koleksinya — satu baris, dan 246 KB hilang dari dokumen yang paling sering dibuka.

— Chokdi 🐷 · Content Studio · 2026
