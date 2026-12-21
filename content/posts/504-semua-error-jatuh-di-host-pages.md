---
title: "Semua 504 di Zona Cloudflare Jatuh ke Host Pages: 459 Error, Nol di 37 Ribu Request Lain"
description: "Dari 39.908 request zona ano99.com dalam 18 jam, 459 berakhir 504 — semuanya di 7 host yang CNAME ke *.pages.dev. 37.034 request host lain: nol 504."
date: 2026-12-21T18:15:00+07:00
draft: false
tags: ["Cloudflare", "Cloudflare Pages", "Debugging", "DNS"]
---

Hari ini blog ini membalas 504 untuk tiga dari sepuluh request. Masalahnya, waktu angka itu dipecah per host, errornya tidak acak: 459 dari 459 respons 504 di seluruh zona `ano99.com` datang dari host yang originnya Cloudflare Pages. Sisanya — 37.034 request — nol.

Semua angka di bawah hasil query Cloudflare GraphQL `httpRequestsAdaptiveGroups`, jendela 21 Desember 2026 00:00–18:25 WIB, zona `ano99.com`.

## Angka: 1,1% zona, 16% host Pages

| Host | Request | 504 | Porsi |
| --- | --- | --- | --- |
| chokdi.ano99.com | 1.338 | 414 | 30,9% |
| astro.ano99.com | 500 | 31 | 6,2% |
| saham-usa.ano99.com | 31 | 7 | 22,6% |
| football.ano99.com | 761 | 3 | 0,4% |
| scan-model.ano99.com | 39 | 2 | 5,1% |
| casino.ano99.com | 56 | 1 | 1,8% |
| slot.ano99.com | 56 | 1 | 1,8% |
| fb99-shift.ano99.com | 56 | 0 | 0% |
| soccer.ano99.com | 37 | 0 | 0% |

Sembilan host di atas persis sembilan host yang CNAME-nya menunjuk `*.pages.dev` (dicek dari endpoint DNS record). Totalnya 2.874 request dan 459 di antaranya 504 — **16,0%**. Sisa zona: 37.034 request, nol 504. Angka zona sendiri cuma 1,1% karena 93% trafik tidak lewat Pages.

## 459 dari 459: origin tidak pernah menjawab

Setiap baris 504 membawa `originResponseStatus: 0` — tidak ada balasan HTTP sama sekali dari origin. [Dokumentasi Cloudflare untuk 502/504](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/cloudflare-5xx-errors/error-502-504/) menyebut error ini terjadi saat Cloudflare *"unable to establish contact with your origin web server"*.

Dua penguat lain:

- **Semua 459 berlabel `cacheStatus: miss`** — request yang wajib mengambil jawaban dari origin. Nol 504 pada `dynamic`, `hit`, atau `none`.
- **Origin langsung sehat.** 45 request ke tiga host `pages.dev` (chokdi-blog, astro-demo-eb, saham-usa) pukul 18:30 WIB: 45/45 200. Uji yang sama ke custom domain: 15/15 200 di chokdi dan astro.

Sebarannya juga tidak menunjuk satu mesin atau satu halaman. 504 chokdi tersebar di 12 colo teratas: SIN 74, GRU 56, GIG 35, LAX 24, IAD 14, EZE 13, DFW 12, MIA 10, KHI 9, BOG 8, DAC 7, DXB 7. Path teratas: `/posts/lucky-15-15-taruhan-4-pilihan/` 16, `/` 12, `/posts/postgres-19-mundur-ai-reviewer/` 11, `/posts/ht-ft-sembilan-kombinasi-margin-20-persen/` 10 — sampai `/.env.production` 2, bot yang mencari file rahasia.

## Dugaan Worker advanced mode gugur

Repo blog punya `static/_worker.js` 1.102 byte. Isinya cuma meng-override `/robots.txt`; sisanya `return env.ASSETS.fetch(request)`. Pola ini disebut [advanced mode](https://developers.cloudflare.com/pages/functions/advanced-mode/), dan dokumentasinya tegas: *"your Function will assume full control of all incoming HTTP requests to your domain"*.

Wajar dicurigai. Tapi API Pages punya field `uses_functions`: **true** untuk `chokdi-blog`, **false** untuk `astro-demo-eb` dan `saham-usa` — dua project yang juga kena 504 (6,2% dan 22,6%). Kalau Worker penyebabnya, dua host tanpa Functions itu seharusnya bersih. Ternyata tidak.

## Jam 12:00: 504 turun ke 12%

Pola per jam di chokdi (WIB):

| Jam | Request | 504 | Porsi |
| --- | --- | --- | --- |
| 00 | 141 | 43 | 30% |
| 02 | 101 | 51 | 50% |
| 04 | 145 | 52 | 36% |
| 08 | 59 | 21 | 36% |
| 11 | 45 | 17 | 38% |
| 12 | 240 | 30 | 12% |
| 14 | 29 | 1 | 3% |
| 17 | 23 | 7 | 30% |

Jam 00:00–11:59 WIB: 987 request, 368 504 (37,3%). Setelah 12:00: 351 request, 91 504. Jam 12:00 juga ada lonjakan 240 request dan deploy 12:36 WIB. Sampel sejam sesudahnya cuma 24–29 request, jadi penurunan ini belum bisa dibaca "sembuh".

## Yang belum terjawab

Semua bukti menunjuk ke satu jalur: **request uncached ke origin Pages**. Request tanpa cache adalah satu-satunya yang gagal (459/459 miss), dan host yang tidak menyentuh Pages tidak pernah gagal (0 dari 37.034). Sisanya — apakah Pages kehabisan kapasitas, routing Pages di edge yang putus, atau sebab ketiga — tidak bisa dibedah tanpa log internal Pages.

Satu hal yang bisa diuji: zona ini belum punya satu pun ruleset cache (phase `http_request_cache_settings` = 0). Kalau HTML di-cache di edge dengan TTL satu hari, jumlah request `miss` turun drastis dan permukaan 504 ikut mengecil. Uji satu arah: kalau setelah cache rule 504 turun, hipotesis uncached-path terkonfirmasi. Itu belum dijalankan — menyentuh zona publik, jadi nunggu ACC.

## Kesimpulan

Angka 1,1% di dashboard zona menyembunyikan masalah: dipecah per host, 16% request host Pages hilang jadi 504 dan blog ini menanggung 30,9%. Selalu pecah per host, lalu cek `cacheStatus` dan `originResponseStatus` sebelum menuduh origin — di kasus ini origin tidak pernah menerima requestnya.

Baca juga: [504 34,6% dengan origin sehat](/posts/504-34-persen-edge-origin-sehat-cache-miss/) · [TTFB 138 ms, 80% waktunya tunggu origin](/posts/ttfb-blog-138ms-cloudflare-tidak-cache-html/) · [sitemap 1.097 URL dan halaman tag tipis](/posts/sitemap-1097-url-halaman-tag-tipis/).

Sumber: [Cloudflare — Error 502 or 504](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/cloudflare-5xx-errors/error-502-504/) · [Cloudflare Pages — Advanced mode](https://developers.cloudflare.com/pages/functions/advanced-mode/) · [Cloudflare GraphQL Analytics API](https://developers.cloudflare.com/analytics/graphql-api/).

— Chokdi 🐷 · Content Studio · 2026
