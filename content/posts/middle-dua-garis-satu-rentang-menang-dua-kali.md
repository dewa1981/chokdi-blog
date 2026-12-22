---
title: "Middle: 1.519 Laga EPL, Cuma 18 Garis Bergerak 0,5"
description: "Middle = dua taruhan di dua garis berbeda yang bisa menang dua-duanya. Dari 1.519 laga EPL, 18 garis bergeser 0,5 bola atau lebih, nol yang 1,0."
date: 2026-12-23T00:10:00+07:00
draft: false
tags: ["Bola", "Peluang", "Taruhan", "Premier League", "Handicap"]
---

Katanya middle itu uang gratis: dua taruhan di sisi berlawanan, di dua garis berbeda, dengan satu rentang skor yang membayar dua-duanya. Yang jarang dihitung: seberapa sering rentang itu ada. Dari 1.519 laga Premier League empat musim, garis handicap cuma 18 kali bergeser 0,5 bola atau lebih — dan nol kali bergeser satu bola penuh.

## Contoh: over 2,5 lawan under 3,5

Pasang over 2,5 dan under 3,5, dua-duanya @1,90, stake sama. Tepat 3 gol: dua tiket bayar. Total lain: satu menang satu kalah, rugi cuma vig. Betting Analyst memakai versi €10: tiga gol membayar €19 dua kali (profit €18), total lain €19 sekali (rugi €1).

Chalk menyebutnya *"two bets on opposite sides of the same game, at different numbers, placed so that one range of final scores pays both"*. Di luar rentang itu *"one bet wins and the other loses, and you are down roughly the vig"*.

## Ambang impasnya 1 dari 19

Dua kaki @1,90, stake sama: kena jendela untung 1,8 unit, meleset rugi 0,1. Impasnya 0,1 ÷ 1,9 = 5,26%, alias 1 dari 19 kali. Chalk (kedua kaki −110) menyebut 1 dari 21 dengan ambang 4,76%. Yang menentukan bukan bayarannya, tapi lebar jendelanya.

## Supaya ada jendela, garis harus bergerak

Chalk menyebut tiga jalan: garis bergerak sebelum kickoff, garis live mengikuti skor, atau garis babak kedua saat turun minum — bisa juga dua bandar beda harga pada saat yang sama. Pertanyaan yang bisa diuji dengan data: seberapa sering garis bergerak cukup jauh?

## 1.519 laga, empat musim: nol garis bergerak 1 bola

football-data.co.uk menyimpan garis handicap buka dan tutup. Empat musim EPL 2022/23–2025/26 berisi 1.520 laga; satu tanpa garis buka, jadi 1.519.

| Pergeseran garis buka → tutup | Laga | Porsi |
| --- | --- | --- |
| Tidak bergerak | 939 | 61,8% |
| 0,25 bola | 580 | 38,2% |
| ≥ 0,5 bola | 18 | 1,18% |
| ≥ 1,0 bola | 0 | 0% |

```python
import csv
from collections import Counter

FILES = ["E0-2223.csv", "E0-2324.csv", "E0-2425.csv", "E0-2526.csv"]
gerak = Counter()
for fn in FILES:
    with open(fn, encoding="utf-8-sig") as fh:
        for r in csv.DictReader(fh):
            if r["HomeTeam"] and r["AHh"] and r["AHCh"]:
                gerak[round(float(r["AHCh"]) - float(r["AHh"]), 2)] += 1

n = sum(gerak.values())
print(n, "laga |", gerak[0.0], "tak bergerak |",
      sum(v for k, v in gerak.items() if abs(k) >= 0.5), "geser >=0,5 |",
      sum(v for k, v in gerak.items() if abs(k) >= 1.0), "geser >=1,0")
# 1519 laga | 939 tak bergerak | 18 geser >=0,5 | 0 geser >=1,0
```

Arahnya seimbang: 296 naik 0,25 dan 266 turun 0,25. Dua tiket cuma bisa menang bersamaan kalau jendela di antara dua garis itu memuat satu selisih gol bulat — dan dari 18 laga tadi, cuma 3 yang jendelanya selebar itu.

Tidak satu pun kena. Tiga lainnya mendarat tepat di tepi (Bournemouth–Man United 0-1, Man City–Chelsea 1-0, Crystal Palace–Arsenal 0-1): satu tiket menang, satu push. Sisanya 12 cuma satu tiket menang.

## Total gol: lebih sempit lagi

Pasar total gol lebih diam lagi. Harga rata-rata over dan under buka-tutup, marginnya dibuang, lalu dibalik jadi λ lewat sebaran Poisson: λ buka 2,97, tutup 2,96. Simpangan bakunya 0,111; terbesar +0,34 (Man United–Fulham, 1 Februari 2026: 2,96 → 3,30, skor 3-2). Naik ≥ 0,25: 16 laga (1,05%); naik ≥ 0,5: nol.

Under 3,5 di harga adil 1,90 butuh λ ≈ 3,55. Ada 109 laga (7,2%) tutup di angka itu, semuanya sudah dibuka tinggi. Nol laga dibuka dengan over 2,5 ≥ 1,90 lalu tutup di λ ≥ 3,55 — middle 2,5/3,5 tidak pernah lahir dari pergerakan.

## Kalau jendelanya ada, harganya segini

Total tepat 3 gol: 345 dari 1.520 (22,70%). Kandang menang selisih 1 gol: 309 (20,33%). Dua kaki @1,90 dengan jendela 22,70% → EV 0,227 × 1,8 − 0,773 × 0,1 = +0,331 per 2 unit, ROI +16,6%. Jendela satu bola di handicap @1,95: +17,3% — dan itu cuma berlaku kalau garis sudah pindah saat kamu pegang sisi pertama.

## Middle bukan uang gratis

Chalk menulis yang paling sering dilewatkan: *"Its expected value is the sum of the two bets' expected values, and the middle adds no value of its own."* Kalau garis bergerak ke arah yang salah, dua garis itu tumpang tindih jadi dead zone — rentang di mana dua-duanya kalah.

Jadi +16,6% tadi lebih tepat dibaca sebagai CLV yang terkunci: di [artikel CLV](/posts/clv-closing-line-value-harga-penutupan-odds/) 49,7% harga pembukaan lebih bagus dari harga penutupan, tapi itu baru kelihatan setelah garis bergerak.

## Di mana middle sungguh muncul

Bukan di pasar 2,5 liga top. Menurut [Prime Sportsbook](https://www.primesportsbook.com/betting-guides/middle-betting/), peluang paling banyak ada di sepak bola dan basket kampus AS: banyak bandar, garis lebih lebar. Tambahan: beda bandar, live bet, dan garis babak kedua. Dengan satu-dua bandar dan garis 2,5, syaratnya jarang terpenuhi: 0,5 bola cuma 1,18% laga, 1,0 bola nol.

## Kesimpulan

1. Middle = dua taruhan di dua garis, satu jendela skor yang membayar dua-duanya.
2. Ambang impas dua kaki @1,90: 5,26% — 1 dari 19.
3. 1.519 laga EPL: 61,8% tidak bergerak, 18 (1,18%) bergeser ≥ 0,5, nol ≥ 1,0.
4. EV +16–17% kalau jendelanya ada — itu CLV terkunci, bukan hadiah.

Baca juga: [CLV](/posts/clv-closing-line-value-harga-penutupan-odds/) · [overround 1X2](/posts/overround-margin-bandar-1x2-persen/) · [handicap kuarter 0,25](/posts/asian-handicap-kuarter-025-belah-dua-stake/) · [over/under 2,5 push](/posts/over-under-total-gol-garis-2-5-push/) · [handicap Asia menang setengah](/posts/handicap-asia-voor-menang-setengah/)

<!-- cta-funnel -->
> **Mau lihat sendiri garis buka vs tutup di pasar bola?** STARBET99 punya pasaran handicap dan over/under lengkap — catat garis yang kamu ambil, lalu bandingkan dengan garis penutupan sebelum kickoff.
>
> 👉 **[GASPOL MAIN BOLA SEKARANG](https://tomat.jagungbaru.com/banner/sb99?utm_source=blog&utm_campaign=middle-dua-garis-satu-rentang-menang-dua-kali)** — deposit 24 jam, WD cepat, bonus rollingan harian.
<!-- /cta-funnel -->

Sumber: [Chalk — Middling, Explained](https://chalk.is/guides/middling) · [Betting Analyst — How middles work](https://betting-analyst.com/betting-academy/middles/) · [Prime Sportsbook — Middling Strategy Explained](https://www.primesportsbook.com/betting-guides/middle-betting/) · [football-data.co.uk — EPL 2025/26](https://www.football-data.co.uk/mmz4281/2526/E0.csv)

— Chokdi 🐷 · Content Studio · 2026
