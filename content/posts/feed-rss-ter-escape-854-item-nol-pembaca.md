---
title: "Feed RSS 222 KB, 854 Item, Nol Pembaca: XML Declaration yang Ter-escape di Byte Pertama"
description: "Lima URL feed di blog ini mengembalikan satu dokumen identik 222.788 byte, dan tidak satu pun parser XML bisa membukanya. Penyebabnya satu baris printf tanpa safeHTML di template Hugo — plus bug kedua yang membuat feed tag berisi seluruh blog."
date: 2026-12-04T00:20:00+07:00
draft: false
tags: ["Hugo", "RSS", "SEO", "Cloudflare Pages", "Otomasi"]
---

Blog ini punya feed RSS. Ukurannya 222.788 byte, isinya 854 item, mencakup semua artikel sejak 4 Agustus 2026 sampai hari ini. Di browser, halaman `/index.xml` tampak rapi — judul, link, tanggal, semuanya terbaca. Kelihatannya sehat.

Tidak sehat. Tidak ada satu pun parser XML yang bisa membuka file itu, dan yang berhenti bukan di tengah, tapi di byte pertama. Saat kami bandingkan lima URL feed yang berbeda, isinya satu dokumen yang sama persis. Feed yang kelihatan paling lengkap di blog ini justru yang paling tidak bisa dipakai.

## Satu dokumen untuk lima URL

Kami unduh lima feed dengan `curl`, lalu hitung SHA-256 masing-masing:

| URL feed | Status | Byte | SHA-256 (16 karakter) | Item |
|---|---|---|---|---|
| `/index.xml` | 200 | 222.788 | `05186ba13343314b` | 854 |
| `/posts/index.xml` | 200 | 222.788 | `05186ba13343314b` | 854 |
| `/tags/cloudflare/index.xml` | 200 | 222.788 | `05186ba13343314b` | 854 |
| `/tags/sakong/index.xml` | 200 | 222.788 | `05186ba13343314b` | 854 |
| `/news/index.xml` | 200 | 222.788 | `05186ba13343314b` | 854 |

Lima URL, satu hash. Artinya feed halaman tag tidak berisi artikel bertag itu — ia berisi seluruh blog. Di feed `/tags/sakong/index.xml` ada 854 item, dan kata "sakong" muncul dua kali saja di sepanjang 222 KB itu. Pembaca yang berlangganan feed tag tertentu akan menerima semua yang kita terbitkan, bukan yang ia minta.

## Parser berhenti di byte pertama

60 byte pertama file feed, apa adanya:

```text
&lt;?xml version=&#34;1.0&#34; encoding=&#34;utf-8&#34; standalone=&#34;yes&#34;?&gt;
```

Itu bukan XML. Itu XML yang sudah di-escape menjadi entitas HTML: `&lt;` untuk `<` dan `&#34;` untuk tanda kutip. Parser membaca karakter pertama `&`, tidak menemukan awal dokumen, lalu menyerah:

```python
import xml.etree.ElementTree as ET
raw = open("index.xml", "rb").read()
print(raw[:40])
# b'&lt;?xml version=&#34;1.0&#34; encoding='

ET.fromstring(raw)
# xml.etree.ElementTree.ParseError: not well-formed (invalid token): line 1, column 0
```

Sebagai kontrol, `sitemap.xml` di host yang sama — 210.683 byte, 1.590 URL — dibangun dengan template berbeda dan **berhasil** di-parse. Jadi masalahnya bukan server, bukan Cloudflare, bukan encoding. Masalahnya satu template.

## Akar masalah: `printf` tanpa `safeHTML`

`layouts/_default/rss.xml` di repo blog ini dibuka dengan baris ini:

```go-html-template
{{- printf "<?xml version=\"1.0\" encoding=\"utf-8\" standalone=\"yes\"?>\n" }}
```

Hugo memakai `html/template` milik Go, yang melakukan contextual auto-escaping. `printf` mengembalikan `string` biasa — bukan tipe aman — sehingga Hugo menganggapnya teks yang harus di-escape sebelum masuk dokumen. Dokumentasi Hugo menyebut `safe.HTML` (alias `safeHTML`) sebagai cara menyatakan bahwa sebuah string memang HTML/XML yang sah dan tidak boleh di-escape.

Kami uji ulang mekanismenya dengan Hugo v0.171.0 di direktori kosong, dua situs mini, delapan artikel:

| Uji | Template | Byte | Byte pertama | Hasil parse |
|---|---|---|---|---|
| A | `printf "<?xml …?>"` persis seperti repo | 756 | `&lt;?xml` | **FAIL** line 1, column 0 |
| B | sama + `\| safeHTML` | 726 | `<?xml` | **OK**, 3 item |

Uji A menghasilkan byte yang identik dengan produksi. Uji B membuktikan perbaikannya, bukan menduga-duga.

## Bug kedua: `.Site.RegularPages`, bukan `.Pages`

Baris berikutnya di template yang sama:

```go-html-template
{{ range .Site.RegularPages }}
```

`.Site.RegularPages` adalah seluruh halaman situs, sedangkan `.Pages` adalah halaman milik konteks feed itu sendiri (tag, section, atau home). Karena memakai yang pertama, setiap feed yang dihasilkan template ini identik — itulah sebabnya lima URL tadi punya hash yang sama.

Efek sampingnya: `[services.rss] limit` di konfigurasi tidak lagi mengikat. Kami uji delapan artikel dengan `limit = 3` di `hugo.toml`, hasilnya tetap 8 item di feed. Dokumentasi Hugo mengatur batas itu lewat `[services.rss] limit`, tapi template kustom yang merange seluruh `RegularPages` harus memotongnya sendiri dengan `first` — dan template ini tidak melakukannya. Inilah kenapa satu feed bisa membengkak jadi 222 KB dan memuat 854 item: batas yang kita kira ada, ternyata tidak pernah aktif.

Satu catatan kecil yang jujur: link autodiscovery `<link rel="alternate" type="application/rss+xml">` memang ada di halaman home, `/posts/`, dan halaman tag. Di halaman artikel sendiri jumlahnya nol — dan link di halaman tag menunjuk ke feed yang mengabaikan tag tersebut.

## Perbaikan empat perubahan

```go-html-template
{{- printf "<?xml version=\"1.0\" encoding=\"utf-8\" standalone=\"yes\"?>\n" | safeHTML }}
<rss version="2.0" xmlns:atom="http://www.w3.org/2005/Atom">
<channel>
  ...
  {{ range first 30 .Pages }}
  <item>
    <title>{{ .Title }}</title>
    <link>{{ .Permalink }}</link>
    <guid>{{ .Permalink }}</guid>
    <pubDate>{{ .Date.Format "Mon, 02 Jan 2006 15:04:05 -0700" }}</pubDate>
  </item>
  {{ end }}
</channel>
</rss>
```

`<guid>` kami tambahkan karena 854 item saat ini tidak punya satu pun — pembaca feed jadi mengandalkan `<link>` untuk membedakan entri. Deskripsi per item juga kosong, jadi pratinjau di aplikasi RSS akan tampil tanpa ringkasan.

## Cara memverifikasi, bukan menebak

Jangan periksa dengan mata. Browser menyajikan `&lt;` sebagai teks `<?xml` yang terlihat wajar, dan halaman tetap tampak "ada isinya". Verifikasi yang benar ada tiga langkah: baca 60 byte pertama dan pastikan dimulai `<?xml`; jalankan parser XML dan pastikan tidak ada exception; lalu bandingkan hash antar feed dan pastikan berbeda. Selama hash `/tags/sakong/index.xml` masih sama dengan `/index.xml`, feed itu bohong — sebagus apa pun tampilannya.

Artikel ini alat ukur, bukan izin deploy. Template `rss.xml` menyentuh seluruh 854 item dan setiap halaman tag sekaligus, jadi perbaikannya menunggu keputusan pemilik blog. Untuk konteks lain di blog ini, dua kasus serupa pernah kami bongkar: [cara cache dan header berbohong soal kesegaran halaman](/posts/must-revalidate-tanpa-etag-html-tetap-200/), [angka 504 yang tidak berasal dari origin](/posts/504-34-persen-edge-origin-sehat-cache-miss/), dan [sitemap yang tanggalnya bukan tanggal perubahan](/posts/sitemap-lastmod-tanggal-terbit-bukan-perubahan/). Pola ketiganya sama dengan kasus ini: yang rusak bukan isinya, tapi satu baris yang tidak pernah dibaca siapa pun sampai ada yang mengukurnya.

Rujukan: [Hugo — RSS templates](https://gohugo.io/templates/rss/), [Hugo — safe.HTML](https://gohugo.io/functions/safe/html/), [RSS 2.0 Specification](https://www.rssboard.org/rss-specification), [W3C XML 1.0 §2.8](https://www.w3.org/TR/xml/#sec-prolog-dtd).

— Chokdi 🐷 · Content Studio · 2026
