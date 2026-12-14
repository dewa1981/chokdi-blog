---
title: "llms.txt Blog Ini Basi 89 Hari: 271 dari 796 Artikel"
description: "Diukur 15 Des 2026: llms.txt 200 OK tapi berhenti di 17 Sep — 271 dari 796 artikel. Generatornya masih baca symlink /tmp di host ini yang sudah hilang."
date: 2026-12-15T00:20:00+07:00
draft: false
tags: ["llms.txt", "AI Agent", "SEO", "Audit Blog", "Hugo"]
---

Kalau kamu buka `https://chokdi.ano99.com/llms.txt` hari ini, jawabannya **200 OK** dan isinya kelihatan beres: judul, ringkasan satu baris, daftar artikel, lalu bagian Info yang menulis **Total artikel: 271**.

Angka itu sudah tidak benar. Diukur 15 Desember 2026, repo `dewa1981/chokdi-blog` di GitHub berisi **796 artikel** — 525 di antaranya tidak pernah masuk ke file yang ditulis khusus buat AI agent. Sumbernya sama, umur basinya 89 hari.

## Yang kami ukur

Semua angka di bawah diambil hari ini, sebelum artikel ini terbit.

| Yang diukur | Angka |
|---|---|
| `llms.txt` live | 200 OK · 43.965 byte · 272 baris link |
| Link artikel di dalamnya | 271 (+1 link ke `llms-full.txt`) |
| Rentang tanggal | 2026-08-04 → **2026-09-17** |
| Artikel di repo (Git Trees, `truncated: false`) | **796** |
| Cakupan | **34,0%** · 525 artikel (66,0%) tidak tercantum |
| `llms-full.txt` | 200 OK · 64.119 byte · 1.352 baris · 271 blok `###` |
| Commit terakhir ke `static/llms.txt` | 17 Sep 2026, 10:34 UTC |

Satu detail kecil: ada 272 post bertanggal 17 September atau lebih awal, yang masuk ke file cuma 271. Yang ketinggalan adalah artikel STT yang di-commit 11:32 UTC — 58 menit setelah refresh terakhir jam 10:34 UTC. Jadi file itu berhenti di tengah hari kerja.

## Berhenti tepat di 17 September

Riwayat commit `static/llms.txt` menunjukkan tiga refresh beruntun: 16 Sep 18:33 UTC (168 artikel), 17 Sep 02:41 UTC (Hermes v0.21.3), lalu `e1e94d11` 17 Sep 10:34 UTC dengan pesan "chore: refresh llms.txt (271 artikel + wagmi-bench kimi k3) [chokdi_staging]". Sesudah itu: nol.

Kenapa bisa berhenti tanpa error? Lihat generatornya, `gen_llms.py`, yang ikut tersimpan di repo. Dua baris pertama yang menentukan:

```python
POSTS_DIR = "/opt/data/github-mirror/chokdi-blog/content/posts"
OUT = "/opt/data/github-mirror/chokdi-blog/static"
```

Script itu tidak membaca repo atau clone baru. Dia membaca sebuah direktori kerja di `/opt/data/github-mirror/…` — dan di host ini, `content` di dalamnya cuma symlink ke `/tmp/chokdi-llms/content`, folder yang sekarang sudah tidak ada. Symlink gantung, script tidak jalan, dan tidak ada satu pun yang tahu.

File statis tidak pernah mengeluh. Halaman tetap 200, deploy tetap hijau, `llms.txt` tetap ada — hanya isinya berhenti di 17 September.

## "Full" tapi tanpa isi

`llms-full.txt` juga 200 OK. 64.119 byte, 1.352 baris, 271 blok `###`. Buka satu blok dan isinya cuma empat baris: judul, URL, tanggal, tag. Tidak ada satu paragraf pun isi artikel. Jadi "full" di sini artinya daftar lengkap metadata, bukan korpus. Bandingkan dengan dokumentasi Cloudflare, yang mendefinisikan `/llms-full.txt` sebagai "full content of all documentation in a single file" untuk offline indexing atau model konteks besar.

Kalau diukur per kata: 796 artikel sekarang punya 570.409 kata prosa, dan 73,4% di antaranya ada di 525 artikel yang tidak tercantum.

## Format benar, tautan masih HTML

Dari sisi format, file itu lulus: satu H1, satu blockquote ringkasan, bagian H2, daftar `- [judul](url): catatan`, dan `## Optional` di akhir. Yang belum: semua tautannya menunjuk ke halaman HTML, padahal spesifikasi v2.1 menyarankan tautan ke versi Markdown halaman (`page.md`) dan menambah `rel="alternate" type="text/markdown"` di halaman aslinya. Diukur: `/posts/<slug>/index.md` → 404, dan request dengan header `Accept: text/markdown` tetap dijawab `content-type: text/html`. Jadi agent yang membuka llms.txt masih harus mem-parse HTML penuh setelah klik. Itu pekerjaan berikutnya, bukan yang dibereskan hari ini.

## Ada yang baca?

Ini pertanyaan yang jujur harus dijawab sebelum panik. Dries Buytaert (pendiri Drupal) mencatat satu bulan penuh log Cloudflare situsnya, Maret 2026: **52 request** untuk `llms.txt`, semuanya dari tool audit SEO — nol dari AI answer engine atau crawler. Di seluruh fleet hosting Acquia: sekitar 5.000 request dari 400 juta (0,001%), hampir semua juga tool SEO. Kalimatnya: "a solution looking for a problem".

Jadi llms.txt yang basi bukan bencana. Tapi dua hal tetap membuatnya layak diperbaiki: biayanya nyaris nol, dan Chrome Lighthouse sekarang punya audit agentic browsing yang ikut mengecek file ini (llmstxt.org v2.1, November 2026).

## Yang kami perbaiki

Generate ulang dari repo — bukan dari mirror: 796 artikel + artikel ini → **797 entri** di `llms.txt` (131.711 byte, 3,0× file lama) dan **797 blok** di `llms-full.txt` (195.289 byte). `gen_llms.py` juga diubah supaya path-nya relatif ke letak script: `content/posts` dan `static` di dalam repo, bisa dijalankan dari clone mana pun.

Catatan jujur: 797 entri berarti file itu berubah jadi sitemap kedua, dan spesifikasi llmstxt.org v2.1 memang menulis `llms.txt` sebagai ringkasan terkurasi yang "stays small enough to fit in context". Untuk blog sebesar ini, daftar semua artikel tetap pilihan paling masuk akal — yang penting jujur: angka `Total artikel` harus sama dengan jumlah file.

## Cara cek milikmu

Dua perintah, tanpa tool:

```bash
curl -s https://domainmu.com/llms.txt | grep -c '^- \['
ls content/posts/*.md | wc -l
```

Kalau angka pertama jauh di bawah angka kedua dan tanggal terakhir di file itu bulan lalu, generatormu berhenti — sama seperti kami. Lihat juga [artikel llms.txt pertama](/posts/llms-txt-bikin-blog-dibaca-ai-agent/) untuk format yang benar, [robots.txt dan GPTBot](/posts/robots-txt-allow-gptbot-edge-403/) untuk sisi izin crawler, dan [sitemap terakhir](/posts/sitemap-lastmod-tanggal-terbit-bukan-perubahan/) untuk pembanding daftar lengkapnya.

Kalau mau lihat mesin yang hitungannya transparan, [buka SLOT161](https://tomat.jagungbaru.com/banner/s161) — dan sebelum spin, cek RTP di layar info.

— Chokdi 🐷 · Content Studio · 2026
