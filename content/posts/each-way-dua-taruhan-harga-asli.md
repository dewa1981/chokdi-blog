---
title: "Each-Way: 10/1 dengan 1/4 Odds Cuma Setara 7,25"
description: "Each-way itu dua taruhan: satu di harga menang, satu di 1/4–1/5 harga itu. 10/1 dengan 1/4 odds cuma setara 7,25 — finis kedua pun tetap rugi sampai 4/1."
date: 2026-12-26T00:07:00+07:00
draft: false
tags: ["Each-Way", "Taruhan Kuda", "Matematika Taruhan", "Sportsbook", "Edukasi Judi"]
---

Kuda 10/1 dipasang each-way, 1/4 odds, tiga tempat. Kalau dia menang, kupon dibayar. Kalau dia cuma finis kedua, kupon masih membayar. Yang jarang dihitung: kamu membeli **dua** taruhan sekaligus — satu unit di harga 11,00, satu unit di 3,50 — jadi harga gabungannya **7,25**, bukan 11,00.

## Dua taruhan, satu kupon

Each-way selalu berarti dua taruhan dengan stake sama: satu unit untuk **menang**, satu unit untuk **tempat** (finis di posisi yang dibayar). Stake total dua unit. Menang: dua-duanya dibayar. Cuma finis di posisi tempat: hanya bagian tempat yang kembali.

Harga bagian tempat bukan harga peluang, melainkan fraksi dari harga menang:

`P = 1 + (W − 1) / fraksi`

Untuk W = 13,00 (12/1) dan fraksi 1/4: P = 1 + 12/4 = **4,00**. Jadi kalau kuda itu menang, 2 unit stake kembali 13,00 + 4,00 = **17,00** — setara 8,50 per unit. Itulah harga gabungan `(W + P) / 2`:

| Harga menang | P (1/4) | Gabungan | P (1/5) | Gabungan |
| --- | --- | --- | --- | --- |
| 2/1 (3,00) | 1,50 | 2,25 | 1,40 | 2,20 |
| 4/1 (5,00) | 2,00 | 3,50 | 1,80 | 3,40 |
| 5/1 (6,00) | 2,25 | 4,13 | 2,00 | 4,00 |
| 10/1 (11,00) | 3,50 | 7,25 | 3,00 | 7,00 |
| 12/1 (13,00) | 4,00 | 8,50 | 3,40 | 8,20 |
| 20/1 (21,00) | 6,00 | 13,50 | 5,00 | 13,00 |

## Tarif tempat mengikuti ukuran lapangan

Fraksi dan jumlah tempat bukan pilihanmu. Aturan Tattersalls yang diikuti bandar UK — [bet365](https://help.bet365.com/s/en/sportsrules/horse-racing/each-way-betting) dan [Ladbrokes](https://www.ladbrokes.com/en/news/sports-betting-explained-each-way/) menulis versi yang sama — mematoknya dari jumlah kuda yang start:

| Kuda | Jenis lomba | Tempat | Fraksi |
| --- | --- | --- | --- |
| 2–4 | semua | win saja | – |
| 5–7 | semua | 2 | 1/4 |
| 8–11 | semua | 3 | 1/5 |
| 12–15 | non-handicap | 3 | 1/5 |
| 12–15 | handicap | 3 | 1/4 |
| 16+ | non-handicap | 3 | 1/5 |
| 16+ | handicap | 4 | 1/4 |

Pasar "juara Piala" atau "juara liga" bisa lebih longgar: [Wikipedia](https://en.wikipedia.org/wiki/Each-way) memberi contoh 15-2 dengan 1/3 odds dan dua tempat.

## Ambang 4/1 dan 5/1: finis kedua tapi tetap rugi

Kalau kuda cuma finis di posisi tempat, hanya bagian tempat yang membayar — dan bagian itu harus menutup seluruh 2 unit stake:

P ≥ 2 → 1 + (W − 1)/fraksi ≥ 2 → W ≥ 1 + fraksi.

Untuk 1/4: W ≥ 5,00, yaitu **4/1**. Untuk 1/5: W ≥ 6,00, yaitu **5/1**. Untuk 1/3: W ≥ 4,00. Di bawah ambang itu finis kedua = rugi; kuda 2/1 di lomba 8 kuda (1/5, tiga tempat) membayar P = 1,40 → stake 2 unit kembali 1,40 → **rugi 0,60 (30%)** walau kudanya masuk tiga besar.

## Uji 10 kuda: bagian tempat paling murah di favorit

Ambil lapangan 10 kuda berharga 2,50 · 4,00 · 6,00 · 9,00 · 12,00 · 16,00 · 21,00 · 26,00 · 34,00 · 51,00. Total 1/harga = **120,87%**, overround pasar menang (lihat [cara hitung overround](/posts/overround-margin-bandar-1x2-persen/)). Normalisasi jadi peluang menang, lalu urutkan finis dengan model Plackett–Luce: kekuatan sebanding peluang menang, diambil tanpa pengembalian. Hasilnya peluang top-3 yang bisa dibandingkan dengan 1/P:

| Harga | Peluang menang | Top-3 (model) | P (1/5) | 1/P | Kembali/unit |
| --- | --- | --- | --- | --- | --- |
| 2,50 | 33,09% | 76,49% | 1,30 | 76,92% | 0,994 |
| 6,00 | 13,79% | 45,17% | 2,00 | 50,00% | 0,903 |
| 12,00 | 6,89% | 24,86% | 3,20 | 31,25% | 0,796 |
| 26,00 | 3,18% | 11,98% | 6,00 | 16,67% | 0,719 |
| 51,00 | 1,62% | 6,21% | 11,00 | 9,09% | 0,683 |

Polanya lurus: makin panjang harga, makin dalam potongannya — 0,994 di favorit, 0,683 di kuda 51,00. Total 1/P kesepuluh kuda 3,4305 padahal hanya ada tiga tempat → **overround 14,35%**. Kalau tarifnya 1/4 (yang dipakai handicap 12–15 kuda), totalnya 3,0405 → cuma **1,35%**: hampir bebas margin.

## Kalau satu kuda mundur, tarifnya ikut pindah

Termin dihitung dari jumlah kuda yang benar-benar start. Lapangan 8 kuda yang turun ke 7 berubah dari 3 tempat 1/5 menjadi 2 tempat 1/4. Untuk favorit 2,50: 80,57% × 1,30 = 1,047 → 62,16% × 1,38 = 0,855. Harganya naik 6%, peluangnya turun 18 poin. Kalau kuda yang mundur berharga pendek, Rule 4 memotong lagi.

## Each-way double: dua lapis fraksi

£1 each-way double = £2: satu double menang, satu double tempat, diselesaikan "Win to Win and Place to Place". Dua kuda 10/1 tarif 1/4: 11 × 11 = 121 ditambah 3,5 × 3,5 = 12,25 → 133,25 untuk £2, setara 66,6. Satu leg cuma finis tempat, double-nya nol — jadi harga besar itu dibayar dengan risiko dua leg sekaligus.

## Tiga angka sebelum pasang

```python
def ew(W, frac=4, p_win=0.0, p_place=0.0):
    P = 1 + (W - 1) / frac
    return round(P, 2), round((W + P) / 2, 2), round(p_win * W + p_place * P - 2, 3)

print(ew(12, 4, 0.0689, 0.2486))   # kuda 12,00, tarif 1/4
print(ew(12, 5, 0.0689, 0.2486))   # kuda 12,00, tarif 1/5
```

Keluarannya `(3.75, 7.88, -0.241)` dan `(3.2, 7.6, -0.378)` — kerugian per 2 unit stake. Taruhan menang saja: 0,0689 × 12 − 1 = **−0,173** per unit.

1. Hitung P = 1 + (W − 1)/fraksi — angka yang tidak pernah muncul di kupon.
2. Hitung (W + P)/2 — harga yang sebenarnya kamu bayar untuk seluruh kupon.
3. Bandingkan 1/P dengan penilaianmu sendiri. Kalau kamu tidak punya angka peluang tempat, kamu sedang memakai angka bandar.

Each-way bukan asuransi. Ia dua taruhan yang dihargai dengan satu fraksi, dan fraksi itu tidak tahu apa-apa soal peluang kuda lewat garis.

Baca juga: [format odds desimal, Malay, Indo, HK](/posts/format-odds-desimal-malay-indo-hk/) · [dead heat: menang dibayar setengah](/posts/dead-heat-seri-dibayar-setengah-golf-kuda/) · [overround bandar 1X2](/posts/overround-margin-bandar-1x2-persen/) · [BTTS: harga adil 1,80 ditawarkan 1,72](/posts/btts-harga-adil-180-ditawarkan-172/) · [kelly criterion](/posts/kelly-criterion-ukuran-taruhan-bankroll/).

<!-- cta-funnel -->
> **Mau hitung harga sendiri sebelum pasang?** STARBET99 punya papan each-way dan pasar tempat untuk balap kuda — baca dulu termin tempatnya, baru pasang.
>
> 👉 **[GASPOL MAIN SEKARANG](https://tomat.jagungbaru.com/banner/sb99?utm_source=blog&utm_campaign=each-way-dua-taruhan-harga-asli)** — deposit 24 jam, WD cepat, bonus rollingan harian.
<!-- /cta-funnel -->

Sumber: [Wikipedia — Each-way](https://en.wikipedia.org/wiki/Each-way) · [bet365 — Each-Way Betting](https://help.bet365.com/s/en/sportsrules/horse-racing/each-way-betting) · [Ladbrokes — Each-Way Betting Explained](https://www.ladbrokes.com/en/news/sports-betting-explained-each-way/)

— Chokdi 🐷 · Content Studio · 2026
