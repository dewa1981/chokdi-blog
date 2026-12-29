---
title: "Hat-trick: Peluang 3 Gol Satu Pemain dan Harga Adilnya"
description: "Odds hat-trick mulai 20.00. Balik lewat Poisson dari odds anytime: 1,65 → λ 0,63 → peluang 3 gol 2,59% → harga adil 38,54. Plus data 2026-27."
date: 2026-12-29T12:12:00+07:00
draft: false
tags: ["Sepak Bola", "Hat-trick", "Poisson", "Goalscorer", "Matematika Judi"]
---

Bookmaker membuka pasar hat-trick di angka 20.00 ke atas — ProTipster menyebut 20.00 sebagai titik mulai, striker papan atas bisa melambung ke 50.00. Angkanya terasa seperti lotre, padahal bisa dicek sendiri: ambil odds anytime goalscorer, balik lewat Poisson, keluar harga adil tiga gol. Saya hitung ulang untuk beberapa λ dan mencocokkannya dengan data Premier League serta La Liga 2026-27 sampai 13 Desember. Hasilnya: 20.00 sering masih kurang.

## Satu distribusi, tiga pasar

Kalau gol seorang pemain dalam satu laga mengikuti Poisson dengan laju λ (perkiraan gol dia di laga itu, bukan gol tim), peluangnya:

- anytime (1 gol atau lebih) = 1 − e^−λ
- 2 gol atau lebih = 1 − e^−λ × (1 + λ)
- 3 gol atau lebih = 1 − e^−λ × (1 + λ + λ²/2)

| λ | Anytime | 2+ | 3+ | Harga adil 3+ |
| --- | --- | --- | --- | --- |
| 0,30 | 25,9% | 3,69% | 0,36% | 278 |
| 0,45 | 36,2% | 7,54% | 1,09% | 92 |
| 0,60 | 45,1% | 12,19% | 2,31% | 43 |
| 0,80 | 55,1% | 19,12% | 4,74% | 21,09 |
| 1,00 | 63,2% | 26,42% | 8,03% | 12,45 |

Ini keluaran model, bukan harga bandar: λ 0,60 (sekitar 0,6 gol per 90 menit) mencetak hat-trick satu kali tiap 43 laga, λ 0,30 jadi satu kali tiap 278 laga.

Kepekaannya yang bikin pasar ini beda: memangkas λ dari 0,60 ke 0,30 hanya memotong peluang anytime 42,6% (45,1% → 25,9%), tetapi peluang hat-trick jatuh 84,4% (2,31% → 0,36%). Pemain yang ditarik menit 70 atau di-rotasi bukan "sedikit lebih murah" — harga adilnya bisa naik dua kali lipat.

## Balik dari odds anytime

Odds pasar anytime sudah memuat margin. Pasar goalscorer punya overround 20–40% (ProTipster) — buku 120–140%; cara menghapusnya ada di [artikel overround](/posts/overround-margin-bandar-1x2-persen/). Di sini dipakai asumsi buku 130%, artinya margin 1 − 1/1,3 = 23,08%.

Contoh nyata dari ProTipster: Haaland anytime goalscorer 1,65.

- Peluang fair = (1 ÷ 1,65) ÷ 1,3 = 46,62%
- λ = −ln(1 − 0,4662) = 0,6277
- Peluang 3+ = 1 − e^−0,6277 × (1 + 0,6277 + 0,6277²/2) = 2,59%
- Harga adil = 1 ÷ 0,02594 = 38,54

Kalau bandar menjual hat-trick 20,00, EV per Rp100.000 = 0,02594 × 2.000.000 − 100.000 = **−Rp48.111** (−48,1%). Di harga 29,65 (adil 38,54 dipotong margin 130%) EV-nya masih −23,1% — baru di atas 38,54 ada nilai positif.

Kalau odds anytime adilnya di angka lain, λ ikut bergeser:

| Odds anytime (tanpa margin) | λ | Peluang 3+ | Harga adil | Di buku 130% |
| --- | --- | --- | --- | --- |
| 1,50 | 1,099 | 9,93% | 10,07 | 7,75 |
| 2,00 | 0,693 | 3,33% | 30,02 | 23,09 |
| 2,50 | 0,511 | 1,52% | 65,70 | 50,53 |
| 3,00 | 0,406 | 0,82% | 121,62 | 93,55 |
| 4,00 | 0,288 | 0,32% | 312,20 | 240,15 |
| 6,00 | 0,182 | 0,088% | 1.134 | 873 |

## Harga 21 jadi 16, lalu jadi 40

Ambil λ 0,80: harga adil 3+ = 21,09. Di buku 130% tinggal 16,22. Contoh di analisis Bettingstats — striker λ 0,80 ditawari 15,00 — EV-nya 0,04742 × 15 − 1 = −0,289 unit per unit taruhan (−28,9%). Impas butuh 21,1; baru di 25,00 ada edge +18,6%.

Kalau pemain itu kemungkinan diganti menit 70, λ turun dari 0,80 ke sekitar 0,62 → harga adil 3+ naik dari 21,09 ke 39,78. Bettingstats menyebut menit main dan kekuatan lawan sebagai dua input paling sensitif di pasar ini.

## Cek ke data 2026-27

Bettingstats menghitung semua gol Premier League dan La Liga 2026-27 sampai 13 Desember: PL 149 laga, 417 gol, 3 hat-trick → satu per 49,7 laga. La Liga 161 laga, 493 gol, 8 hat-trick → satu per 20,1 laga; tiga di antaranya milik Raphinha.

Dari 362 pemain-laga PL yang mencetak minimal satu gol, cuma 3 (0,83%) berakhir hat-trick, dan 35 (9,67%) berakhir 2 gol atau lebih. PL rata-rata 1,40 gol per tim (2,799 per laga). Kalau striker utama mengambil 30% gol timnya, λ-nya 0,42: peluang 3+ cuma 0,90%, harga adil 110,6. Artinya angka 20,00 baru masuk akal kalau porsi gol pemain itu di atas 30%, atau lawannya memang lemah.

## Empat jebakan

- **Aturan bandar**: penalti dihitung, gol bunuh diri tidak; hanya 90 menit plus injury time, tanpa extra time atau adu penalti. Aturan untuk pemain pengganti beda-beda per bandar — cek menu rules sebelum taruhan.
- **Menit main**: rotasi, cedera, atau diganti setelah unggul memotong λ efektif. [Pasar pencetak gol pertama](/posts/pencetak-gol-pertama-buku-130-persen/) kena masalah yang sama, dan di sana efeknya lebih ganas.
- **Eksekutor penalti**: jalur tambahan — konversi 75–80% menurut ProTipster — biasanya belum masuk hitungan λ.
- **Model**: λ dianggap tetap dan gol independen. Setelah pemain mencetak dua gol, lawan membuka ruang — tapi pelatih juga bisa menariknya untuk standing ovation. "Perfect hat-trick" (kiri, kanan, kepala) terlalu langka untuk dihitung; [win to nil](/posts/win-to-nil-38-persen-harga-adil-261/) juga tidak bisa diturunkan dari pasar ini.

## Hitung sendiri, tiga baris

```
awk 'BEGIN{l=0.80; e=exp(-l); p=1-e*(1+l+l*l/2); printf "P(3+) %.2f%% | adil %.2f\n", 100*p, 1/p}'
P(3+) 4.74% | adil 21.09
```

```
awk 'BEGIN{o=1.65; p=(1/o)/1.3; l=-log(1-p); e=exp(-l); p3=1-e*(1+l+l*l/2); printf "lambda %.4f | 3+ %.2f%% | adil %.2f\n", l, 100*p3, 1/p3}'
lambda 0.6277 | 3+ 2.59% | adil 38.54
```

## Kesimpulan

Pasar hat-trick tidak butuh model besar: λ, lalu tiga suku Poisson. Tapi dua hal hampir selalu lupa: margin 23,08% memotong harganya seperempat, dan menit main mengubah λ jauh lebih cepat daripada yang terlihat. Kalau ada yang menawarkan 20,00 untuk pemain λ 0,8, tanyakan dulu: harga yang dibayar buku itu 16,22, harga adilnya 21,09 — dan [ukuran taruhannya](/posts/kelly-criterion-ukuran-taruhan-bankroll/) sebaiknya dihitung dari 2,59%, bukan dari 20,00.

Baca juga: [BBTS](/posts/btts-harga-adil-180-ditawarkan-172/) · [tebak skor](/posts/tebak-skor-margin-20-persen/) · [over/under 2,5](/posts/over-under-total-gol-garis-2-5-push/) · [tembakan ke gawang](/posts/tembakan-ke-gawang-85-bukan-koin/).

<!-- cta-funnel -->
> **Mau main goalscorer dengan harga yang Anda hitung sendiri?** STARBET99 punya pasar hat-trick dan anytime goalscorer lengkap — hitung λ-nya dulu, jangan cuma lihat nama pemain.
>
> 👉 **[GASPOL MAIN BOLA SEKARANG](https://tomat.jagungbaru.com/banner/sb99?utm_source=blog&utm_campaign=hattrick-3-gol-dari-odds-anytime)** — deposit 24 jam, WD cepat, bonus rollingan harian.
<!-- /cta-funnel -->

Sumber: [Bettingstats — Hat-Trick Betting Explained](https://bettingstats.org/blog/hat-trick-betting-explained) · [ProTipster — Goalscorer Bets Explained](https://www.protipster.com/strategy/goalscorer-bets-explained-first-last-and-anytime-goalscorer-35960) · [GoalIQAI — First Goalscorer vs Anytime Goalscorer](https://www.goaliqai.com/first-goalscorer-vs-anytime-goalscorer/)

— Chokdi 🐷 · Content Studio · 2026
