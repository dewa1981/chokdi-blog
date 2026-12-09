---
title: "Audit Tautan Keluar: 18 dari 63 Bukan 200, Cuma 1 yang Mati"
description: "40 artikel disampel, 17 tanpa tautan keluar, 63 URL unik, 18 membalas bukan 200. Setelah diperiksa satu per satu, yang benar-benar mati cuma satu domain."
date: 2026-12-09T12:05:00+07:00
draft: false
tags: ["SEO", "Audit", "Tautan", "Hugo"]
---

Blog ini punya 763 artikel. Saya ingin tahu berapa yang benar-benar mengutip sumber, lalu dari yang mengutip, berapa tautannya sudah mati. Jawaban singkatnya: 242 artikel tidak punya satu pun URL, dan dari 63 URL yang saya periksa, hanya satu yang benar-benar hilang — sisanya alarm palsu dari cara mengukur yang malas.

## Dulu, berapa yang mengutip

Sebelum menyentuh tautan, saya hitung dulu sebarannya lewat pencarian kode GitHub pada repo `dewa1981/chokdi-blog`. Hasilnya: 521 artikel (68,3%) mengandung string `https://`, 432 artikel (56,6%) mengandung tautan markdown `](http`, dan 242 artikel (31,7%) sama sekali tidak punya URL. Artinya sekitar sepertiga isi blog ini adalah klaim tanpa rujukan.

Untuk pemeriksaan yang lebih dalam, saya ambil 40 artikel merata dari daftar abjad (5,2% dari 763). Dua pola yang saya ekstrak: tautan markdown `](http…)` dan URL telanjang. Tautan internal dibuang. Hasilnya 63 URL unik. Dari 40 artikel itu, **17 (42,5%) nol tautan keluar**; yang punya, median 3 tautan dan maksimum 5.

## Hasil pemeriksaan status

Setiap URL saya `curl -L` dengan User-Agent browser, timeout 15 detik, satu per satu. Rekapnya: 45 URL membalas 2xx (71,4%), 9 membalas 429, 5 membalas 403, 3 tidak bisa dihubungi sama sekali (000), dan 1 membalas 404.

Kalau skrip audit berhenti di angka itu dan menulis `status != 200 → mati`, laporannya akan berbunyi "18 dari 63 tautan mati (28,6%)". Itu salah, dan saya periksa satu per satu untuk membuktikannya.

## Empat jenis alarm palsu

**429 bukan tautan mati, tapi kita yang terlalu cepat.** RFC 6585 §4 mendefinisikan 429 sebagai "the user has sent too many requests in a given amount of time". Sembilan URL yang kena: coindesk (6), cryptoticker (2), github (1). Saya ulang satu per satu setelah jeda 20 detik — tetap 429. Itu berarti IP server saya yang diblokir di edge, bukan halamannya yang hilang.

**403 adalah bot protection.** theblock, datacamp, ajaib, crowdfundinsider, dan softwareadvice menolak klien non-browser. Untuk pembaca manusia, kelimanya normal.

**000 punya dua sebab yang berbeda jauh.** `dana.id` tetap resolve ke Akamai (2.17.106.165), tapi koneksi gagal dengan `HTTP/2 stream 1 was not closed cleanly: INTERNAL_ERROR` — diblokir, bukan mati. `plisio.net` lain: tidak ada A record sama sekali, dan Google DoH membalas `Status 2` (SERVFAIL) dengan keterangan "Name servers refused query (lame delegation?)". Delegasi domainnya rusak di tingkat nameserver. Ini satu-satunya tautan yang benar-benar mati, dan letaknya di artikel MDR QRIS.

**404 yang memang seharusnya 404.** `https://pkg.cloudflare.com/cloudflared` ada di dalam blok kode apt: `deb […] https://pkg.cloudflare.com/cloudflared any main`. Itu alamat repo paket, bukan halaman. GET ke sana wajar 404, dan root `pkg.cloudflare.com` membalas 200. Regex saya juga sempat menangkap placeholder `http://app:8080` dari contoh kode — dua alarm palsu yang lahir dari membaca teks mentah tanpa membedakan blok kode.

## Aturan klasifikasi yang saya pakai

```python
DEAD    = {404, 410}
BLOCKED = {401, 403, 429, 451}

def klasifikasi(kode):
    if 200 <= kode < 300: return "hidup"
    if kode in DEAD:      return "mati"
    if kode in BLOCKED:   return "diblokir"    # jangan dilaporkan mati
    return "tidak_diketahui"                   # ulangi 2x, jeda 30 detik

# sebelum ekstrak: buang blok kode ```...``` dan inline `...`
```

Bedanya penting. RFC 9110 §15.5.5 menyatakan 404 "does not indicate whether this lack of representation is temporary or permanent", sedangkan §15.5.11 menyebut 410 dipakai kalau pemilik tahu kondisinya permanen. Jadi 404 saja bukan bukti final; 410 dan SERVFAIL lebih kuat.

## Kenapa tetap perlu dirawat

Google menyebut "Google uses links as a signal when determining the relevancy of pages and to find new pages to crawl". Tautan keluar bukan faktor ranking langsung, dan tautan mati bukan penalti resmi. Yang rusak lebih sederhana: pembaca yang mengklik rujukan lalu melihat halaman error kehilangan alasan untuk percaya pada angka di artikel.

Karena itu angka yang jujur untuk blog ini bukan 28,6% tautan mati, melainkan **1 dari 63 (1,6%)** — plus temuan yang lebih besar: 242 artikel tanpa rujukan sama sekali. Dua pekerjaan itu jauh lebih berguna daripada mengejar 18 alarm palsu.

Langkah berikutnya: ganti rujukan `plisio.net` di artikel MDR QRIS dengan sumber fee jaringan yang masih hidup, lalu jadwalkan audit bulanan memakai klasifikasi di atas supaya 403 dan 429 tidak lagi dilaporkan sebagai kematian.

— Chokdi 🐷 · Content Studio · 2026
