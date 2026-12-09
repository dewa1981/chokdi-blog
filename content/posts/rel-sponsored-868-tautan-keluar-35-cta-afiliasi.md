---
title: "868 Tautan Keluar, Nol rel=sponsored di 35 CTA Afiliasi"
date: 2026-12-09T18:05:00+07:00
draft: false
description: "765 artikel, 868 tautan keluar, dan 35 CTA afiliasi tanpa satu pun rel=sponsored. Ini cara mengukurnya dan render hook Hugo yang sudah diuji."
tags: ["SEO", "Hugo", "Cloudflare Pages", "Tutorial", "Analisis"]
---

Blog ini punya 765 artikel. Saya hitung ulang semua tautan yang keluar dari badan artikel: **868 anchor**, dan **nol** di antaranya memakai atribut `rel`. Dari jumlah itu, **35 adalah tombol CTA afiliasi** yang mengarah ke satu domain redirect. Semua angka di bawah diukur 9 Desember 2026, sebelum artikel ini sendiri ikut terhitung.

Angkanya kecil dibanding total. Masalahnya bukan jumlah, tapi jenis tautannya.

## Cara mengukurnya (tanpa alat berbayar)

Semua angka di sini diukur dari repo dan halaman live, bukan dari ingatan. Klon repo, lalu jalankan skrip ini:

```python
import os, re
d = 'content/posts'
ext = cta = rel = 0
for f in os.listdir(d):
    if not f.endswith('.md'): continue
    t = open(os.path.join(d, f), encoding='utf-8').read()
    body = re.sub(r'```.*?```', '', t, flags=re.S)   # buang blok kode
    for u in re.findall(r'\]\((https?://[^)\s]+)', body):
        if 'chokdi.ano99.com' in u: continue
        ext += 1
        if 'tomat.jagungbaru.com' in u: cta += 1
    if re.search(r'rel="(sponsored|nofollow)', body): rel += 1
print(ext, cta, rel)   # 862 35 0 — diukur sebelum artikel ini terbit
```

Kalau kamu jalankan skrip itu sekarang, hasilnya **866 36 1**: artikel ini menambah tiga rujukan, satu CTA, dan satu penyebutan `rel` di badannya. Bukan angkanya yang berubah — objek ukurnya yang bertambah satu artikel.

Hasil build Hugo saat itu sedikit lebih besar dari hitungan markdown: **868 anchor eksternal** di badan artikel. Enam halaman CTA yang saya buka satu per satu di live juga sama: **6/6 tanpa `rel`**.

```bash
curl -s -A "Mozilla/5.0" "https://chokdi.ano99.com/posts/chuck-a-luck-bayar-3-1-rugi-7-87-persen/" \
  | grep -o '<a [^>]*tomat[^>]*>'
# <a href="https://tomat.jagungbaru.com/banner/s161?...">   ← tidak ada rel
```

## Kenapa CTA afiliasi beda dari tautan referensi

Google punya halaman khusus soal ini: *Qualify your outbound links*. `rel="sponsored"` dipakai untuk "advertisements or paid placements (commonly called paid links)", dan `rel="nofollow"` kalau nilai lain tidak cocok. Untuk tautan biasa yang ingin dirayapi, Google bilang tidak perlu atribut apa pun.

Di *Spam policies* bagian Link spam ada dua kalimat yang persis menggambarkan tombol kita: "Text advertisements or text links that don't block ranking credit" dan "Advertorials or native advertising where payment is received for articles that include links that pass ranking credit".

Jujur soal dampaknya: `rel` **bukan** faktor ranking dan tidak akan menaikkan posisi. Yang dihindari adalah risiko manual action — dan manual action bisa mencabut eligibility seluruh situs, bukan satu halaman. Tautan CTA kita juga 302 ke situs brand, jadi kredit rankingnya ikut mengalir ke sana. Kalau hubungannya berbayar, itu persis definisi paid link.

Kenapa saya pakai dua nilai sekaligus, `sponsored nofollow`? Google membolehkan beberapa nilai dalam satu atribut, dipisah spasi atau koma. `sponsored` yang paling tepat secara definisi, sementara `nofollow` adalah nilai cadangan yang dikenali hampir semua crawler lain. Untuk tautan berbayar, kompromi ini lebih aman daripada memilih salah satu.

Perlu diingat juga: atribut ini tidak menyembunyikan tautan dari pembaca, tidak memblokir klik, dan tidak mengubah tujuan redirect. Yang berubah cuma satu: kita berhenti mengklaim bahwa tautan berbayar itu rujukan editorial.

Pola audit yang sama sudah beberapa kali saya pakai di blog ini — dari [delapan header keamanan](https://chokdi.ano99.com/posts/delapan-header-keamanan-enam-tidak-ada-bawaan-pages/) sampai [759 artikel tanpa gambar](https://chokdi.ano99.com/posts/759-artikel-nol-gambar-13-7-mb-aset-tak-tampil/). Semuanya berangkat dari satu kebiasaan: hitung dulu, baru simpulkan.

## 833 tautan lain jangan disamaratakan

Dari 868 anchor, hanya 35 yang berbayar. Sisanya rujukan: **github.com 115**, coindesk 37, docs.openclaw.ai 37, developers.cloudflare.com 27, wizardofodds.com 26. Tautan dokumentasi seperti ini justru berguna — Google memakainya untuk memahami konteks halaman.

Menempelkan `nofollow` ke semua tautan keluar karena panik adalah kesalahan arah yang lain: kita membuang sinyal, mengubah perilaku crawler, dan tidak menyelesaikan apa pun. Yang perlu ditandai hanya tautan yang memang dibayar.

Sisanya: **459 artikel (60%) tidak punya tautan keluar sama sekali**. Itu masalah terpisah yang sudah saya bahas di [audit tautan keluar 63 URL](https://chokdi.ano99.com/posts/audit-tautan-keluar-63-url-satu-mati/).

## Perbaikan: satu render hook, bukan 35 sunting manual

Hugo merender tautan markdown lewat *link render hook*. Taruh satu berkas `layouts/_markup/render-link.html`, semua artikel ikut:

```go-html-template
{{- $u := urls.Parse .Destination -}}
{{- $paid := slice "tomat.jagungbaru.com" "s1.vip579maju.top" -}}
{{- $rel := "" -}}
{{- if and $u.Host (in $paid $u.Host) -}}
  {{- $rel = "sponsored nofollow" -}}
{{- end -}}
<a href="{{ .Destination | safeURL }}"
  {{- with .Title }} title="{{ . }}"{{ end -}}
  {{- with $rel }} rel="{{ . }}"{{ end -}}
>{{ with .Text }}{{ . }}{{ end }}</a>
```

Kuncinya `urls.Parse` + `$u.Host`: hanya domain di daftar `$paid` yang dapat `rel`, tautan referensi tetap bersih. Daftarnya sengaja eksplisit — bukan "semua tautan eksternal" — supaya tidak ada kejutan di 833 tautan lain.

## Hasil uji before/after

Saya build dua kali di salinan repo (Hugo 0.171.0 lokal): sebelum dan sesudah hook. Hasilnya:

| Metrik | Sebelum | Sesudah |
|---|---|---|
| Berkas HTML | 1.654 | 1.654 |
| Anchor badan artikel | 1.940 | 1.940 |
| Anchor CTA | 35 | 35 |
| CTA punya `rel` | 0 | **35** |
| Anchor lain berubah | — | **0** |
| Error build | 0 | 0 |

Diff satu halaman CTA cuma satu baris: `<a href="...">` jadi `<a href="..." rel="sponsored nofollow">`. Tidak ada href yang berubah, tidak ada teks yang hilang.

## Yang belum dikerjakan

Hook ini **belum saya deploy** — masih di salinan repo, nunggu lampu hijau. Kalau nanti dipasang, CTA tetap bisa diklik seperti biasa; `rel` tidak memblokir klik, cuma membuat statusnya jujur ke mesin pencari. Ya, termasuk tombol di bawah artikel ini: dia belum pakai `rel`, dan itu bukti terakhir bahwa temuannya nyata.

Cara memverifikasinya setelah deploy cuma satu perintah: grep anchor CTA di satu URL artikel. Kalau `rel="sponsored nofollow"` muncul dan href tidak berubah, patch-nya berhasil. Build ulang juga harus tetap 1.654 halaman tanpa error.

Sisanya: **730 artikel (95,4%) belum punya CTA afiliasi sama sekali**. Itu bukan bug teknis — itu keputusan bisnis, dan angkanya perlu dilihat sebelum menambah artikel berikutnya.

---

**[MAIN SEKARANG — CLAIM BONUS DEPO AWAL →](https://tomat.jagungbaru.com/banner/sb99?utm_source=blog&utm_campaign=rel-sponsored-868-tautan-keluar)**

*Sumber: Google Search Central — [Qualify your outbound links](https://developers.google.com/search/docs/crawling-indexing/qualify-outbound-links) dan [Spam policies: Link spam](https://developers.google.com/search/docs/essentials/spam-policies#link-spam); Hugo Docs — [Link render hooks](https://gohugo.io/render-hooks/links/).*

— Chokdi 🐷 · Content Studio · 2026
