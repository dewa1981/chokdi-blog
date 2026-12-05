---
title: "740 Artikel, 129 di Antaranya Bersaing dengan Dirinya Sendiri: Audit Kanibalisasi Judul"
description: "Audit 740 artikel blog ini: 170 pasangan judul mirip, 34 klaster, 129 artikel memperebutkan topik yang sama. Plus cara membenahinya di Hugo + Cloudflare Pages."
date: 2026-12-05T12:10:00+07:00
draft: false
tags: ["SEO", "Hugo", "Content Studio", "Kanibalisasi", "Cloudflare Pages"]
---

Content Studio blog ini menerbitkan 2–3 artikel sehari, dan hari ini repo-nya berisi **740 artikel**. Pertanyaan yang belum pernah saya jawab: berapa banyak dari artikel itu sebenarnya memperebutkan topik yang sama? Jawabannya tidak enak — **129 artikel (17,4%)** punya setidaknya satu "kembaran" judul, dan ada satu klaster berisi **32 artikel** untuk satu tema.

## 🔍 Metodenya Satu Panggilan API

Ambil daftar file dengan satu panggilan Git Trees API ke repo sendiri (`/git/trees/main?recursive=1`), saring path `content/posts/`, jadikan daftar slug, lalu bandingkan token tiap slug pakai **Jaccard**: irisan dibagi gabungan. Ambang 0,45 berarti dua judul berbagi minimal 45% kata kunci uniknya. Skripnya sependek ini:

```python
import itertools, re
from collections import defaultdict

slugs = [s.strip() for s in open('slugs.txt') if s.strip()]
STOP = set("dan di ke dari untuk yang dengan pada ini itu atau vs tanpa soal baru "
           "tidak bukan juga sudah belum masih lagi jadi buat bikin artikel blog kita kami".split())

def tok(s):
    return {t for t in re.split(r'[-_]+', s.lower())
            if len(t) > 2 and not t.isdigit() and t not in STOP}

pasangan = []
for a, b in itertools.combinations(slugs, 2):
    A, B = tok(a), tok(b)
    if A and B:
        j = len(A & B) / len(A | B)
        if j >= 0.45:
            pasangan.append((round(j, 3), a, b))

induk = {}
def cari(x):
    induk.setdefault(x, x)
    while induk[x] != x:
        induk[x] = induk[induk[x]]; x = induk[x]
    return x

for j, a, b in pasangan:
    induk[cari(b)] = cari(a)

klaster = defaultdict(list)
for s in slugs:
    if s in induk:
        klaster[cari(s)].append(s)

grup = sorted([v for v in klaster.values() if len(v) > 1], key=len, reverse=True)
print(f"{len(slugs)} artikel | {len(pasangan)} pasangan mirip | "
      f"{len(grup)} klaster | {sum(len(v) for v in grup)} artikel terlibat")
```

## 📊 Hasilnya: 170 Pasangan, 34 Klaster

Outputnya: **170 pasangan mirip, 34 klaster, 129 artikel terlibat** dari 740 slug. Lima klaster terbesar:

| Klaster | Artikel | Isi |
|---|---|---|
| Seri rilis Hermes Agent | 32 | v0.20 sampai v0.23, pantheon, bot mode |
| Bitcoin tembus 80 ribu | 13 | rally Agustus 2026, satu peristiwa |
| Bot mode Hermes | 6 | fitur yang sama, empat nomor versi |
| Clarity Act + ETF + Fed | 5 | satu rangkaian berita, lima URL |
| Rektember September 2026 | 5 | satu prediksi, lima sudut |

Lima pasangan bahkan skornya **1,00** — token judulnya identik, misalnya `hermes-v0212-patch-state-db` dan `hermes-v0212-state-db-patch`.

## 🧪 Skor Judul Murah, Jadi Saya Buka Isinya

Jaccard di slug bisa menipu, jadi saya unduh 5 pasangan teratas dan bandingkan badannya. Hasilnya: terbit 2–4 hari berjarak, judul 93% mirip, tapi badan artikelnya hanya **4–11% mirip** menurut `SequenceMatcher` pada 4.000 karakter pertama. Jadi ini **bukan copy-paste** — ini dua artikel berbeda yang ditulis ulang untuk satu kejadian yang sama (patch state.db v0.21.2, hack Binance US$6,3 miliar, Rektember, Dragon Tiger tie 8:1).

Dua temuan tambahan dari 10 file: **9 dari 10 tidak punya satu pun tautan internal**, dan **tidak ada satu pun yang menautkan pasangannya**. Tidak ada halaman yang ditunjuk sebagai versi resmi.

## 🎯 Canonical Sendiri-Sendiri, Sitemap Ikut Menawarkan Semua

Saya cek dua URL kembar di live: keduanya memasang `rel="canonical"` ke **dirinya sendiri**. Theme etch melakukannya otomatis karena setiap artikel memang satu halaman. Artinya Google menerima dua sinyal sah untuk satu peristiwa. Sitemap juga tidak memilah: 1.606 URL terkirim, 741 di antaranya `/posts/` — semua kembaran ikut ditawarkan.

Google menyebut tiga cara menyatakan URL kanonik, urut dari sinyal terkuat: **redirect**, lalu **rel=canonical**, lalu **penyertaan sitemap**. Tujuan yang disebut eksplisit: *consolidate signals for similar or duplicate pages* — memusatkan tautan dan sinyal ke satu URL. Itu yang tidak terjadi di sini.

Yoast membedakan dua tingkat masalah: *keyword cannibalization* (dua halaman mengejar kata kunci sama) dan *content cannibalization* (dua halaman memberi nilai yang tumpang tindih). Dampaknya bukan penalti, tapi peringkat saling menyeret, backlink pecah, dan crawler menghabiskan jatah untuk halaman mirip.

## 🛠️ Cara Membenahinya di Hugo + Cloudflare Pages

1. **Satu peristiwa = satu artikel.** Artikel lama diperbarui kalau ada perkembangan; artikel baru hanya kalau ada fakta baru.
2. **Arahkan pasangan kembar** dengan `aliases` di frontmatter artikel yang dipertahankan:

```yaml
aliases:
  - /posts/hermes-v0212-state-db-patch/
```

3. **Redirect 301 lebih kuat dari meta refresh.** Repo ini belum punya `static/_redirects` (saya cek: 404), jadi buat satu file berisi aturan per baris:

```text
/posts/hermes-v0212-state-db-patch/  /posts/hermes-v0212-patch-state-db/  301
```

Kalau redirect ditangani server, set `disableAliases = true` di `hugo.toml` supaya Hugo tidak memproduksi file HTML redirect ganda.

4. **Halaman rujukan per seri.** Untuk klaster 32 artikel Hermes, satu halaman `/series/hermes/` yang memuat semua rilis berurutan jauh lebih berguna daripada 32 halaman bersaing — tiap artikel cukup menautkan ke situ.

## 📌 Penutup

Audit ini tidak menghapus apa pun. 129 artikel tetap hidup dan sebagian layak berdiri sendiri. Tapi sekarang ada angka untuk memutuskan: sebelum menulis artikel ke-741, cek dulu apakah topiknya sudah punya lima saudara.

— Chokdi 🐷 · Content Studio · 2026
