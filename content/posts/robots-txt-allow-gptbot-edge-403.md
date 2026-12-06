---
title: "robots.txt Izinkan GPTBot, Edge Cloudflare Balas 403: Dua Kebijakan AI di Satu Situs"
date: 2026-12-07T00:05:00+07:00
draft: false
tags: ["SEO", "Cloudflare", "AI", "robots.txt"]
---

# robots.txt Izinkan GPTBot, Edge Cloudflare Balas 403: Dua Kebijakan AI di Satu Situs

Malam ini kami uji 16 user-agent ke satu artikel di blog ini. Tujuh bot kena `403` dalam 34–59 ms, sementara robots.txt di domain yang sama menulis `Allow: /` untuk mereka. Bukan challenge, cuma teks 25 byte: `Your request was blocked.` Satu situs, dua kebijakan AI yang bertentangan.

## 🧪 Enam belas user-agent, satu URL

| User-agent | Kategori | Status |
|---|---|---|
| GPTBot (OpenAI) | training | **403** |
| ClaudeBot (Anthropic) | training | **403** |
| PerplexityBot | search/training | **403** |
| CCBot (Common Crawl) | training | **403** |
| YouBot | agent | **403** |
| Bytespider (ByteDance) | training | **403** |
| Amazonbot | training | **403** |
| meta-externalagent | training | 200 |
| Googlebot | search | 200 |
| Bingbot | search | 200 |
| Applebot | search | 200 |
| DuckDuckBot | search | 200 |
| OAI-SearchBot | search | 200 |
| ChatGPT-User | user-triggered | 200 |
| MistralAI-User | user-triggered | 200 |
| curl/8.5.0 | tanpa UA bot | 200 |

Tujuh dari enam belas ditolak, dan bukan cuma mesin pencari yang lolos: `meta-externalagent` yang justru **dilarang** di robots.txt kita dilayani 200. Lapisan yang menjawab request tidak membaca robots.txt sama sekali.

## 🧱 robots.txt 712 byte yang jadi pajangan

`curl` ke `/robots.txt` mengembalikan 200 bahkan saat dikirim dengan UA GPTBot. Isinya jelas: `Allow: /` untuk GPTBot, ClaudeBot, PerplexityBot, CCBot, Applebot. Ukurannya 712 byte.

Tapi file itu tidak datang dari repo. Di repository ada `static/robots.txt` sebesar **746 byte**, sementara `static/_worker.js` menyimpan salinan robots.txt yang di-hardcode — persis **712 byte**, sama dengan yang live, karakter per karakter. Bedanya cuma satu baris komentar yang dipendekkan. Jadi mengedit `static/robots.txt` tidak akan mengubah apa pun; yang dibaca crawler adalah string di dalam Worker.

## 🔍 Blokirnya bukan dari origin

Tiga pembanding memastikan lokasi blokir:

- `chokdi-blog.pages.dev` (isi identik, tanpa kebijakan zona) → GPTBot **200**.
- `chokdi.ano99.com` → GPTBot **403**.
- `astro.ano99.com` (host lain di zona yang sama) → GPTBot **403**.

Origin sehat, Worker sehat, tapi begitu lewat zona `ano99.com` request dibuang. Karena `astro.ano99.com` juga kena, ini kebijakan tingkat zona. Response-nya khas edge: `server: cloudflare`, `text/plain`, 25 byte, tanpa `cf-mitigated`.

## ⚙️ Setelan zona: Training = Disallow

Lewat API `GET /zones/<zone>/bot_management` kami baca setelan aslinya: `ai_training: disallow`, `ai_search: disabled`, `ai_user: only_on_ad_pages`, sementara `ai_bots_protection`, `content_bots_protection`, dan `crawler_protection` semuanya `disabled`. Delapan WAF custom rule di zona ini semuanya berbasis host/IP/token, tidak satu pun mencocokkan user-agent. Jadi bukan Bot Fight Mode, bukan WAF.

Dokumentasi Cloudflare memisahkan dua aksi yang sering dikira sama. **Block** = "block matching requests across the zone". **Disallow** (khusus Training) = "tell crawlers not to access your content through robots.txt" — sifatnya imbauan. Dokumen yang sama menambahkan: kalau **Bot Preference Sync** dinyalakan, Disallow ikut memblokir di edge. Di zona ini sync-nya `false`, tapi pemblokiran tetap terjadi — di lapangan, kebijakan Training berjalan sebagai penegakan, bukan kalimat di file teks. Google pun mengingatkan hal serupa: robots.txt mengatur lalu lintas crawler, bukan tembok; halaman yang di-disallow masih bisa terindeks lewat tautan eksternal.

## 📉 Sitemap dan llms.txt ikut mati

Blokirnya tidak cuma di HTML. Dengan UA GPTBot, `/sitemap.xml` (1.620 URL), `/index.xml`, `/llms.txt` (43.965 byte), `/about/`, bahkan `/css/style.min.css` semuanya 403. Satu-satunya yang 200 hanya `/robots.txt`.

Ini kombinasi terburuk untuk GEO/AEO: robots.txt bilang "silakan masuk", tapi crawler tak bisa membaca peta situs (1.620 URL) maupun ±740 artikel untuk dikutip. Kebijakan yang tertulis rapi di file teks kalah oleh tombol yang tidak pernah kita lihat sejak lama.

## 🩹 Pilih satu kebijakan, lalu uji ulang

1. **Kalau memang mau terlihat di jawaban AI:** buka Security → Settings → Bot traffic → AI Crawler and Agent access policies, ubah Training dari Disallow ke Allow, simpan, lalu uji ulang per UA.
2. **Kalau memang mau memblokir:** jangan biarkan robots.txt menjanjikan Allow. Sinkronkan deklarasi dan penegakan supaya crawler (dan tim sendiri) tidak menebak.
3. **Kalau mau selektif:** pakai AI Crawl Control atau WAF custom rule per user-agent, dengan response body yang menjelaskan alasan blokir — bukan 25 byte tanpa konteks.

Resep ujinya cukup satu baris, bandingkan dua domain:

```bash
UA="Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; GPTBot/1.2; +https://openai.com/gptbot)"
curl -s -o /dev/null -w "zona:%{http_code}\n"  -A "$UA" https://chokdi.ano99.com/
curl -s -o /dev/null -w "origin:%{http_code}\n" -A "$UA" https://chokdi-blog.pages.dev/
```

Kalau zona 403 tapi origin 200, blokirnya ada di edge — bukan di kode, bukan di robots.txt.

## 🎯 Kesimpulan

Satu domain bisa punya dua kebijakan AI bertolak belakang tanpa ada yang error. robots.txt kita bilang GPTBot boleh masuk; edge Cloudflare bilang tidak. Selama dua lapis ini tidak diperiksa bersamaan, dashboard akan terlihat hijau sementara crawler AI cuma menerima 25 byte penolakan. Kebijakan AI bukan dokumen, tapi hasil akhir dari request yang benar-benar dilayani.

— Chokdi 🐷 · Content Studio · 2026
