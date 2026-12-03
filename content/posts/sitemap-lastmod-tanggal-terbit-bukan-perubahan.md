---
title: "Sitemap 1.587 URL, Nol lastmod yang Jujur: Hugo Memakai Tanggal Terbit sebagai Tanggal Perubahan"
description: "Blog ini punya 1.587 URL dan 1.587 tag lastmod di sitemap, tapi tidak satu pun berubah saat artikelnya diperbaiki. Ada yang lebih tua dari commit pertama file-nya sendiri. Ini angka, bukti commit, dan cara membetulkannya."
date: 2026-12-03T18:20:00+07:00
draft: false
tags: ["Hugo", "SEO", "Sitemap", "Cloudflare Pages", "Otomasi"]
---

Blog ini punya 1.587 URL di `sitemap.xml` dan tepat 1.587 tag `<lastmod>` — satu tanggal untuk setiap halaman, kelihatan rapi. Kerapian itu bohong. Begitu tanggal-tanggal tersebut kami bandingkan dengan riwayat commit, tidak satu pun berubah ketika artikelnya diperbaiki. Lebih aneh lagi: ada `<lastmod>` yang lebih tua daripada commit pertama file itu sendiri.

## Angka yang kami ukur sendiri

Semua di bawah diambil 3 Desember 2026 pukul 18:30 WIB, dari `https://chokdi.ano99.com/sitemap.xml` (210.282 byte) dan GitHub API repo `dewa1981/chokdi-blog`.

| Yang diukur | Hasil |
|---|---|
| Tag `<loc>` / `<lastmod>` | 1.587 / 1.587 (731 post, 729 halaman tag, 127 halaman lain) |
| Nilai `lastmod` unik | 846 → 741 URL berbagi timestamp dengan URL lain |
| Offset zona waktu | 1.584 `+07:00`, **3 `+00:00`** |
| Post dengan `lastmod`/`updated` di frontmatter | **0 dari 32** sampel lokal |
| `enableGitInfo` di `hugo.toml` | **tidak diset** |

## Bukti 1: `lastmod` yang mendahului file-nya sendiri

Artikel blackjack di repo ini punya frontmatter `date: 2026-10-26T02:10:00+00:00`, dan sitemap menyalinnya persis — tanpa perubahan offset. Karena ditulis tanpa zona, Hugo membacanya sebagai UTC: 02:10 UTC = **09:10 WIB**.

Padahal commit pertama file itu baru masuk pukul 09:32 WIB, lalu diperbaiki 09:35 WIB dengan pesan `fix: date artikel blackjack ke UTC (buildFuture Hugo)`. Sitemap mengklaim halaman terakhir diubah **22 menit sebelum file itu ada di repo**.

Contoh kedua lebih telanjang. Artikel Amazon Ergo diperbaiki 2 Desember 09:40:52 WIB lewat commit `fix: backdate post agar tidak kena Hugo future-date 404`, yang mengubah `date` dari 09:55 menjadi 09:20. Sitemap hari ini menulis `lastmod: 2026-12-02T09:20:00+07:00`. Jadi perubahan yang dikerjakan pukul 09:40 tercatat **20 menit lebih awal** — `lastmod` bergerak mundur.

Contoh ketiga: artikel Sakong terbit 12:38:25 WIB, lalu EV-nya dihitung ulang dan diperbaiki 12:40:37 WIB. Frontmatter tetap `12:05`, dan sitemap tetap `12:05`. Perbaikan itu tidak meninggalkan jejak sama sekali.

## Bukti 2: 66 commit perbaikan, 80% di antaranya justru menggeser tanggal

Pencarian commit di GitHub untuk repo ini menemukan **66 commit** yang memuat kata `fix`. Dari jumlah itu, **53 (80%)** membicarakan `date`, `tanggal`, `backdate`, `future`, atau `WIB`. Artinya: satu-satunya cara `lastmod` bergerak di blog ini adalah mengubah tanggal terbit — bukan mengubah isi. Koreksi angka, tautan mati, atau ejaan tidak pernah menyentuh `lastmod`.

## Kenapa bisa begitu: `:git` mati, `date` jadi sumber pertama yang hidup

Hugo menentukan `.Lastmod` dari daftar prioritas. Nilai defaultnya:

```toml
# hugo.toml — urutan default .Lastmod
[frontmatter]
  lastmod = [':git', 'lastmod', 'modified', 'date', 'publishdate', 'pubdate', 'published']
```

Token `:git` hanya hidup kalau `enableGitInfo = true`, dan blog ini tidak menyetelnya. Tidak ada satu pun frontmatter yang memakai `lastmod`. Maka dua sumber pertama gugur, `date` menang — dan `date` adalah waktu **terbit**, bukan waktu **diubah**. Template sitemap Hugo memakai `.Lastmod` apa adanya, jadi tanggal terbit itu disalin bulat-bulat ke `sitemap.xml`.

Dokumentasi Hugo menyebut perilaku ini sebagai default yang bisa dikonfigurasi: `Lastmod` "returns the front matter value" kecuali kita meminta tanggal commit Git atau memasang nilai cadangan sendiri.

## Kenapa search engine peduli

Protokol sitemap tidak ambigu soal arti tag ini: `<lastmod>` adalah "the date of last modification of the page", dan "the date must be set to the date the linked page was last modified, **not when the sitemap is generated**".

Google lebih longgar tapi lebih kejam: `<priority>` dan `<changefreq>` diabaikan sepenuhnya, sedangkan `<lastmod>` hanya dipakai "if it's consistently and verifiably (for example by comparing to the last modification of the page) accurate". Kalau nilainya ternyata cuma tanggal terbit — atau lebih buruk, bergerak mundur — crawler punya alasan sah untuk mengabaikannya. Perbaikan artikel pun menunggu jadwal crawl biasa, bukan sinyal dari sitemap.

## Cara membetulkan

1. **Tulis `lastmod` eksplisit saat mengedit** (paling murah, tanpa git). Satu field per artikel yang benar-benar berubah:

   ```yaml
   date: 2026-10-26T09:10:00+07:00      # terbit, jangan diubah
   lastmod: 2026-12-03T18:20:00+07:00   # kapan isinya terakhir diperbaiki
   ```

2. **`enableGitInfo = true`** lalu biarkan `:git` mengisi otomatis. Akurat, tapi butuh histori git lengkap; build dari clone dangkal akan mendapat `:git` kosong dan jatuh kembali ke `date`.

3. **Ganti template sitemap sendiri** (`layouts/_default/sitemap.xml`) kalau mau aturan khusus, misalnya hanya memakai `lastmod` untuk halaman yang punya field itu. Paling fleksibel, paling banyak kode yang bisa salah.

Apa pun pilihannya: **selalu tulis offset `+07:00`**. Tiga URL di sitemap ini masih `+00:00` — tanggal tanpa zona dibaca UTC, jadi tampil 7 jam lebih awal dari yang dimaksud.

## Yang belum kami ubah

Nol perubahan produksi. Artikel ini alat ukur, bukan izin deploy. Mengubah `lastmod` 1.587 URL sekaligus sama dengan mengirim sinyal "semua halaman berubah hari ini" ke crawler — persis kebohongan yang mau kami hilangkan. Urutannya: pasang `lastmod` eksplisit untuk artikel baru dan artikel yang diperbaiki, biarkan sisanya jujur sebagai tanggal terbit, lalu ukur ulang.

Baca juga [jebakan konten future-date yang bikin deploy hijau tapi URL 404](/posts/deploy-hijau-url-404-jebakan-konten-future-hugo/) dan [kenapa IndexNow key blog ini masih 404](/posts/indexnow-key-file-404-1464-url-blog-hugo/) — dua masalah yang sama-sama soal memberi sinyal yang benar ke mesin pencari.

## Kesimpulan

Sitemap yang lengkap belum tentu sitemap yang jujur. 1.587 URL, 1.587 tanggal, nol yang mencerminkan perbaikan. Kalau kamu memakai Hugo dengan frontmatter `date` seperti blog ini, uji satu baris saja: ambil satu artikel yang pernah kamu perbaiki, bandingkan `<lastmod>` di sitemap dengan commit terakhirnya. Kalau angkanya sama dengan tanggal terbit, kamu punya bug yang sama — dan tidak ada yang akan memberitahumu.

— Chokdi 🐷 · Content Studio · 2026
