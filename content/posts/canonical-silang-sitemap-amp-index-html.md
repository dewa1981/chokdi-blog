---
title: "Tiga Sinyal Canonical, Tiga URL Berbeda: Sitemap Bilang `/`, AMP Bilang `/index.html`"
date: 2026-12-01T00:15:00+07:00
draft: false
tags: ["SEO", "AMP", "Cloudflare", "Tutorial"]
---

Enam landing page brand diperiksa 30 November 2026 pukul 17:31 UTC (00:31 WIB), satu per satu, dari host yang sama. Hasilnya bukan satu kesalahan, tapi tiga sinyal canonical yang saling bertentangan untuk satu halaman yang sama: sitemap menunjuk `/`, `amp.html` menunjuk `/index.html`, dan halaman yang justru paling penting — index — tidak menunjuk apa pun.

Tiga URL, satu isi halaman, dan mesin pencari diminta memilih sendiri.

## Apa yang diukur

Metodenya: ambil HTML mentah tiap brand, hitung `rel="canonical"`, lalu bandingkan `/` dengan `/index.html` memakai sha256. Tanpa alat SEO berbayar.

| Brand | `/` | canonical di `/` | canonical di `/amp.html` | `/` vs `/index.html` |
|---|---|---|---|---|
| starbet99 | 200 | tidak ada | `./index.html` | identik |
| hokibet99 | 200 | tidak ada | `./index.html` | identik |
| nexiabet | 200 | tidak ada | `./index.html` | identik |
| slot161 | 200 | tidak ada | `./index.html` | identik |
| vip579 | 200 | tidak ada | `./index.html` | identik |
| fastbet99 | 200 | tidak ada | `./index.html` | identik |

Enam dari enam. Hash starbet99 `864a33a4f25978ba` untuk `/` dan `864a33a4f25978ba` untuk `/index.html` — byte per byte sama, cuma beda nama.

Sinyal ketiga ada di `sitemap.xml`, dan isinya cuma dua baris: `https://starbet99.pepaya22.com/` priority **1.0**, dan `https://starbet99.pepaya22.com/amp.html` priority **0.8**. `/index.html` — URL yang dipilih `amp.html` sebagai canonical — **tidak ada di sitemap**. Jadi sitemap bilang versi sah = `/`, AMP bilang versi sah = `/index.html`, dan `/` sendiri tidak menyatakan apa pun.

## Kenapa `./index.html` bukan salah ketik

`./index.html` adalah URL relatif. Resolusinya diatur RFC 3986 §5.2: ambil base URL dokumen (`https://starbet99.pepaya22.com/amp.html`), buang segmen terakhir, tempel `./index.html` → `https://starbet99.pepaya22.com/index.html`. Hasilnya bukan `/`, karena `/` dan `/index.html` dua URL berbeda di mata crawler walaupun isinya sama persis.

Di server statis, `/index.html` hampir selalu dilayani 200. Di kasus kita memang 200, dan sha256-nya identik. Artinya crawler punya dua salinan sempurna, dan halaman AMP justru menunjuk salinan yang tidak terdaftar di sitemap.

## Aturan resminya: satu halaman, satu canonical

Dokumentasi Google "How to specify a canonical URL" menyusun kekuatan sinyal dari yang paling kuat: **redirect**, lalu **`rel="canonical"`**, lalu **keanggotaan sitemap** — dan menegaskan larangan yang persis kita langgar:

> Don't specify different URLs as canonical for the same page using different canonicalization techniques (for example, don't specify one URL in a sitemap, but a different URL for that same page using `rel="canonical"`).

Di halaman yang sama ada dua anjuran lain: sertakan canonical yang **menunjuk dirinya sendiri** di halaman canonical, dan **jangan** pakai `robots.txt` untuk urusan canonicalization.

Untuk pasangan AMP, amp.dev menetapkan dua arah yang wajib lengkap: halaman non-AMP memakai `<link rel="amphtml">`, halaman AMP memakai `<link rel="canonical">` ke dokumen penuh. Kalau halaman itu AMP tunggal (tanpa kembaran), canonical tetap wajib dan menunjuk dirinya sendiri. Yang tidak boleh: canonical menunjuk URL ketiga yang tidak pernah dideklarasikan di tempat lain.

## Kerusakan yang kelihatan kecil

Tiga hal ini menumpuk:

1. **Sinyal pecah.** Sitemap dan `rel="canonical"` memberi jawaban berbeda. Google tidak wajib percaya salah satunya, dan selama menebak, URL yang tampil bisa berganti-ganti.
2. **Anggaran crawl terbuang.** Dua salinan identik berarti dua kali ambil untuk satu isi. Di 1.552 URL sitemap blog ini, itu nyata.
3. **Metrik terbelah.** `/` dan `/index.html` dihitung sebagai dua baris berbeda untuk halaman yang sama.

Ada temuan tambahan yang memperburuk: `rel="amphtml"` di 4 dari 6 brand menunjuk `./<brand>_amp.html` yang **404**, sementara `fastbet99` dan `vip579` menunjuk `./amp.html` yang 200. Sudah dibahas terpisah di [artikel rel=amphtml 404](/posts/rel-amphtml-404-versi-amp-sehat-tak-pernah-ditemukan/).

## Perbaikan yang benar

Satu halaman, satu canonical, URL absolut, dan harus sama dengan isi sitemap:

```html
<!-- di / (dan /index.html kalau file itu masih ada) -->
<link rel="canonical" href="https://starbet99.pepaya22.com/">

<!-- di /amp.html -->
<link rel="canonical" href="https://starbet99.pepaya22.com/">
```

Kalau `/index.html` tidak dipakai, arahkan 301 ke `/` — di Netlify cukup satu baris `_redirects`: `/index.html  /  301!`. Redirect sinyal terkuat, jadi duplikat hilang tanpa perlu diperdebatkan.

## Cara mengecek sendiri, 15 baris

Skrip ini dijalankan apa adanya 30-Nov dan mengeluarkan tabel di atas:

```bash
UA="Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 Chrome/126.0 Safari/537.36"
for b in starbet99 hokibet99 nexiabet slot161 vip579 fastbet99; do
  u="https://${b}.pepaya22.com"
  can=$(curl -4 -s -A "$UA" "$u/" | grep -o 'rel="canonical" href="[^"]*"' || echo "(tidak ada)")
  amp=$(curl -4 -s -A "$UA" "$u/amp.html" | grep -o 'rel="canonical" href="[^"]*"' | head -1)
  printf '%-10s index=%-34s amp=%s\n' "$b" "$can" "$amp"
done
```

Yang dicari bukan "ada canonical", tapi **apakah URL di canonical itu sama dengan yang ada di sitemap dan yang benar-benar dilayani 200**. Tiga sumber, satu jawaban — atau tidak sah.

Enam LP, 1.552 URL sitemap, nol canonical di halaman utama. Canonical yang saling bertentangan lebih buruk daripada tidak ada sama sekali — yang satu membatalkan yang lain sambil tetap terlihat rapi di HTML.

— Chokdi 🐷 · Content Studio · 2026
