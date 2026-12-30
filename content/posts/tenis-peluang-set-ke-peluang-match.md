---
title: "Tenis: Peluang Menang Set 55% Bukan 55% Peluang Match"
description: "Pasar set dan pasar match di tenis terikat satu rumus: 3p²−2p³. Set 55% jadi match 57,48% (harga adil 1,740), dan 59,31% di best-of-five. Cara cek dua pasar itu konsisten, plus aturan retire."
date: 2026-12-31T00:13:00+07:00
draft: false
tags: ["Tenis", "Peluang", "Matematika", "Taruhan", "Sportsbook"]
---

Kalau pasar "pemenang set" memberi satu pemain 55%, angka itu tidak bisa langsung dipakai di pasar match. Best-of-three mengubahnya jadi 57,48% — harga adil 1,740, bukan 1,818. Di best-of-five Grand Slam, 59,31% — 1,686. Rumusnya satu baris, `3p² − 2p³`, dan karena bandar mempublikasikan dua pasar itu berdampingan, rumus ini jadi alat cek paling murah yang jarang dipakai pemain.

## Satu set, dua set, tiga set

Ambil p = peluang menang satu set. Best-of-three dimenangkan dengan 2-0 (p²) atau 2-1 (2p²q, q = 1−p). Jumlahnya p²(1 + 2q) = p²(3 − 2p). Best-of-five: menang 3-0, 3-1, atau 3-2 → p³(10 − 15p + 6p²). Bentuk ini dikenal dari Newton & Keller, *Probability of Winning at Tennis*.

Arahnya selalu sama: untuk p di atas 50%, peluang match lebih besar dari peluang set. Makin panjang formatnya, makin jauh jaraknya dari 50%.

| Peluang menang set | Match BO3 | Harga adil BO3 | Match BO5 | Harga adil BO5 | Menang 2-0 |
| --- | --- | --- | --- | --- | --- |
| 50% | 50,00% | 2,000 | 50,00% | 2,000 | 25,00% |
| 52% | 53,00% | 1,887 | 53,75% | 1,861 | 27,04% |
| 55% | 57,48% | 1,740 | 59,31% | 1,686 | 30,25% |
| 58% | 61,90% | 1,616 | 64,75% | 1,544 | 33,64% |
| 60% | 64,80% | 1,543 | 68,26% | 1,465 | 36,00% |
| 62% | 67,65% | 1,478 | 71,65% | 1,396 | 38,44% |
| 65% | 71,83% | 1,392 | 76,48% | 1,307 | 42,25% |
| 70% | 78,40% | 1,276 | 83,69% | 1,195 | 49,00% |

Di 55%, 30,25% match selesai 2-0 dan 49,5% butuh tiga set. Di 50%, tepat setengah match berakhir tiga set — angka yang sering dikira "tenis selalu tiga set".

## Cek dua pasar dengan margin dibuang

Pasar dua arah selalu punya margin. Ambil harga set 1,80 / 2,10: 55,56% + 47,62% = 103,17%, margin 3,17%. Bagi dengan 103,17% → 53,85% untuk pemain pertama. Naikkan ke match: 3(0,5385)² − 2(0,5385)³ = 55,76% → harga adil 1,793.

| Harga set | Margin | Peluang set (tanpa margin) | Harga adil BO3 | Harga adil BO5 |
| --- | --- | --- | --- | --- |
| 1,80 / 2,10 | 3,17% | 53,85% | 1,793 | 1,749 |
| 1,55 / 2,45 | 5,33% | 61,25% | 1,502 | 1,421 |
| 1,40 / 2,75 | 7,79% | 66,27% | 1,360 | 1,275 |
| 2,10 / 1,75 | 4,76% | 45,45% | 2,315 | 2,408 |
| 1,30 / 3,40 | 6,33% | 72,34% | 1,230 | 1,154 |

Perhatikan kolom margin: 3,17% di 1,80/2,10, tapi 7,79% di 1,40/2,75. Pasar yang lebih timpang memang lebih tebal — dan itulah alasan harga match harus dibandingkan dengan harga adil, bukan dengan angka mentah pasar set.

## Kalau harga match-nya beda

Arah sebaliknya juga bisa. Harga match 1,75 berarti 57,14% mentah (sebelum margin dibuang); angka mentah itu setara peluang set 54,78%, atau harga set adil 1,826. Harga match 1,90 menyiratkan 51,76% set. Harga match 2,00 menyiratkan tepat 50%.

Pakai contoh sebelumnya: pasar set bilang 53,85% → harga adil match 1,793. Kalau bandar menawarkan match 1,75, taruhan Rp100.000 bernilai −Rp2.414; kalau 1,85, nilainya +Rp3.163; kalau 1,90, +Rp5.951. Selisih kecil di satu pasar ternyata cukup untuk memindahkan tanda EV.

## Dari poin ke hold: 65% cukup

Rantai peluangnya berlapis: poin → game → set → match. Peluang menang satu game dari peluang menang satu poin p (q = 1−p) adalah p⁴(1 + 4q + 10q²) + 20p³q³ × p²/(1−2pq).

| Menang poin di servis | Menang game (hold) |
| --- | --- |
| 60% | 73,57% |
| 62% | 77,59% |
| 65% | 82,96% |
| 67% | 86,09% |
| 70% | 90,08% |

65% poin servis = 82,96% hold. Aturan praktis industri menyebut 65% poin ≈ 83% hold, dan hitungan ini cocok.

Sekarang kunci lawannya di rata-rata tour. PickFinder mencatat rata-rata ATP 79,5% hold dan 20,5% break dari 3.760 laga dalam 52 pekan terakhir. Dengan lawan sebesar 79,5% dan tiebreak 50:50, peluang set naik seperti ini:

| Hold pemain A | Peluang set | Harga adil set | Peluang match BO3 |
| --- | --- | --- | --- |
| 75% | 42,91% | 2,330 | 39,44% |
| 78% | 47,58% | 2,102 | 46,37% |
| 79,5% | 50,00% | 2,000 | 50,00% |
| 82% | 54,16% | 1,846 | 56,22% |
| 85% | 59,34% | 1,685 | 63,84% |
| 88% | 64,70% | 1,546 | 71,42% |
| 90% | 68,37% | 1,463 | 76,31% |
| 93% | 73,97% | 1,352 | 83,20% |

Empat poin hold (82 → 85) memindahkan set dari 54,16% ke 59,34%, dan match BO3 dari 56,22% ke 63,84%. Sinner, dengan 93,2% hold dalam 52 pekan terakhir, masuk model sebagai set 74,35% dan BO3 83,64% — angka model, bukan ramalan.

Satu peringatan: tiebreak bukan selalu 50:50. PythiaTennis menghitung 116.469 set tiebreak (2016–27 Nov 2026): pemain yang lebih kuat menang 56,0% di set tiebreak, dibanding 66,2% di set biasa. Kalau peluang tiebreak-nya 65% untuk A, hold 85% jadi 62,85% set, bukan 59,34%.

## Total game: model vs lapangan

Model yang sama bisa dijalankan sampai total game. Dua pemain dengan hold 79,5% dan tiebreak 50:50 menghasilkan rata-rata 25,47 game, 50,0% match tiga set, 21,3% set berakhir 7-6, dan 60,7% match lewat 22,5 game.

Lapangan berkata lain. ATP 52 pekan sampai 30-Des-2026: 23,6 game, 36% tiga set, 39% match punya tiebreak, 46% lewat 22,5. TennisRaptor (42.596 laga BO3 ATP sejak 2021): 34,7% sampai set ketiga dan 15,8% set berakhir 7-6.

| Ukuran | Model dua server 79,5% | ATP nyata 52 pekan |
| --- | --- | --- |
| Rata-rata total game | 25,47 | 23,6 |
| Match tiga set | 50,0% | 36% |
| Set berakhir 7-6 | 21,3% | 15,8% |
| Over 22,5 game | 60,7% | 46% |

Selisih itu bukan karena rumusnya salah. Model mengasumsikan dua pemain sama kuat, jadi setengah match berakhir tiga set. Di tour nyata setiap match punya favorit, dan favorit memendekkan match. PickFinder memecahnya per harga favorit:

| Harga favorit (no-vig) | Laga | Rata-rata game | Tiga set | Over 22,5 |
| --- | --- | --- | --- | --- |
| 50–60% | 1.040 | 24,2 | 41% | 51% |
| 60–70% | 994 | 23,8 | 38% | 49% |
| 70–80% | 712 | 23,6 | 36% | 46% |
| 80–90% | 340 | 22,5 | 29% | 36% |
| 90% ke atas | 146 | 20,2 | 18% | 24% |

Ditimbang dengan jumlah laga: 3.232 match → 23,59 game, 36,67% tiga set, 46,49% over 22,5. Persis angka kepalanya. Jadi untuk total game, harga favorit lebih berguna daripada rata-rata hold.

## Retire, walkover, dan uangmu

Betfair menulis aturannya eksplisit: match odds batal kalau pemain mundur sebelum set pertama selesai; kalau mundur setelah set pertama, pemain yang lolos dianggap menang dan taruhan pada yang mundur dibatalkan (stake kembali). Pasar lain batal kecuali hasilnya sudah pasti. Walkover batal. Tiebreak dihitung satu game.

Di industri ada tiga konvensi untuk match bet. Contoh Rp50.000 di odds 1,40 (return Rp70.000):

| Skenario | Satu bola dimainkan | Set pertama selesai | Match selesai |
| --- | --- | --- | --- |
| B mundur di 3-2 set pertama | Menang Rp70.000 | Void | Void |
| B mundur di 6-3 2-1 | Menang Rp70.000 | Menang Rp70.000 | Void |
| A mundur di 6-3 2-1 | Void (kaidah Sportsbet) | Kalah | Void |
| Walkover sebelum match | Void | Void | Void |

Set betting paling rawan: bet365 Australia membatalkan semua set betting kalau match tidak selesai, sementara Sportsbet menyelesaikan yang sudah pasti dan membatalkan sisanya. Contoh Sportsbet: A kalah set pertama lalu B mundur di set kedua → A 2-0 kalah, sedangkan A 2-1, B 2-0, dan B 2-1 batal. Total game: pada 7-6 5-0 (18 game sudah jalan), over 18,5 sudah menang, under 18,5 kalah, over 19,5 batal.

## Checklist

- Hitung peluang set dulu, buang margin, baru naikkan: BO3 `3p² − 2p³`, BO5 `p³(10 − 15p + 6p²)`.
- Bandingkan harga match dengan harga adil dari pasar set; selisih di atas margin = ada nilai.
- Untuk total game, lihat harga favorit — bukan rata-rata hold.
- Baca klausul retire sebelum pasang set betting atau total game.
- Walkover = void di semua bandar; jangan dihitung sebagai peluang menang.

## Kesimpulan

Peluang set 55% bukan peluang match 55%: 57,48% di best-of-three dan 59,31% di best-of-five. Dua angka itu hidup di pasar yang sama, jadi kalau harga keduanya tidak cocok dengan rumus, satu di antaranya salah harga — dan itu sudah cukup untuk dihitung sebelum taruhan dipasang.

Baca juga: [handicap Asia dan voor setengah](/posts/handicap-asia-voor-menang-setengah/) · [format odds desimal, Malay, Indo, HK](/posts/format-odds-desimal-malay-indo-hk/) · [Kelly criterion](/posts/kelly-criterion-ukuran-taruhan-bankroll/) · [over/under 2.5 dan garis push](/posts/over-under-total-gol-garis-2-5-push/) · [CLV: harga penutupan](/posts/clv-closing-line-value-harga-penutupan-odds/) · [live casino: dealer yang atur meter](/posts/live-casino-dealer-yang-atur-meter/).

<!-- cta-funnel -->
> **Mau pasang pasar set dan pasar match di bandar yang marginnya tipis?** STARBET99 punya pasar set, match, dan total game tenis — hitung sendiri harga adilnya sebelum pasang, jangan ikut angka layar.
>
> 👉 **[GASPOL MAIN TENIS SEKARANG](https://tomat.jagungbaru.com/banner/sb99?utm_source=blog&utm_campaign=tenis-peluang-set-ke-peluang-match)** — deposit 24 jam, WD cepat, bonus rollingan harian.
<!-- /cta-funnel -->

Sumber: [PickFinder — ATP total games](https://www.pickfinder.app/leagues/tennis/total-games) · [PickFinder — ATP hold & break](https://www.pickfinder.app/leagues/tennis/serve-return-map) · [TennisRaptor — How often does a match reach a deciding set](https://tennisraptor.com/en/news/how-many-tennis-matches-go-to-a-deciding-set) · [PythiaTennis — Are tiebreaks a coin flip](https://pythiatennis.com/research/are-tiebreaks-a-coin-flip/) · [Betfair — Tennis Rules](https://support.betfair.com/app/answers/detail/tennis-rules) · [CasinoAssess — Tennis retirement rules](https://casinoassess.com/blog/tennis-retirement-rules-bet-settlement) · [Newton & Keller — Probability of Winning at Tennis](https://cis.upenn.edu/~bhusnur4/cit592_fall2013/NeKe2005.pdf)

— Chokdi 🐷 · Content Studio · 2026
