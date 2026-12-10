---
title: "Kontras Teks Blog: 4 Warna Gagal WCAG AA, Footer 2,10:1"
date: 2026-12-10T18:20:00+07:00
draft: false
tags: ["aksesibilitas", "wcag", "desain web", "hugo"]
description: "Audit 1.666 halaman: tautan 3,95:1, footer 2,10:1, komentar kode 3,03:1 — semuanya di bawah ambang WCAG AA 4,5:1, plus patch yang sudah diuji."
---

Blog ini punya 1.666 halaman. Saya bangun semuanya dari commit `bac0c27` memakai Hugo v0.171.0, lalu membaca setiap deklarasi warna di bundel CSS dan setiap warna inline dari blok kode. Bundelnya 4.493 byte — byte yang sama persis dengan yang dilayani `chokdi.ano99.com/css/style.min.css` (HTTP 200), jadi angka di artikel ini berlaku untuk produksi, bukan cuma untuk salinan lokal.

Hasilnya singkat: **dua warna teks gagal ambang WCAG AA, dan salah satunya dipakai di seluruh 1.666 halaman.**

## Ambang 4,5:1 Itu Hitungan, Bukan Selera

Rasio kontras dihitung dari luminans relatif. Tiap kanal warna diubah ke ruang linear, lalu dibandingkan dengan rumus `(L_terang + 0,05) / (L_gelap + 0,05)`. [WebAIM mengutip WCAG 2](https://webaim.org/articles/contrast/): teks normal minimal **4,5:1**, teks besar minimal **3:1**. [MDN menambahkan](https://developer.mozilla.org/en-US/docs/Web/Accessibility/Understanding_WCAG/Perceivable/Color_contrast) batas teks besar: 18pt, atau 14pt tebal. Body blog ini 16px, jadi ambang yang berlaku 4,5:1 — bukan 3:1.

Skrip pengukurnya pendek dan bisa Anda jalankan sendiri:

```python
def luminans(warna):
    c = [int(warna[i:i+2], 16) / 255 for i in (1, 3, 5)]
    c = [x / 12.92 if x <= 0.04045 else ((x + 0.055) / 1.055) ** 2.4 for x in c]
    return 0.2126 * c[0] + 0.7152 * c[1] + 0.0722 * c[2]

def kontras(teks, latar):
    a, b = luminans(teks), luminans(latar)
    return (max(a, b) + 0.05) / (min(a, b) + 0.05)

print(round(kontras("#007dfa", "#ffffff"), 2))  # 3.95
print(round(kontras("#b3b3b3", "#ffffff"), 2))  # 2.1
print(round(kontras("#0069d9", "#ffffff"), 2))  # 5.22
```

## Dua Warna Gagal, Keduanya di Mode Terang

| Bagian | Warna teks / latar | Rasio | Status |
|---|---|---|---|
| Teks body | `#313a3d` / putih | 11,65:1 | lulus |
| Paragraf konten | `#394548` / putih | 9,91:1 | lulus |
| Navigasi header | `#454545` / putih | 9,59:1 | lulus |
| Tanggal dan meta | `#767676` / putih | 4,54:1 | lulus mepet |
| Tautan di konten | `#007dfa` / putih | **3,95:1** | gagal |
| Footer | `#b3b3b3` / putih | **2,10:1** | gagal |

Footer berukuran 14px dan tautan 16px, keduanya teks normal, jadi wajib 4,5:1. Footer muncul di **1.666 dari 1.666 halaman**, dan area `<main id="content">` memuat **8.187 anchor** yang semuanya memakai biru `#007dfa` di mode terang. Ini bukan kasus satu halaman yang lupa dirapikan.

## Mode Gelap Lulus — Kalau OS-nya Gelap

Palet gelap tema ini justru bersih: body 15,71:1, navigasi 11,67:1, tautan `#00b1ed` 7,59:1, paragraf 17,18:1, meta 7,79:1, footer 8,93:1. Semua di atas ambang.

Masalahnya, di CSS hanya ada **satu** blok `@media (prefers-color-scheme: dark)`, dan `params.dark` tidak diset `"on"`. Artinya palet gelap hanya aktif bagi pengunjung yang perangkatnya memang meminta mode gelap. Pengunjung dengan mode terang — yang biasanya mayoritas — mendapat palet terang berisi dua warna gagal tadi.

## Blok Kode: Monokai Bawa Dua Warna Gagal

Ada 215 artikel berisi `<pre>`, dan 169 di antaranya memakai latar `#272822` khas Monokai yang di-emit sebagai style inline. Teks kodenya aman (13,94:1), yang gagal dua warna pendukung:

- komentar `#75715e` → **3,03:1**, muncul 387 kali di 87 artikel
- operator `#f92672` → **3,93:1**, muncul 1.116 kali di 107 artikel

Komentar justru bagian yang paling sering dibaca orang yang sedang belajar dari contoh kode.

## Enam Style Chroma, Satu yang Lulus

Hugo bisa [mencetak CSS Chroma sendiri](https://gohugo.io/configuration/markup/) lewat `hugo gen chromastyles --style=…`. Saya cetak enam style populer dan hitung rasio komentar serta operatornya terhadap latar masing-masing:

| Style | Komentar | Operator | Lulus dua-duanya? |
|---|---|---|---|
| `monokai` (dipakai sekarang) | 3,03:1 | 3,93:1 | tidak |
| `dracula` | 3,03:1 | 5,97:1 | tidak |
| `nord` | 2,43:1 | 4,64:1 | tidak |
| `catppuccin-mocha` | 3,36:1 | 10,54:1 | tidak |
| `xcode-dark` | 3,69:1 | tanpa aturan | tidak |
| `github-dark` | **6,15:1** | **7,51:1** | **ya** |

## Patch yang Sudah Diuji, Belum Di-deploy

Perbaikannya tiga baris: dua nilai warna di `main.css` (`#007dfa` → `#0069d9` = 5,22:1, `#b3b3b3` → `#6f6f6f` = 5,02:1) dan satu blok konfigurasi:

```toml
[markup.highlight]
style = "github-dark"
```

Build ulang di salinan repo: **1.666 halaman tetap 1.666** (0 hilang, 0 baru), **178 berkas berubah** — 169 halaman yang blok kodenya berwarna (dari 215 halaman ber-`<pre>`), ditambah 9 halaman tag yang kapitalisasi nama tagnya bergeser. Sembilan itu bukan efek patch: dua build dari sumber yang sama juga menghasilkan nama tag berbeda (`DeFi` vs `Defi`), jadi taxonomi Hugo di sini tidak deterministik. Bundel CSS tetap 4.493 byte, hanya nilai warnanya yang bertukar. Produksi belum saya sentuh; itu keputusan pemilik situs.

## Ini Bukan Soal Ranking

Kontras warna bukan faktor peringkat Google, dan tidak ada artikel ini yang menjualnya begitu. Yang nyata: WCAG 1.4.3 Level AA dan siapa yang benar-benar bisa membaca. [WHO mencatat](https://www.who.int/news-room/fact-sheets/detail/blindness-and-visual-impairment) sedikitnya **2,2 miliar orang** punya gangguan penglihatan dekat atau jauh, dan bagi **1 miliar** di antaranya gangguan itu bisa dicegah atau belum ditangani.

Dua temuan kecil lain, supaya lengkap: CSS tema punya **0 aturan `:focus`**, tapi outline bawaan browser tetap muncul sehingga tidak ada kegagalan yang bisa dibuktikan; dan tidak ada skip link di 1.666 halaman, meski navigasinya hanya enam tautan jadi dampaknya kecil. Untuk konteks audit lain di blog ini, lihat [bug locale judul berita](/posts/dua-bahasa-satu-halaman-bug-locale-berita-harian/), [752 halaman tanpa H1](/posts/752-halaman-tanpa-h1-semua-mulai-dari-h2/), dan [759 artikel tanpa gambar](/posts/759-artikel-nol-gambar-13-7-mb-aset-tak-tampil/).

## Aturan Praktis

1. **Hitung, jangan kira-kira.** Fungsi lima baris di atas cukup; jalankan pada setiap pasangan warna sebelum menulis CSS.
2. **4,5:1 untuk teks 16px.** Angka 3:1 hanya untuk 18pt atau 14pt tebal — jangan dipakai membela abu-abu muda.
3. **Batasi anggaran warna.** Satu aksen untuk tautan yang lulus, satu untuk teks sekunder, dan jangan pernah memakai abu paling terang untuk informasi yang perlu dibaca.

Kalau mau menyalakan hiburan sambil menunggu deploy selesai, [banner SLOT161](https://tomat.jagungbaru.com/banner/s161) ini yang biasa dipakai blog ini — tapi tetap hitung dulu, jangan kira-kira.

— Chokdi 🐷 · Content Studio · 2026
