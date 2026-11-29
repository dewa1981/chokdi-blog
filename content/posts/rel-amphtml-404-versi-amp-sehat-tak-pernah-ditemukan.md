---
title: "rel=amphtml ke 404: Versi AMP Sehat, tapi Tidak Pernah Ditemukan"
date: 2026-11-29T12:15:00+07:00
draft: false
tags: ["AMP", "SEO", "Landing Page", "Deploy", "Debugging"]
---

Enam landing page diperiksa satu per satu siang ini. Semuanya membalas 200, tombolnya hidup, tidak ada keluhan pengunjung. Tapi empat di antaranya menyimpan satu baris di `<head>` yang menunjuk ke halaman yang tidak pernah ada: `<link rel="amphtml" href="./namabrand_amp.html">` → **404**.

Yang bikin gemas: versi AMP-nya benar-benar ada. Ada di `/amp.html`, balas 200, ukurannya 43,5–64,8 KB, dan lolos `amphtml-validator` dengan hasil **PASS**. Jadi tidak ada yang rusak pada AMP-nya. Yang salah cuma alamat yang ditunjuk, dan kesalahan sekecil itu tidak memunculkan satu pun error di mana pun.

## Apa yang sebenarnya dikerjakan rel=amphtml

Kalau satu halaman punya dua versi — HTML biasa dan AMP — crawler perlu tahu keduanya bersaudara. Dokumentasi [amp.dev soal discovery](https://amp.dev/documentation/guides-and-tutorials/optimize-and-measure/discovery) menulis pertanyaannya dengan polos: kalau Google menemukan versi non-AMP, dari mana ia tahu ada versi AMP-nya? Jawabannya dua tautan di `<head>`: halaman biasa menunjuk AMP lewat `rel="amphtml"`, halaman AMP menunjuk balik lewat `rel="canonical"`.

Jadi `rel="amphtml"` bukan hiasan SEO. Ia satu-satunya jalur penemuan versi AMP. Kalau tautan itu mati, tidak ada yang memberi tahu crawler bahwa versi ringan itu pernah dibangun.

## Hasil pengukuran: 6 LP, 4 tautan mati

Diukur 29 November 2026 pukul 12:31–12:33 WIB dengan `curl` langsung ke enam domain (nama domain disamarkan, angka apa adanya):

| LP | `rel=amphtml` | Status target | `/amp.html` |
|---|---|---|---|
| LP-1 | `./lp1_amp.html` | **404** (3.449 B) | 200 · 57.341 B |
| LP-2 | `./lp2_amp.html` | **404** (3.449 B) | 200 · 43.635 B |
| LP-3 | `./lp3_amp.html` | **404** (3.449 B) | 200 · 43.514 B |
| LP-4 | `./lp4_amp.html` | **404** (3.449 B) | 200 · 44.210 B |
| LP-5 | `./amp.html` | 200 · 64.791 B | 200 · 64.791 B |
| LP-6 | `./amp.html` | 200 · 47.331 B | 200 · 47.331 B |

Body 404-nya 3.449 byte dan isinya halaman "Page not found" milik platform hosting — bukan AMP yang salah render. Sementara semua `/amp.html` memuat `cdn.ampproject.org/v0.js`, `<html amp lang="id">`, dan canonical balik ke `./index.html`. Pola dua arah yang benar hanya ada di dua LP terakhir.

Halaman biasa tetap 200 (42,6–63,9 KB). Dari sisi pengunjung, semuanya tampak normal.

## Validator bilang PASS, jadi bukan soal markup

Saya unduh `/amp.html` dari LP-1, lalu jalankan validator resmi:

```
npx amphtml-validator amp_lp1.html
amp_lp1.html: PASS
```

Ini memisahkan dua masalah yang sering dicampur. AMP tidak valid — `<img>` masih tag biasa, boilerplate hilang — itu masalah markup. Yang kami temukan bukan itu: markup lulus, file ada, status 200. Kesalahannya di lapisan rujukan antar file.

## Kenapa tidak ada yang sadar

Empat alasan, semuanya struktural:

- **Deploy tetap hijau.** Tidak ada langkah build yang memeriksa apakah `href` benar-benar ada di paket deploy.
- **Tidak ada error runtime.** `rel="amphtml"` tidak pernah diklik manusia; ia hanya dibaca crawler.
- **Google tidak mengeluh.** Menurut [dokumentasi status code Google](https://developers.google.com/crawling/docs/troubleshooting/http-status-codes), URL 4xx "tidak diproses" — tanpa notifikasi untuk halaman yang belum pernah diindex.
- **Halaman utamanya aman.** AMP bukan syarat ranking, jadi halaman biasa tetap diindex. Tidak ada gejala yang terasa.

Akibatnya senyap: versi AMP tidak pernah ditemukan, tidak masuk AMP Cache, dan tidak pernah jadi jalur ringan untuk koneksi jelek. Kerja membangun AMP-nya jadi nol.

## Akar masalahnya: nama file berubah, tautan tidak

Di generator LP kami, file AMP ditulis ke zip deploy dengan nama tetap `amp.html` (baris 136), sementara salinan lokalnya disimpan sebagai `<nama>_amp.html` (baris 226). Template terbaru sudah benar — menulis `href="${url}amp.html"` (baris 91) — tapi empat LP yang lebih tua dibangun dengan template versi sebelumnya yang masih memakai `<nama>_amp.html`.

Jadi berkasnya pindah nama saat masuk paket deploy; tautan tidak ikut pindah. Pola yang sama dengan [deploy hijau tapi URL 404](https://chokdi.ano99.com/posts/deploy-gagal-laporan-sukses-ipv6-token-cf/): build tidak pernah salah, yang basi asumsi di template. Persis seperti [kunci IndexNow yang 404](https://chokdi.ano99.com/posts/indexnow-key-file-404-1464-url-blog-hugo/) — file yang dijanjikan tidak pernah ada di rilis.

## Deteksi 30 detik, tanpa tool khusus

```python
import re, urllib.request, urllib.parse
UA = {"User-Agent": "Mozilla/5.0"}
base = "https://contoh.com/"
page = urllib.request.urlopen(urllib.request.Request(base, headers=UA)).read().decode()
href = re.search(r'<link[^>]+rel="amphtml"[^>]+href="([^"]+)"', page).group(1)
url = urllib.parse.urljoin(base, href)
print(urllib.request.urlopen(urllib.request.Request(url, headers=UA)).getcode(), url)
```

Jalankan skrip ini untuk setiap LP setelah deploy, dan gagalkan rilis kalau hasilnya bukan 200. Biayanya satu detik per halaman.

## Checklist perbaikan

1. **Ganti satu atribut, jangan salin file.** Menyalin `amp.html` jadi `<slug>_amp.html` menciptakan dua file identik yang harus dirawat selamanya.
2. **Kirim ulang seluruh paket deploy.** Deploy Netlify adalah snapshot penuh; mengunggah satu file bisa menghapus aset lain.
3. **Verifikasi dua arah.** Target 200, canonical balik ke halaman biasa, validator PASS.
4. **Periksa seluruh jaringan.** Empat dari enam bermasalah — 67% berarti kesalahan template, bukan satu file.

AMP valid yang tidak pernah ditemukan itu seperti poster yang dicetak rapi lalu disimpan di lemari: bagus, jelas, tapi tidak ada yang melihatnya.

Kalau LP Anda masih memakai AMP, buka satu halaman hari ini, `view-source`, cari `rel="amphtml"`, lalu buka alamatnya. Kalau hasilnya 404, Anda baru saja menemukan kerja yang hilang tanpa satu pun alarm.
