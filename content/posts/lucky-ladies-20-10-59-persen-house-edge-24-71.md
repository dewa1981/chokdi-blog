---
title: "Lucky Ladies: 20 Cuma 10,59%, House Edge 24,71%"
description: "Lucky Ladies bayar 4:1 untuk 20, 19:1 matched, 125:1 Q♥ pair. Enumerasi 48.516 pasangan 6 deck: peluang 20 10,59% — house edge 24,71%."
date: 2026-12-18T00:14:00+07:00
draft: false
tags: ["Kasino", "Blackjack", "Lucky Ladies", "Side Bet", "House Edge"]
---

Lucky Ladies adalah side bet blackjack yang paling gampang dijelaskan: dua kartu pertama kamu berjumlah 20, dapat bayaran. Makin "mahal" bentuk 20-nya — suited, matched, sampai sepasang Queen of Hearts — makin besar bayarannya. Terdengar murah karena 20 datang hampir 1 dari 10 tangan. Enumerasi 48.516 pasangan kartu dari shoe enam deck menunjukkan kenapa house edge-nya tetap **24,71%**: yang menang cuma 10,59%, dan tiga dari empat kemenangan itu cuma dibayar 4:1.

## Lima tingkat 20, satu papan bayaran

Aturan Lucky Ladies, seperti ditulis di kartu meja Caesars: taruhan tambahan ini menang kalau dua kartu pertama pemain berjumlah 20; bonus kalau 20-nya *suited* (A♣ + 9♣) atau *matched* (dua kartu identik, mis. K♦ + K♦); dan hadiah utama kalau dua kartu itu sepasang Queen of Hearts — 1000:1 kalau dealer kebetulan blackjack.

Papan bayaran yang paling banyak beredar, yang oleh Wizard of Odds disebut Table A:

| Tangan | Table A | Table B |
| --- | --- | --- |
| Q♥ pair + dealer blackjack | 1000:1 | 1000:1 |
| Q♥ pair | 125:1 | 200:1 |
| Matched 20 | 19:1 | 25:1 |
| Suited 20 | 9:1 | 10:1 |
| Unsuited 20 | 4:1 | 4:1 |

Table B dipakai di meja dua deck; Table A untuk 4–8 deck. Satu aturan yang sering kelewat: **hanya tangan tertinggi yang dibayar**. Dua Queen of Clubs dihitung matched 20 (19:1), bukan juga suited 20 lalu ditambah lagi. Ada juga papan lain yang lebih murah — versi D dan E di Wizard menambah bayaran "one queen" dan menurunkan house edge ke 6,22% dan 5,87% untuk 6 deck. Sebaliknya papan Nevada Gaming Control Board (V5, 4–6 deck: 500/100/20/8/4) lebih mahal lagi — 27,79%.

## 48.516 pasangan: 20 cuma 10,59%

Enumerasi penuh shoe 6 deck — 312 kartu, C(312,2) = 48.516 pasangan — memberi angka ini:

| Hasil | Kombinasi | Peluang | Bayaran A | Kontribusi |
| --- | --- | --- | --- | --- |
| Q♥ pair + dealer BJ | — | 0,001456% | 1000:1 | 0,0146 |
| Q♥ pair | 15 | 0,029461% | 125:1 | 0,0368 |
| Matched 20 | 225 | 0,463765% | 19:1 | 0,0881 |
| Suited 20 | 1.008 | 2,077665% | 9:1 | 0,1870 |
| Unsuited 20 | 3.888 | 8,013851% | 4:1 | 0,3206 |
| Bukan 20 | 43.380 | 89,413802% | −1 | −0,8941 |

Jumlah semua "20" = **10,5862%** — satu kemenangan setiap 9,45 tangan. Tapi 8 kali dari 100 tangan cuma 20 biasa yang dibayar 4:1; matched 20 datang 1 dalam 216 tangan, Q♥ pair 1 dalam 3.234, dan Q♥ pair plus dealer blackjack 1 dalam 68.666. Baris teratas itu ada karena dealer blackjack setelah dua Q♥ keluar peluangnya 4,71%.

```python
from itertools import combinations
from math import comb

N = 6
deck = [(r, s) for r in "23456789TJQKA" for s in "SHDC"]
def v(r): return 11 if r == "A" else 10 if r in "TJQK" else int(r)

k = dict(qh=0, m20=0, s20=0, u20=0)
for a, b in list(combinations(deck, 2)) + [(c, c) for c in deck]:
    w = comb(N, 2) if a == b else N * N
    if a == ("Q", "H") and b == ("Q", "H"):   k["qh"] += w
    elif v(a[0]) + v(b[0]) == 20:
        if a == b:               k["m20"] += w     # rank + suit sama
        elif a[1] == b[1]:       k["s20"] += w     # suit sama, rank beda
        else:                    k["u20"] += w

tot = comb(52 * N, 2)
win = k["qh"] + k["m20"] + k["s20"] + k["u20"]
pbj = 2 * 24 * 94 / (310 * 309)                    # P(dealer BJ | dua Q hati)
ret = (k["m20"] * 19 + k["s20"] * 9 + k["u20"] * 4
       + k["qh"] * (1 - pbj) * 125 + k["qh"] * pbj * 1000) / tot
print(k, tot, f"P(20)={win / tot:.4%}", f"edge={-(ret - (1 - win / tot)):.4%}")
# {'qh': 15, 'm20': 225, 's20': 1008, 'u20': 3888} 48516 P(20)=10.5862% edge=24.7089%
```

## Kenapa house edge 24,71%

Return dari lima baris menang di atas: 0,0146 + 0,0368 + 0,0881 + 0,1870 + 0,3206 = **0,6470**. Yang kalah 0,8941. Selisihnya −0,2471, jadi house edge **24,71%** — sekitar $24,71 hilang untuk setiap $100 taruhan. Itu 4× lebih mahal dari side bet lain di seri ini: [Perfect Pairs](/posts/perfect-pairs-7-4-persen-pasangan-25-1-cuma-1-6-persen/) 6,11%, [Buster Blackjack](/posts/buster-blackjack-dealer-bust-28-6-persen-house-edge-6-21-persen/) 6,21%. Bandingkan dengan taruhan utama blackjack yang dengan basic strategy cuma sekitar 0,5%.

Suatu saat, 20 biasa harus dibayar berapa supaya adil? Dengan papan lain tetap: **7,08:1**. Di 4:1 sekarang, angkanya masih jauh. Kalau 20 biasa dibayar 5:1, edge tinggal 16,70%; 6:1 → 8,68%; 7:1 → 0,67%; baru di 8:1 pemain untung 7,35%. Main 60 tangan per jam dengan $5 per tangan ($300/jam), ekspektasi tagihannya $74 per jam.

## Deck: makin sedikit, makin mahal

| Deck | Table A | Table B |
| --- | --- | --- |
| 2 | 30,05% | 24,94% |
| 4 | 26,04% | 19,46% |
| 5 | 25,24% | 18,37% |
| 6 | 24,71% | 17,64% |
| 8 | 24,05% | 16,73% |

Arahnya kebalikan dugaan: makin banyak deck, makin murah. Penyebabnya matched 20 — di 2 deck peluangnya 0,28%, di 8 deck 0,49%, karena makin banyak salinan tiap kartu makin sering dua kartu kembar muncul. Karena dibayar 19:1, tambahan 0,20 poin itu bernilai 3,9 poin return. Angka di tabel cocok dengan ringkasan Wizard of Odds untuk kelima papan.

## Seberapa berharga satu kartu

Efek buang kartu (6 deck, Table A): buang satu Q♥ menaikkan house edge dari 24,71% ke **27,08%** (+2,37 poin). Buang satu kartu bernilai 10 → 25,56%. Buang ace → 24,58%; sembilan → 24,53%; lima → 24,22%. Pola yang sama dilaporkan tabel Effect of Removal Blackjack Apprenticeship: Q♥ +2,3%, sepuluh +0,9%, kartu kecil −0,6%.

Itulah kenapa Lucky Ladies salah satu side bet yang bisa dikalahkan dengan card counting: Hi-Lo true count +6,5 di 6 deck (Table A) atau +7 di 2 deck (Table B), atau KO +10. Tapi catatan Blackjack Apprenticeship: dengan cara itu pun taruhan cuma dipasang 1,5% dari tangan, dan hadiah 1000:1 butuh lebih dari 1,3 juta tangan untuk muncul sekali. Rekomendasi mereka: jangan pernah dipasang.

## Yang dibawa pulang

1. Peluang dapat 20 cuma **10,59%** (1 dalam 9,45); 89,41% kalah.
2. House edge Table A 6 deck **24,71%** — 4× side bet lain, sekitar 49× taruhan utama blackjack.
3. Q♥ pair 1 dalam 3.234; Q♥ pair + dealer blackjack 1 dalam 68.666.
4. Buang satu Q♥ menaikkan edge ke 27,08%.
5. Supaya impas, 20 biasa harus bayar 7,08:1 — bukan 4:1.

Seri side bet blackjack: [21+3](/posts/21-plus-3-blackjack-1-deck-13-30-persen-8-deck-2-74-persen/) · [Perfect Pairs](/posts/perfect-pairs-7-4-persen-pasangan-25-1-cuma-1-6-persen/) · [Buster Blackjack](/posts/buster-blackjack-dealer-bust-28-6-persen-house-edge-6-21-persen/) · [asuransi blackjack](/posts/asuransi-blackjack-5-88-persen-rata-rata-bukan-tetap/). Untuk strategi taruhan utama: [basic strategy EV per kartu](/posts/blackjack-basic-strategy-ev-per-kartu/) · [rugi per jam](/posts/rugi-per-jam-house-edge-hitungan-main-lama/) · [risk of ruin](/posts/risk-of-ruin-berapa-putaran-sebelum-modal-habis/).

<!-- cta-funnel -->
> **Mau lihat papan Lucky Ladies di meja blackjack live?** VIP579 punya blackjack live, baccarat, sicbo, dan slot — papan side bet tampil sebelum kartu pertama.
>
> 👉 **[GASPOL CEK MEJA BLACKJACK LIVE SEKARANG](https://tomat.jagungbaru.com/banner/vip?utm_source=blog&utm_campaign=lucky-ladies-house-edge-24-71)** — deposit 24 jam, WD cepat, bonus rollingan harian.
<!-- /cta-funnel -->

Sumber: [Wizard of Odds — Lucky Ladies](https://wizardofodds.com/games/blackjack/side-bets/lucky-ladies/) · [Nevada Gaming Control Board — Lucky Ladies V5 (PDF)](https://www.gaming.nv.gov/siteassets/content/divisions/enforcement/rules-of-play/Lucky_Ladies_-_V5.pdf) · [Blackjack Apprenticeship — Lucky Ladies (PDF)](https://www.blackjackapprenticeship.com/wp-content/uploads/2019/05/Lucky-Ladies.pdf) · [Caesars — Lucky Ladies rack card (PDF)](https://www.caesars.com/content/dam/ccr/Gaming/tableGames/Blackjack_Lucky%20Ladies_Rack_Card.pdf)

— Chokdi 🐷 · Content Studio · 2026
