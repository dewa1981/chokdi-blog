---
title: "Win Both Halves: 19,21% Laga, Harga Adil 7,45"
description: "Dari 380 laga Premier League 2025/26, cuma 73 (19,21%) punya tim menang kedua babak. Harga adilnya 7,45 dan 17,27 — menang babak 1 nyaris tak menambah peluang babak 2."
date: 2026-12-18T12:20:00+07:00
draft: false
tags: ["Sepak Bola", "Win Both Halves", "Peluang", "Premier League", "Taruhan"]
---

Win both halves adalah taruhan yang minta satu tim menang di babak pertama **dan** babak kedua. Kedengarannya gampang untuk tim besar — padahal dari 380 laga Premier League 2025/26, cuma 73 laga (19,21%) yang punya tim menang di dua babak sekaligus. Harga adilnya, dihitung dari data liga: **7,45** untuk tuan rumah dan **17,27** untuk tamu.

## Skor babak kedua mulai dari nol

Sky Bet menulis aturannya singkat: "the nominated team scoring more goals than their opponents in BOTH the first half AND the second half." Tipstrr memberi cara mengingatnya: *"imagine the score resets to 0-0 again for the start of the second half"*.

Jadi 2-0 belum tentu menang. Babak pertama 1-0 lalu babak kedua 1-0 → bet menang. Babak pertama 0-0 lalu semua gol datang setelah jeda → bet kalah, walau skor akhirnya 2-0. Ini beda dari pasar [HT/FT](/posts/ht-ft-sembilan-kombinasi-margin-20-persen/), yang cuma perlu menang setengah lalu menang penuh.

## 380 laga: 73 kali

| Hasil | Tuan rumah | Tamu |
| --- | --- | --- |
| Menang babak 1 | 145 (38,16%) | 91 (23,95%) |
| Menang babak 2 | 127 (33,42%) | 108 (28,42%) |
| Menang kedua babak | 51 (13,42%) | 22 (5,79%) |
| Harga adil (data) | 7,45 | 17,27 |

Total 73 dari 380 = 19,21%, satu dari 5,2 laga. Musim 2026/27 (150 laga) belum bergeser: 29 kali (19,33%). Penghuni puncak di data yang sama: Man City 8 kali, Arsenal 7, Chelsea/Everton/Brentford/Brighton 6, Wolves 0.

## Model Poisson per babak cocok

Rata-rata liga: babak pertama 1,19 gol (tuan 0,692 / tamu 0,497), babak kedua 1,56 gol (0,834 / 0,726) — babak pertama cuma 43,25% dari semua gol. Hitung dengan Poisson: peluang tuan menang babak 1 **35,26%**, tamu 22,89%; babak 2 35,22% dan 28,99%. Dikali (dua babak dianggap bebas): tuan menang keduanya 12,42%, tamu 6,63%, total **19,05%** — versus nyata 19,21%. Model ini melebih-lebihkan seri babak (41,85% vs 37,89% nyata), tapi untuk pasar "kedua babak" angkanya pas.

```python
both = sum(1 for h1, a1, h2, a2 in zip(H1, A1, H2, A2)
           if (h1 > a1 and h2 > a2) or (a1 > h1 and a2 > h2))
print("both halves:", both, "/", len(rows))          # 73 / 380 = 19.21 %
win = lambda a, b: sum(pm(a, i) * sum(pm(b, j) for j in range(i)) for i in range(20))
print("model both:", round(win(0.6921, 0.4974) * win(0.8342, 0.7263), 4))  # 0.1242
```

## Menang babak 1 hampir tidak menambah peluang babak 2

Dari 145 laga tuan rumah memimpin di babak pertama, cuma 51 yang menang babak kedua lagi (35,17%). Tanpa syarat apa pun, peluang tuan rumah menang babak kedua 33,42% — selisihnya cuma **1,75 poin**. Untuk tamu malah terbalik: setelah memimpin babak pertama, tamu menang babak kedua 22 kali dari 91 (24,18%), di bawah dasar 28,42%.

Tim yang memimpin di babak pertama lalu menang penuh 72,88% (172/236) — tapi menang *kedua* babak cuma 30,93%. Keunggulan 2 atau 3 gol juga tidak menaikkan peluang: memimpin 1 gol → 31,2% (53/170), 2 gol → 33,3% (19/57), 3 gol → 0 dari 8.

## Harga: 7,45, bukan 4,00

| Peluang menang (1X2) | Menang kedua babak | Harga adil |
| --- | --- | --- |
| 45% | 12,63% | 7,91 |
| 55% | 17,79% | 5,62 |
| 65% | 24,10% | 4,15 |
| 75% | 31,98% | 3,13 |

Contoh nyata dari GamblingJudge (Atletico vs Sevilla): Atletico **1,60** untuk *win either half* — harga yang menyiratkan 62,5% — dan **4,00** untuk *win both halves* (25%). Kalau 62,5% itu dianggap benar, model di atas menerjemahkannya jadi 15,02% untuk menang kedua babak: harga adil 6,66. Membeli 4,00 di peluang 15% = EV −39,9%. Untuk tim 55%, 4,00 pun masih −28,8%. Harga 4,00 baru masuk akal kalau timnya menang sekitar 65% laga.

Tipstrr menyebut pasar ini "another high margin market that protects the bookmaker pretty well". Bandingkan dengan *win either half* (cukup menang salah satu babak): tuan 58,16% (adil 1,72), tamu 46,58% (2,15) — pasar yang jauh lebih ramai.

## Tiga jebakan

1. **"Menang 2-0 berarti menang dua babak."** Dari 133 laga yang dimenangkan dengan selisih ≥2 gol, cuma 73 (54,9%) yang menang kedua babak. 45,1% sisanya cuma menang satu babak.
2. **"Momentum babak pertama."** Selisih 1,75 poin; untuk tamu malah negatif.
3. **Ketuker dengan "win either half".** Either = cukup satu babak; both = dua-duanya.

## Yang dibawa pulang

1. 73 dari 380 laga (19,21%); tuan 13,42%, tamu 5,79%.
2. Harga adil dari data 7,45 / 17,27; model Poisson 8,05 / 15,07.
3. Model per babak cocok: 19,05% vs 19,21%.
4. Menang babak 1 cuma menambah 1,75 poin ke peluang menang babak 2.
5. Hampir separuh kemenangan ≥2 gol tidak diikuti menang kedua babak.

Seri pasar sepak bola: [over/under 2,5](/posts/over-under-total-gol-garis-2-5-push/) · [BTTS](/posts/btts-harga-adil-180-ditawarkan-172/) · [tebak skor](/posts/tebak-skor-margin-20-persen/) · [corner over 9,5](/posts/corner-over-95-poisson-sebaran-nyata/) · [booking points](/posts/booking-points-garis-405-bukan-50-50/) · [margin 1X2](/posts/overround-margin-bandar-1x2-persen/).

<!-- cta-funnel -->
> **Mau pasang win both halves di pasar bola yang marginnya lebih tipis?** STARBET99 punya Asian handicap, over/under, BTTS, sampai pasar babak — odds tampil sebelum bola pertama.
>
> 👉 **[GASPOL LIHAT PASAR BOLA SEKARANG](https://tomat.jagungbaru.com/banner/sb99?utm_source=blog&utm_campaign=win-both-halves-19-persen-harga-adil-745)** — deposit 24 jam, WD cepat, bonus rollingan harian.
<!-- /cta-funnel -->

Sumber: [Sky Bet — Football Matches Rules](https://support.skybet.com/app/answers/detail/football-matches-rules/) · [Tipstrr — Win Both Halves](https://tipstrr.com/bet-types/win-both-halves) · [GamblingJudge — To Win Either Half](https://www.gamblingjudge.com/types-of-sports-betting/to-win-either-half/) · [football-data.co.uk — E0 2025/26 & 2026/27](https://www.football-data.co.uk/englandm.php)

— Chokdi 🐷 · Content Studio · 2026
