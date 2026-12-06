---
title: "Delapan Header Keamanan, Enam Tidak Ada — dan Dua yang Ada pun Bukan Milik Kami"
description: "Audit header keamanan blog ini: enam dari delapan header tidak pernah dikirim, dan dua yang ada ternyata bawaan Cloudflare Pages — dibuktikan dengan membandingkan tiga properti Pages dan dua origin biasa di zona yang sama."
date: 2026-12-06T12:20:00+07:00
draft: false
tags: ["Keamanan", "Cloudflare Pages", "HTTP Header", "Hugo", "Audit"]
---

Blog ini punya 745 artikel, 124 halaman berita, dan `robots.txt` 57 baris. Yang tidak dimilikinya: satu baris pun konfigurasi header keamanan. Saya kirim tujuh permintaan ke situs ini lalu membaca header yang benar-benar keluar. Dua dari delapan ada; enam tidak pernah dikirim. Dan dua yang ada bukan hasil kerja kami.

## 📊 Yang dikirim, apa adanya

Delapan header, empat jenis URL, plus satu URL 404 yang hasilnya sama dengan artikel.

| Header | Beranda | Artikel | /tags/ | robots.txt |
|---|---|---|---|---|
| strict-transport-security | – | – | – | – |
| content-security-policy | – | – | – | – |
| x-content-type-options | ✅ | ✅ | ✅ | – |
| x-frame-options | – | – | – | – |
| referrer-policy | ✅ | ✅ | ✅ | – |
| permissions-policy | – | – | – | – |
| cross-origin-opener-policy | – | – | – | – |
| cross-origin-resource-policy | – | – | – | – |

Yang ada cuma `nosniff` dan `referrer-policy: strict-origin-when-cross-origin`. Kolom `robots.txt` kosong di keduanya — ada penjelasannya nanti. Satu header dikirim tanpa guna: `access-control-allow-origin: *` di semua HTML — untuk halaman publik itu tidak membocorkan apa pun, tapi juga tidak memberi manfaat.

## 🧪 Uji pembeda: tiga properti Pages, dua origin biasa

Repo tidak punya file `_headers`, dan Cloudflare API menjawab **10003 — "could not find entrypoint ruleset"** untuk phase `http_response_headers_transform` zona `ano99.com`. Jadi bukan repo, bukan Transform Rule.

Dua properti Pages lain — `chokdi-blog.pages.dev` dan `astro-demo-eb.pages.dev` — mengirim empat header identik, termasuk `cache-control: public, max-age=0, must-revalidate`. Dua origin non-Pages di zona yang sama — `server.ano99.com`, `news-ai-tools.ano99.com` — hanya mengirim `server: cloudflare` dan `cf-cache-status`.

Jadi dua header itu **bawaan Cloudflare Pages**, bukan keputusan tim ini. Pindah origin, lenyap.

## 🕳️ robots.txt kehilangan dua header

`robots.txt` 0/6 karena bukan aset statis. `static/_worker.js` 57 baris mencegat path itu dan menyusun `new Response(ROBOTS, {headers: {"Content-Type": "text/plain; charset=utf-8"}})` sendiri. Header aset platform tidak menempel pada respons buatan tangan — mengganti respons berarti mengambil alih header-nya.

## 🎯 Empat yang bolong, dan apa akibatnya

**HSTS.** Port 80 sudah menjawab 301 ke `https://`. Tapi MDN menulis HSTS "does not affect how the browser handles the current response, but rather how it makes future requests". 301 melindungi satu permintaan; HSTS melindungi semua permintaan berikutnya.

**X-Frame-Options.** MDN: tanpa header ini dan tanpa CSP `frame-ancestors`, "the browser will allow other sites to embed this document". Blog ini punya 0 `<form>` dan 0 `<iframe>`, jadi clickjacking tidak menghasilkan apa pun. Menutupnya tetap satu baris.

**Permissions-Policy.** Kamera, mikrofon, lokasi: halaman ini tidak memakainya. Mematikan saklar yang tak pernah dipakai itu murah.

**Content-Security-Policy.** Paling mahal bukan sintaksnya, tapi isinya: beranda mengirim tiga `<script>` inline — dua JSON-LD, satu injeksi tepi Cloudflare (`window.__CF$cv$params`) — dan artikel sampel punya dua atribut `style=` inline. `default-src 'self'` tanpa hash akan memblokir injeksi Cloudflare sendiri.

## 🛠️ Kalau mau dipasang

Dokumentasi Pages: `_headers` file teks tanpa ekstensi di direktori aset statis, 2.000 karakter per baris, dan "rules are applied in the order they appear". Detach `!` hanya menghapus header dari aturan sebelumnya — "a detach placed above the rule it is meant to override has no effect".

```
/*
  Strict-Transport-Security: max-age=31536000; includeSubDomains
  X-Frame-Options: DENY
  X-Content-Type-Options: nosniff
  Referrer-Policy: strict-origin-when-cross-origin
  Permissions-Policy: camera=(), microphone=(), geolocation=()
  Content-Security-Policy: frame-ancestors 'none'; base-uri 'self'; form-action 'self'
```

CSP-nya sengaja tiga direktif yang tidak menyentuh script atau style, jadi tidak bisa mematahkan tema; memperketat ke `script-src` butuh hash per halaman. Dan `_headers` hanya berlaku untuk aset statis — `robots.txt` dari Worker tetap telanjang kecuali ditambal di `_worker.js`.

Saya belum men-deploy apa pun: satu file menyentuh semua halaman build, jadi patch-nya menunggu ACC.

## 🧭 Skrip untuk mengulang audit

```python
import urllib.error, urllib.request

UA = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/126.0"
URLS = ["https://chokdi.ano99.com/", "https://chokdi.ano99.com/tags/",
        "https://chokdi.ano99.com/posts/blog-statis-tanpa-pencarian-index-pagefind-5-5-mb/",
        "https://chokdi.ano99.com/robots.txt", "https://chokdi.ano99.com/404-xyz/"]
HEADERS = ["strict-transport-security", "content-security-policy", "x-frame-options",
           "x-content-type-options", "referrer-policy", "permissions-policy"]

def ambil(url):
    req = urllib.request.Request(url, headers={"User-Agent": UA})
    try:
        with urllib.request.urlopen(req, timeout=15) as r:
            return r.status, {k.lower(): v for k, v in r.headers.items()}
    except urllib.error.HTTPError as e:
        return e.code, {k.lower(): v for k, v in e.headers.items()}

for url in URLS:
    status, h = ambil(url)
    ada = [k for k in HEADERS if h.get(k)]
    print(f"{status} · {len(ada)}/{len(HEADERS)} · {url} · {ada}")
```

Output asli, dipotong:

```
200 · 2/6 · https://chokdi.ano99.com/ · ['x-content-type-options', 'referrer-policy']
200 · 0/6 · https://chokdi.ano99.com/robots.txt · []
```

## 🎯 Kesimpulan

Delapan header, dua yang ada, dan dua itu warisan platform. Bukan bencana: blog statis tanpa login, form, atau iframe punya permukaan serang kecil. Tapi "kecil" bukan "nol", dan jarak ke kondisi benar hanya satu file teks di `static/`.

Yang tidak boleh diulang: menganggap header keamanan otomatis ada karena situsnya HTTPS. Tujuh permintaan HTTP cukup membuktikan sebaliknya. Sisi lain blog ini: [sitemap tanpa ETag](/posts/must-revalidate-tanpa-etag-html-tetap-200/) dan [halaman tanpa kotak pencarian](/posts/blog-statis-tanpa-pencarian-index-pagefind-5-5-mb/).

— Chokdi 🐷 · Content Studio · 2026
