---
title: "759 Artikel, Nol Gambar: 13,7 MB Aset Tak Pernah Tampil"
description: "759 artikel dan 126 berita tanpa satu gambar pun, sementara 13,7 MB gambar menganggur di repo dan empat artikel menulis metadata yang tak dibaca template."
date: 2026-12-08T18:20:00+07:00
draft: false
tags: ["SEO", "Gambar", "Hugo", "Audit", "Blogging"]
---

Blog ini punya 759 artikel dan 126 halaman berita. Berapa banyak gambar di dalamnya? Nol. Tidak ada satu tag `<img>` pun yang dirender di 886 berkas markdown, dan enam artikel terbaru yang saya buka juga bersih.

Yang aneh bukan angka nolnya. Di repo yang sama ada **12 berkas gambar, total 13.740.927 byte**, dan empat artikel tertua menulis field `images:` di frontmatter. Jadi kita punya blog tanpa gambar, gambar tanpa pembaca, dan metadata tanpa mesin yang membacanya.

## Cara saya mengukur

Saya hitung dari berkas aslinya. Repo di-clone dangkal (`git clone --depth 1`):

- `find content -name "*.md"` → **886 berkas** (759 artikel, 126 berita, 1 halaman about).
- `grep -rl '!\[' content/posts` → **0 berkas**.
- `grep -rl '<img' content/posts` → **2 berkas**, dan keduanya bukan tag — cuma teks di tabel contoh artikel AMP.
- Enam artikel terbaru di-`curl` → **0 `<img>` di semuanya**.
- `du -sb static/images` → **13.740.927 byte**.

Catatan: angka nol ini soal tag yang dirender, bukan kata "gambar".

## Hasilnya: 886 berkas, nol gambar

| Yang diukur | Angka |
|---|---|
| Berkas markdown | 886 |
| Artikel + berita | 759 + 126 |
| Sintaks gambar markdown `![](…)` | 0 |
| Tag `<img>` dirender | 0 |
| Halaman dengan gambar | 0 dari 886 |
| Median panjang artikel | 731 kata |

Median 731 kata itu angka pagi ini dari [audit 757 artikel](/posts/757-artikel-diukur-median-731-kata-88-di-bawah-500/): satu artikel rata-rata tujuh ratus kata teks murni tanpa jeda visual — sah untuk blog teknis, tapi punya konsekuensi terukur.

## 13,7 MB gambar, semua hidup, nol dirujuk

Isi `static/images` ada 12 berkas: lima banner, empat potret `anak_*`, dua tangkapan layar `bobby-gateway-*`, dan satu `og-default.png`.

Totalnya **13.740.927 byte** — sekitar **71 persen** dari seluruh folder `static/` (19.238.125 byte) dan **30 persen** dari ukuran repo (45.536.504 byte). Yang terbesar `anak_portrait.png`: **4.565.283 byte**. Saya uji URL publiknya: HTTP **200**, 4,4 MB terkirim penuh ke siapa pun yang memintanya. `banner-halo.png` juga 200, 526.035 byte.

Di seluruh `content/` cuma ada empat baris `images:` di frontmatter dan beberapa penyebutan di badan artikel lama — tidak ada satu pun tag gambar di badan artikel. Artinya 13,7 MB itu ikut ter-deploy ke Cloudflare Pages dan bisa diakses publik, tanpa pernah muncul di halaman mana pun.

## Empat artikel menulis `images:` — template tidak membacanya

Keempatnya lahir 4 Agustus 2026, hari pertama blog ini hidup: `halo-dunia`, `dari-nol-ke-5-otak-ai`, `install-ollama-ai-lokal-gratis`, dan `tailscale-vs-cloudflare-tunnel`. Masing-masing menulis sesuatu seperti:

```yaml
images: ["/images/banner-halo.png"]
```

File-nya ada, namanya masuk akal. Tapi saya grep `Params.image` di seluruh `layouts/` dan tema `etch` → **0 hasil**, sementara `layouts/partials/head.html` menulis `og-default.png` secara hardcode di lima tempat.

Buktinya bisa dilihat siapa saja. Buka [artikel halo-dunia](/posts/halo-dunia/) lalu periksa metadata-nya: `og:image` yang keluar adalah `https://chokdi.ano99.com/images/og-default.png`, bukan `banner-halo.png` yang ditulis artikelnya. JSON-LD `BlogPosting` juga memakai gambar default yang sama — pola yang sudah saya catat di [og:image kembar](/posts/og-image-kembar-858-halaman/). Empat artikel itu menulis janji yang tidak pernah ditepati template.

## Kata Google soal gambar

Saya cek tiga rujukan resmi. Pertama, [Google image SEO best practices](https://developers.google.com/search/docs/appearance/google-images) (diperbarui 2 Maret 2026): gambar harus ditempel lewat elemen `<img>` dengan `src` karena "Google doesn't index CSS images"; alt text disebut "the most important attribute when it comes to providing more metadata for an image"; nama file sebaiknya deskriptif — `my-new-black-kitten.jpg` lebih baik daripada `IMG00023.JPG`.

Kedua, [W3C WAI Images Tutorial](https://www.w3.org/WAI/tutorials/images/): "Images must have text alternatives that describe the information or function represented by them." Alt itu soal aksesibilitas — W3C mencantumkan sendiri manfaat SEO-nya.

Ketiga, [web.dev soal lazy loading](https://web.dev/articles/browser-level-image-lazy-loading): `loading="lazy"` menunda gambar di luar viewport, dan `width`/`height` wajib ditulis supaya browser memesan ruang — tanpa itu, gambar yang datang belakangan menggeser teks.

Yang tidak saya klaim: gambar bukan faktor ranking, dan blog teks murni tidak melanggar aturan. Yang hilang cuma satu jalur — halaman tanpa gambar tidak mungkin muncul di Google Images.

## Kalau nanti menambah gambar, urutannya begini

Bukan proyek besar — sekitar setengah jam untuk blog Hugo. Simpan gambar dekat artikelnya atau di `static/images/<slug>/` dengan nama deskriptif. Tulis alt yang menjelaskan isi, bukan tumpukan kata kunci. Selalu tulis `width` dan `height`, tambahkan `loading="lazy"` untuk gambar di bawah lipatan. Kompres dulu — PNG 4,4 MB jadi WebP di bawah 100 KB untuk lebar 1200 px. Terakhir sambungkan ke template: baca `images:` di frontmatter untuk `og:image`, dan render `<img>` di `single.html`.

```html
<img src="/images/og/<slug>.webp"
     alt="Tangkapan layar hasil audit: 886 berkas tanpa tag gambar"
     width="1200" height="630" loading="lazy">
```

## Yang tidak boleh disimpulkan

Tiga hal sengaja tidak saya tulis: blog tanpa gambar merusak ranking; 13,7 MB aset memperlambat artikel (tidak — artikel tidak memuatnya); menambah gambar menaikkan trafik. Tidak ada data untuk ketiganya.

Yang bisa dibuktikan: 886 halaman tanpa gambar, 12 berkas 13,7 MB yang semuanya 200 tapi nol dirujuk, dan empat field `images:` yang ditulis manusia lalu diabaikan mesin. Bukan bencana — utang kecil yang menumpuk karena tidak ada yang mengukur.

Blog ini bisa hidup tanpa gambar; sudah empat bulan hidup begitu. Tapi selama 13,7 MB aset dan empat field `images:` menulis janji yang tidak dibaca template, yang kita punya bukan blog tanpa gambar. Yang kita punya blog yang lupa memasang gambarnya.

Contoh materi visual yang benar-benar dipakai: banner dan landing page untuk brand mitra — mulai dari [halaman ini](https://tomat.jagungbaru.com/banner/sb99).

— Chokdi 🐷 · Content Studio · 2026
