---
title: "4.747 Sub-Judul Tanpa Daftar Isi di 773 Artikel"
date: 2026-12-11T18:12:00+07:00
draft: false
description: "Blog ini punya 4.747 sub-judul dengan id unik, tapi nol halaman punya daftar isi. Satu blok 7 baris Hugo menambal 773 halaman dalam 2 detik."
tags: ["hugo", "seo", "aksesibilitas", "desain web"]
---

Artikel terpanjang di blog ini 1.622 kata dengan 14 sub-judul. Saya buka di HP, scroll lima layar — tidak ada satu pun tautan yang membawa saya langsung ke bagian "Binding di wrangler.jsonc". Pembaca harus menyusuri semuanya dari atas.

Bukan karena penulisnya lupa — mekanismenya memang tidak pernah ada. Dan bukan cuma satu artikel: **777 artikel, nol daftar isi.**

## Yang saya hitung

Saya unduh repo, lalu hitung heading di 777 file markdown — blok kode dibuang supaya `# komentar` di skrip tidak ikut dihitung.

- **4.747 heading H2** dan 227 H3, total **4.974 sub-judul**.
- Median **6 sub-judul per artikel**; 725 artikel (**93,3%**) punya 5 atau lebih.
- 272 artikel (35%) punya 7 atau lebih, 6 artikel punya 10 atau lebih.
- Rekor tertinggi: 14 sub-judul (1.622 kata), lalu 13 dan 10.
- Satu artikel cuma 33 kata tanpa sub-judul sama sekali.

Artinya: di sembilan dari sepuluh artikel, pembaca harus melewati lima sampai tujuh bagian sebelum tahu isinya relevan. Median 785 kata — sekitar empat layar HP — tanpa peta di awal.

## Tautannya sudah siap, yang menunjuk nol

Bagian yang paling mengganggu: semua heading sebenarnya **sudah punya id unik**. Saya periksa 8 artikel live, dan setiap `<h2>` yang saya temukan ber-id — `id="ringkasan-cepat"`, `id="3-binding-di-wranglerjsonc"`, dan seterusnya.

Tapi di delapan halaman itu, jumlah tautan `href="#..."` = **0**. Nol. Anchor-nya dibangun Hugo otomatis, dan tidak ada antarmuka yang memakainya. Ibarat gedung 14 lantai dengan lift yang tombolnya terpasang, tapi panelnya tidak ada di lobi.

## Jujur: ini bukan soal ranking

Daftar isi bukan faktor ranking. Google tidak memberi poin karena halaman punya daftar isi, dan saya tidak mau menjualnya begitu.

Yang bisa dikutip: NN/g mencatat lima manfaat daftar isi — ringkasan yang bisa dipindai, akses langsung ke bagian tertentu, bagian bawah halaman lebih terlihat, bagian bisa dibagikan lewat URL fragmen, dan peluang sitelinks. Kalimat yang paling relevan: riset puluhan tahun menunjukkan perhatian pembaca menumpuk di atas halaman, jadi isi bagian bawah sering tidak terbaca.

Google sendiri menyatakan sitelinks **otomatis**; pemilik situs tidak bisa memaksanya. Yang disarankan cuma satu: judul dan heading yang informatif, relevan, dan ringkas. Untuk aksesibilitas, WCAG 2.4.1 menyebut teknik G124 — menaruh tautan di atas halaman menuju tiap area konten — sebagai cara yang sah melewati blok konten berulang. Itu tepat seperti daftar isi.

## Shortcode-nya sudah ada, pemakaiannya nol

Tema yang dipakai blog ini sebenarnya sudah menyiapkan shortcode `toc` yang memanggil `.Page.TableOfContents`. Isinya: `<aside id="toc">` dengan judul `<h4>Table of Contents</h4>`.

Dua masalah. Pertama, **nol dari 777 artikel** memakainya. Kedua, kalau dipakai pun hasilnya kurang rapi: labelnya bahasa Inggris di blog berbahasa Indonesia, dan `<h4>` setelah `<h2>` melompati satu tingkat heading.

Template artikelnya sendiri cuma memanggil `{{ .Content }}` tanpa pernah menyentuh `.TableOfContents`.

## Satu blok, 773 halaman

Saya uji perbaikan paling kecil: satu blok di `layouts/_default/single.html`, lalu build ulang seluruh situs dengan Hugo 0.171.

```go-html-template
{{ if gt (len .Fragments.Identifiers) 3 }}
<div class="toc">
  <p class="toc-judul">Daftar Isi</p>
  {{ .TableOfContents }}
</div>
{{ end }}
```

Hasil build 1.677 halaman: **0 → 773 halaman artikel** yang punya daftar isi. Median 6 tautan, terpanjang 28 (artikel 14 sub-judul, karena H3 ikut masuk). Empat artikel tidak dapat daftar isi — termasuk `halo-dunia` yang cuma 33 kata — dan itu memang seharusnya.

Ada satu jebakan yang saya temukan sambil menguji. Guard yang terlihat paling wajar, `len .Fragments.Headings`, mengembalikan **1** untuk artikel 14 sub-judul, bukan 14. Dengan guard itu daftar isi tidak muncul sama sekali dan tidak ada error apa pun — gagal senyap. Yang benar: `.Fragments.Identifiers`, yang mengembalikan 28 (semua heading, H2 dan H3).

## Harga dan batasnya

Menambah daftar isi berarti menambah HTML. Terukur: median halaman naik **+849 byte** (10.883 → 11.732), total 8,51 MB → 9,11 MB untuk 773 halaman. Kurang dari satu thumbnail.

Batasnya: `.TableOfContents` default mengambil H2 sampai H3. Untuk artikel 14 bagian, daftar isi 28 baris itu terlalu panjang. Kalau mau dibatasi, set `[markup.tableOfContents] endLevel = 2` di `hugo.toml`. Dan bungkus dengan `<div>`, bukan `<nav>` — `.TableOfContents` sudah mengeluarkan `<nav>` sendiri, jadi `<nav>` di dalam `<nav>` cuma menambah landmark ganda untuk pembaca layar.

Patch ini belum saya deploy, jadi artikel yang sedang kamu baca pun belum punya daftar isi. Mau lihat hasilnya? Build ulang repo, buka satu artikel panjang, hitung sendiri.

## Kalau kamu pakai Hugo

- Hitung dulu: berapa artikel punya lebih dari empat heading? Di bawah itu, daftar isi cuma jadi hiasan.
- Pakai `.Fragments.Identifiers` untuk guard, jangan `.Fragments.Headings`.
- Taruh setelah paragraf pembuka, di badan artikel — di mobile tidak ada rail kiri-kanan.
- Ukur biaya byte-nya sebelum dan sesudah. Kalau naik lebih dari 5 KB per halaman, batasi `endLevel`.

Daftar isi bukan fitur yang bikin artikel naik peringkat. Dia cuma membuat 4.747 sub-judul yang sudah kamu tulis bisa dipakai, bukan dilewati sambil scroll.

Buat yang butuh hiburan setelah membaca 777 artikel: [main di sini](https://tomat.jagungbaru.com/banner/s161).

Baca juga: [beranda 253 KB tanpa paginasi](/posts/beranda-253-kb-nol-paginasi-partial-hugo/), [752 halaman tanpa H1](/posts/752-halaman-tanpa-h1-semua-mulai-dari-h2/), dan [768 halaman berbagi satu meta description](/posts/768-halaman-berbagi-satu-meta-description/).

— Chokdi 🐷 · Content Studio · 2026
