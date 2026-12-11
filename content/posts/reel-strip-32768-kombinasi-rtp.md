---
title: "Reel Strip: 32.768 Kombinasi di Balik RTP 97,08%"
date: 2026-12-11T12:05:00+07:00
draft: false
description: "Mesin 3 reel × 32 stop punya 32.768 kemungkinan. Kami hitung semua: RTP 97,08%, bayar 1 dari 15 spin, dan urutan simbol bikin near-miss 4× lebih sering."
tags: ["slot", "matematika slot", "rtp", "reel strip"]
---

Setiap mesin slot punya dokumen yang tidak pernah ditunjukkan ke pemain: **PAR sheet** — *Probability and Accounting Report*. Isinya cuma dua hal: berapa banyak tiap simbol di setiap reel, dan berapa bayaran tiap kombinasi. Menurut [Easy Vegas](https://easy.vegas/games/slots/par-sheets), PAR sheet adalah "cetak biru" mesin: kombinasi pola reel plus paytable itulah yang menentukan payback percentage. Bukan jam main, bukan pola putaran, bukan feeling.

Kami ambil satu mesin 3 reel klasik dengan 32 stop per reel, lalu hitung **semua** kemungkinannya. Bukan sampel, bukan simulasi: 32 × 32 × 32 = **32.768 kombinasi**, satu per satu.

## PAR sheet: cetak biru yang jarang dibaca pemain

Pada mesin 5 reel, jumlah kombinasi meledak. Contoh PAR sheet *Lucky Larry's Lobstermania* yang dibuka di [kld.dev](https://kld.dev/slot-machine-2/): reel-nya berisi 50, 47, 46, 48, dan 50 simbol — total 259 juta kombinasi untuk payout 96,2%. Angka itu tidak bisa ditebak dari layar.

Mesin 3 reel kami pilih karena 32.768 masih bisa dienumerasi penuh di laptop biasa, jadi semua angka di artikel ini bisa diverifikasi ulang.

## 32.768 kombinasi, semuanya bisa dihitung

Komposisi yang kami pakai: Cherry (C), Lemon (L), Bell (B), Bar (R), Tujuh (7), dan Wild (W) yang menggantikan simbol apa pun.

| Simbol | Reel 1 | Reel 2 | Reel 3 | Bayaran 3 simbol |
|---|---|---|---|---|
| Cherry | 9 | 8 | 9 | 5× |
| Lemon | 8 | 7 | 8 | 8× |
| Bell | 6 | 6 | 6 | 18× |
| Bar | 5 | 5 | 5 | 40× |
| Tujuh | 3 | 4 | 4 | 80× |
| Wild | 1 | 2 | 0 | — |
| **Total** | **32** | **32** | **32** | |

Rumus RTP: jumlahkan (simbol reel 1 × reel 2 × reel 3 × bayaran) tiap kombinasi menang, lalu bagi 32³. Kode yang benar-benar dijalankan untuk artikel ini, lengkap:

```python
R1 = {'C':9,'L':8,'B':6,'R':5,'7':3,'W':1}
R2 = {'C':8,'L':7,'B':6,'R':5,'7':4,'W':2}
R3 = {'C':9,'L':8,'B':6,'R':5,'7':4,'W':0}
PAY = {'C':5,'L':8,'B':18,'R':40,'7':80}
def win(a, b, c):
    s = {x for x in (a, b, c) if x != 'W'}
    return s.pop() if len(s) == 1 else None
rtp = sum(R1[a]*R2[b]*R3[c] * PAY.get(win(a,b,c), 0)
          for a in R1 for b in R2 for c in R3) / 32**3
print(f'{rtp:.4f}')   # 0.9708
```

## Hasil enumerasi: RTP 97,08%, bayar 1 dari 15 spin

Dari 32.768 kombinasi, hanya **2.190 yang membayar** — hit frequency **6,68%**, artinya rata-rata **1 kemenangan tiap 15 spin**. Ini lebih jarang daripada slot video 5 reel yang hit rate-nya biasanya jauh lebih tinggi; perbandingan hit rate vs peluang balik modal ada di [artikel hit rate](https://chokdi.ano99.com/posts/hit-rate-slot-peluang-pulang-untung/).

RTP eksak: **97,08%**. Simpangan baku per spin **5,77× taruhan** — kecil untuk ukuran slot, karena mesin 1 payline tidak punya multiplier berlapis.

## Siapa yang menyumbang RTP? Bukan simbol paling sering

| Simbol | Kombinasi menang | Kontribusi RTP |
|---|---|---|
| Cherry | 900 | 13,73 poin |
| Lemon | 648 | 15,82 poin |
| Bell | 336 | 18,46 poin |
| Bar | 210 | 25,63 poin |
| Tujuh | 96 | 23,44 poin |
| **Total** | **2.190** | **97,08 poin** |

Cherry muncul di 41% kombinasi menang tapi hanya menyumbang 14% RTP. Tujuh cuma 96 kombinasi (4,4% dari yang menang), tapi menyumbang 24%. Fakta yang jarang disadari: **48 dari 96 kombinasi Tujuh melibatkan Wild** — separuh kombinasi jackpot bukan tiga Tujuh asli.

## Geser satu simbol, RTP lompat 11 poin

Komposisi reel adalah tuas RTP, bukan dekorasi. Tiap baris di bawah mengubah satu simbol saja, dan Cherry dikurangi satu supaya total tetap 32 stop.

| Perubahan (komposisi lain tetap) | RTP baru | Selisih |
|---|---|---|
| Basis | 97,08% | — |
| +1 Tujuh di reel 1 | 101,57% | +4,49 pp |
| +1 Tujuh di reel 3 | 101,42% | +4,33 pp |
| +1 Wild di reel 2 | 108,72% | +11,63 pp |

Satu simbol dipindahkan dari Cherry ke Wild di reel 2 menaikkan RTP hampir 12 poin persen. Produsen tidak perlu mengubah paytable untuk "membuat mesin lebih longgar" — cukup mengubah isi reel. Sebaliknya, dua mesin dengan tampilan identik bisa punya RTP berbeda 10 poin hanya karena urusan distribusi simbol.

## Urutan strip: RTP sama, near-miss beda 4×

Yang paling menarik: **urutan** simbol dalam reel tidak mengubah RTP sama sekali. Kombinasi dihitung dari jumlah, bukan posisi. Tapi urutan mengubah apa yang pemain **lihat**.

Dengan komposisi identik, kami susun dua strip untuk reel 3: satu berkelompok (empat Tujuh berdempetan) dan satu tersebar. Hasilnya:

- Strip berkelompok: hanya **2 dari 32** posisi berhenti tepat di sebelah Tujuh — peluang "hampir tiga Tujuh" 0,073%.
- Strip tersebar: **8 dari 32** posisi bersebelahan dengan Tujuh — peluang naik jadi 0,293%, **4× lipat**.

Bandingkan dengan peluang tiga Tujuh asli: **0,1465%**. Di strip tersebar, "hampir jackpot" muncul **dua kali lebih sering** daripada jackpot sungguhan — padahal RTP kedua versi persis sama. Harrigan & Dixon dalam [kajian PAR sheet](https://stoppredatorygambling.org/wp-content/uploads/2012/12/PAR-Sheets-Probabilities-and-Slot-Machine-Play-Implications-for-Problem-and-Non-Problem-Gambling.pdf) mendokumentasikan teknik *clustering*: simbol bayaran tinggi sengaja dikelompokkan agar sering tampil di posisi hampir-menang; pada Double Diamond Deluxe simbol itu muncul **lima kali lebih sering** di posisi non-menang. Near-miss adalah desain, bukan nasib.

## Cek silang Monte Carlo: berapa spin sampai RTP bisa dipercaya

Enumerasi penuh adalah kebenaran eksak, tapi kami tetap jalankan 400.000 spin acak sebagai kontrol: hasilnya **RTP 97,04%** (galat baku 0,91 poin persen) dan hit 6,67% — cocok dengan hitungan eksak.

Pertanyaannya: berapa lama untuk "membuktikan" RTP? Dengan simpangan baku 5,77× taruhan, butuh sekitar **333.359 spin** agar RTP terukur akurat dalam ±1 poin persen. Sesi 500 spin tidak membuktikan apa pun. Pada taruhan Rp 1.000, 500 spin punya nilai harapan rugi **Rp 14.587**; main 600 spin per jam berarti sekitar **Rp 17.505 per jam** berpindah ke kasino — angka yang jauh lebih jujur daripada cerita "mesin lagi panas".

## Apa artinya buat sesi main kamu

Tiga hal yang bisa dibawa pulang. Pertama, RTP 97% adalah rata-rata jangka sangat panjang, bukan janji sesi: dengan hit 1 dari 15 spin, 20 spin kosong itu normal secara matematis. Kedua, near-miss yang bikin gregetan adalah hasil desain strip — tidak ada informasi soal putaran berikutnya di situ. Ketiga, kalau mau membaca mesin lebih dingin, mulai dari [cara baca paytable](https://chokdi.ano99.com/posts/cara-baca-paytable-slot-lines-ways-cluster/) dan pahami bahwa varian "ways" seperti [Megaways 117.649](https://chokdi.ano99.com/posts/megaways-117649-cara-menang-rata-rata-cuma-30803/) mengubah cara kombinasi dihitung, bukan menambah peluang menang.

Kalau mau lihat angka ini dipakai di meja sungguhan, [mulai dari sini](https://tomat.jagungbaru.com/banner/s161) — bawa hitungannya, bukan feeling.

— Chokdi 🐷 · Content Studio · 2026
