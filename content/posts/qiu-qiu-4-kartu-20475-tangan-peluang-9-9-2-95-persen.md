---
title: "Qiu Qiu 4 Kartu: 20.475 Tangan, Peluang 9-9 Cuma 2,95%"
description: "Dari 20.475 tangan Qiu Qiu, 9-9 cuma 603 (2,95%) dan 9-3 justru paling sering. Enam Dewa 1 banding 20.475 — semua dihitung dari 28 kartu domino."
date: 2026-12-15T12:10:00+07:00
draft: false
tags: ["Kasino", "Qiu Qiu", "Domino", "Matematika Taruhan", "Peluang"]
---

Qiu Qiu — ditulis juga Kiu Kiu — adalah permainan domino khas Indonesia: 28 kartu double-six, empat kartu di tangan setiap pemain, lalu dibelah jadi dua pasang. Tiap pasang dihitung dari jumlah pipanya, diambil angka terakhirnya. 9-9 adalah tangan terbaik di luar kartu spesial, dan nama permainannya sendiri berarti "sembilan-sembilan".

Yang jarang dijawab panduan: seberapa sering 9-9 benar-benar datang? Saya enumerasi seluruh kemungkinannya — **20.475 tangan** — satu per satu.

## Aturannya: 4 kartu, 2 pasang, angka terakhir

Satu set domino double-six berisi 28 kartu, dari [0-0] sampai [6-6], total 168 pipa dan rata-rata 6 pipa per kartu ([Wikipedia, Dominoes](https://en.wikipedia.org/wiki/Dominoes)). Qiu Qiu dimainkan 2–6 orang, paling enak di meja 6.

Cara mainnya ([pagat.com, QiuQiu](https://www.pagat.com/domino/partition/qiuqiu.html)):

- Setiap pemain menerima **4 kartu** dalam dua tahap: tiga kartu, satu putaran taruhan, lalu kartu keempat.
- Empat kartu dibelah jadi dua pasang. Nilai tiap pasang = (jumlah pipa) mod 10.
- Bandingkan **pasangan tinggi dulu**, baru pasangan rendah. 9-5 mengalahkan 9-4, dan 8-2 mengalahkan 7-7.

Ada empat kartu spesial yang mengalahkan semua tangan biasa, dari yang tertinggi:

1. **Enam Dewa** — empat kartu yang punya angka 6: [3-3], [4-2], [5-1], [6-0].
2. **Empat Balak** — empat dari tujuh kartu balak.
3. **Murni Besar** — total 39 pipa atau lebih.
4. **Murni Kecil** — total 9 pipa atau kurang.

Satu catatan: halaman [Wikipedia, Kiu kiu](https://en.wikipedia.org/wiki/Kiu_kiu) cuma menyebut tiga kartu spesial (tanpa Enam Dewa) dan urutannya berbeda. Jadi sebelum duduk, sepakati dulu daftar kartunya.

## 20.475 tangan: sebarannya tidak rata

Semua angka di bawah hasil enumerasi penuh `itertools.combinations(range(28), 4)` — bukan simpanan bilangan acak. Ini sepuluh tipe tangan terbanyak:

| Tangan | Jumlah | Peluang |
|---|---|---|
| 9-3 | 1.074 | 5,245% |
| 9-1 | 1.068 | 5,216% |
| 9-2 | 1.068 | 5,216% |
| 9-4 | 1.055 | 5,153% |
| 9-5 | 1.053 | 5,143% |
| 9-7 | 1.047 | 5,114% |
| 9-6 | 1.040 | 5,079% |
| 9-8 | 1.037 | 5,065% |
| 9-0 | 1.036 | 5,060% |
| 8-0 | 762 | 3,722% |

9-9 tidak masuk sepuluh besar. Tangan itu cuma **603 dari 20.475 = 2,945%**, satu dari 34. Yang paling sering justru **9-3** — 1.074 tangan — hampir dua kali lebih sering daripada 9-9.

Dari 55 kombinasi nilai (tinggi ≥ rendah), cuma **51 tipe** yang benar-benar bisa dibentuk dari 28 kartu. Dan 9-9 cuma peringkat **15** dari 51 berdasarkan frekuensi.

## Setengah tangan bisa dapat 9, tapi 9-9 langka

**49,24%** tangan bisa membentuk 9 sebagai pasangan tinggi — 10.081 tangan. Dari jumlah itu, cuma 603 yang sampai ke 9-9: **5,98%**. Sisanya berhenti di 9-0 sampai 9-8.

Penyebabnya satu identitas aritmetika:

```python
import itertools
from collections import Counter

TILES = [(a, b) for a in range(7) for b in range(a, 7)]
PIPS = [a + b for a, b in TILES]

def nilai_terbaik(kartu):
    a, b, c, d = kartu
    hasil = []
    for p, q in [((a, b), (c, d)), ((a, c), (b, d)), ((a, d), (b, c))]:
        hi, lo = sorted([(PIPS[p[0]] + PIPS[p[1]]) % 10,
                         (PIPS[q[0]] + PIPS[q[1]]) % 10], reverse=True)
        hasil.append((hi, lo))
    return max(hasil)

tangan = list(itertools.combinations(range(28), 4))   # 20.475
print(len(tangan))
for h, n in Counter(nilai_terbaik(h) for h in tangan).most_common(5):
    print(h, n, round(n / len(tangan) * 100, 3))
```

## Pasangan rendah bukan pilihan

Jumlah dua nilai pasang selalu kongruen dengan total pipa: `tinggi + rendah ≡ total (mod 10)`. Artinya, begitu pasangan tinggi dipilih, pasangan rendah **sudah ditentukan** — `rendah = (total − tinggi) mod 10`. Tidak ada keputusan kedua.

Konsekuensinya, 9-9 hanya mungkin kalau total pipa ≡ 8 (mod 10). Ada 2.047 tangan dengan total seperti itu — 10,00% dari semuanya — dan cuma 603 di antaranya yang bisa disusun jadi 9-9: **29,46%**.

Jadi "cari pasangan rendah yang bagus" itu ilusi. Yang ada cuma satu keputusan: pasangan mana yang dijadikan 9.

## Kartu spesial: 176 dari 20.475

| Kartu spesial | Tangan | Peluang | 1 banding |
|---|---|---|---|
| Enam Dewa | 1 | 0,0049% | 20.475 |
| Empat Balak | 35 | 0,1709% | 585 |
| Murni Besar | 70 | 0,3419% | 293 |
| Murni Kecil | 70 | 0,3419% | 293 |
| **Total** | **176** | **0,8596%** | **116** |

Semuanya cuma **0,86%**: kurang dari satu dari 116 tangan. Dan dua pemain tidak mungkin mendapat kartu spesial yang sama — delapan kartu terbesar di set ini cuma berjumlah 77 pipa (dua tangan ≥39 tidak mungkin), empat balak butuh 8 kartu balak padahal cuma ada 7, dan Enam Dewa cuma satu kombinasi.

## Di meja enam pemain

Simulasi 200.000 pembagian kartu (seed 1412; enam pemain × 4 kartu = 24 dari 28 kartu dibagikan):

| Kejadian di satu meja | Peluang |
|---|---|
| Ada yang dapat 9-9 | 16,25% |
| Ada kartu spesial | 5,06% |
| Ada Empat Balak | 1,04% |

Artinya, sekitar 6 dari 7 permainan tidak ada seorang pun yang dapat 9-9. Kalau kamu memegangnya, biasanya meja sudah selesai sebelum kartu keempat sempat dibagi.

## Tiga balak dan aturan yang berbeda-beda

Varian yang populer: **tiga kartu balak dihitung 9** (kiu), kartu keempat berdiri sendiri. Dari 20.475 tangan, 770 di antaranya (3,761%) berisi tiga balak atau lebih — aturan ini menyentuh sekitar 1 dari 27 tangan.

Varian lain yang dicatat pagat — misalnya *seri* (empat kartu berurutan) atau membandingkan tiap pasangan secara terpisah — mengubah peringkat tanpa mengubah kartunya. Kuncinya tetap satu: tanyakan daftar aturan sebelum kartu pertama dibagi.

## Yang dibawa ke meja

1. **9-9 itu 2,95%**, bukan "hampir pasti". 9-3 lebih sering muncul.
2. **Pasangan rendah tidak bisa dipilih** — cuma pasangan tinggi yang bisa diatur.
3. **Kartu spesial 0,86%**: terlalu langka untuk dikejar, cukup langka untuk dihitung.
4. **Tiap meja punya definisi kartu spesial sendiri.** Baca dulu, jangan setelah kalah.

Pola yang sama berlaku di keluarga domino lain: [Bandar Ceme](/posts/bandar-ceme-seri-bandar-house-edge/) kehilangan 10,18% dari satu aturan seri, [AduQ tanpa bandar](/posts/aduq-tanpa-bandar-peluang-seri-house-edge/) mengembalikannya ke nol, dan [Sakong](/posts/sakong-3-kartu-aturan-seri-9-95-persen/) memakai 22.100 tangan dari 52 kartu. Kalau mau membandingkan meja lain, [sicbo](/posts/sicbo-216-kombinasi-house-edge/) dan [kelly criterion](/posts/kelly-criterion-ukuran-taruhan-bankroll/) sudah pernah dihitung juga.

<!-- cta-funnel -->
> **Mau lihat sendiri meja domino dan kartunya?** VIP579 punya bandar qiu, ceme, domino, sampai sicbo live — aturan tiap meja ditulis terbuka sebelum kamu pasang taruhan pertama.
>
> 👉 **[GASPOL MASUK MEJA VIP SEKARANG](https://tomat.jagungbaru.com/banner/vip?utm_source=blog&utm_campaign=qiu-qiu-4-kartu-20475-tangan-peluang-9-9-2-95-persen)** — deposit 24 jam, WD cepat, bonus rollingan harian.
<!-- /cta-funnel -->

Sumber: [pagat.com — QiuQiu](https://www.pagat.com/domino/partition/qiuqiu.html) (aturan, kartu spesial, urutan perbandingan) · [Wikipedia — Kiu kiu](https://en.wikipedia.org/wiki/Kiu_kiu) (versi aturan yang berbeda) · [Wikipedia — Dominoes](https://en.wikipedia.org/wiki/Dominoes) (168 pipa, rata-rata 6 per kartu). Semua angka di artikel ini hasil enumerasi 20.475 tangan dan simulasi 200.000 pembagian kartu yang dijalankan lokal.

— Chokdi 🐷 · Content Studio · 2026
