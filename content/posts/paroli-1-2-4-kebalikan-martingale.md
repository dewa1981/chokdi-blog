---
title: "Paroli 1-2-4: 11,51% Menang 7 Unit, 88,49% Rugi 1"
description: "Paroli 1-2-4 membalik martingale: gandakan taruhan setelah menang. Di roulette Eropa 11,51% siklus menang 7 unit, 88,49% rugi 1 — EV tetap −2,70%."
date: 2026-12-25T12:13:00+07:00
draft: false
tags: ["Casino", "Roulette", "Sistem Taruhan", "Peluang"]
---

*Paroli* adalah sistem taruhan yang dijual sebagai "kebalikan martingale": taruhan dinaikkan setelah menang, bukan setelah kalah. Urutannya 1-2-4 unit, satu kekalahan mengembalikan taruhan ke satu unit, dan tiga kemenangan beruntun menutup siklus dengan **7 unit** profit. Di roulette Eropa siklus itu selesai **11,51%**; **88,49%** sisanya rugi tepat satu unit. EV-nya **−2,70% per rupiah** — sama dengan pasang datar.

## Aturan 1-2-4: naik setelah menang, reset setelah kalah

[BetWright](https://betwright.com/news/casino/paroli-betting-system) menulis: *"Any loss sends the next stake back to one unit. Three consecutive wins complete the sequence and trigger the same reset."* [DraftKings](https://casino.draftkings.com/roulette-strategy) menyebutnya *"also called the reverse Martingale"*.

- Mulai **1 unit** di taruhan uang genap: merah/hitam, ganjil/genap, 1–18/19–36 — semuanya bayar 1:1.
- Menang → taruhan berikutnya **2 unit**, lalu **4 unit**.
- Kalah di langkah mana pun → kembali ke 1 unit, siklus gagal.
- Tiga menang beruntun → tarik 7 unit, mulai lagi.

Namanya tua: [LiveDealer](https://www.livedealer.org/the-paroli-betting-system/) menelusurinya ke abad ke-16 (*Basset*, Latin *par*). Hanya taruhan 1:1 yang cocok — nomor tunggal punya rumus sendiri.

## Empat jalur akhir satu siklus 1-2-4

| Jalur | Peluang | Net |
| --- | --- | --- |
| Kalah di langkah 1 (L) | 51,35% | −1 unit |
| Menang 1, kalah di langkah 2 (WL) | 24,98% | −1 unit |
| Menang 2, kalah di langkah 3 (WWL) | 12,15% | −1 unit |
| Tiga menang beruntun (WWW) | 11,51% | +7 unit |

Semua jalur gagal berakhir **−1 unit**, bukan −4: kalah 4 unit di langkah tiga sudah ditutup kemenangan 1 dan 2 unit sebelumnya — BetWright: *"the earlier wins reduce the result for the complete attempt to minus one unit."* Peluang tiga menang = (18/37)³ = **11,51%**.

## EV: (2p)ⁿ − 1, dan mengapa hasilnya selalu −2,70%

Ambil p = 18/37 = 0,4865. EV satu siklus n langkah = (2p)ⁿ − 1. Untuk n = 3: (36/37)³ − 1 = **−0,0789 unit**, turnover 1 + 2p + 4p² = **2,92 unit**.

| n langkah | P(menang) | Net | EV/siklus | Turnover | SD/siklus |
| --- | --- | --- | --- | --- | --- |
| 1 (datar) | 48,65% | +1 | −0,0270 | 1,000 | 1,000 |
| 2 (1-2) | 23,67% | +3 | −0,0533 | 1,973 | 1,700 |
| 3 (1-2-4) | 11,51% | +7 | −0,0789 | 2,920 | 2,553 |
| 4 (1-2-4-8) | 5,60% | +15 | −0,1038 | 3,841 | 3,679 |
| 5 (1-2-4-8-16) | 2,72% | +31 | −0,1280 | 4,737 | 5,210 |

EV dibagi turnover selalu 2p − 1 = **−1/37 = −2,70%** untuk semua n: turnover naik 1,000 → 4,737, SD naik 5,2× — yang berubah bentuk, bukan harga. Varian **1-3-2-6** (12 unit kalau empat kali menang, 5,60%) memberi −0,0979 unit pada turnover 3,624 → juga −2,70%.

```python
from fractions import Fraction as F

p = F(18, 37)                                  # merah/hitam di roulette Eropa
for n in range(1, 6):
    ev = (2*p)**n - 1                          # unit per siklus
    turn = sum((2*p)**k for k in range(n))     # unit yang dipertaruhkan
    print(n, f"{float(p**n)*100:.2f}%", f"{float(ev):+.4f}",
          f"{float(turn):.3f}", f"{float(ev/turn)*100:.4f}%")
```

## Simulasi 100 siklus: 36,50% selesai untung

100 siklus 1-2-4: jumlah siklus menang k ~ B(100; 0,1151), rata-rata 11,51, SD 3,19. Profit akhir = 8k − 100 unit, jadi untung butuh k ≥ 13: peluangnya **36,50%**. Sebanyak 51,45% sesi berakhir dengan k ≤ 11 — rugi 4 unit atau lebih.

- Satu siklus rata-rata **1,72 spin**; 100 siklus = **172 spin**.
- Siklus menang datang tiap **8,69 siklus** (≈ 14,97 spin).
- 10 siklus tanpa satu pun menang: **29,43%** (iGaming Times: "about 29%"); 20 siklus: 8,66%.
- Ada tiga kemenangan beruntun di 100 spin: **99,95%**, harapan 11,28 streak. Streak memang datang; yang langka adalah streak yang sedang kamu danai.

## Bandingkan dengan martingale

[Martingale 10 langkah](/posts/roulette-house-edge-martingale/) mencatat EV −0,3056 unit per ronde pada turnover 11,31 unit → **−2,70%** juga. Bedanya distribusi: martingale menang kecil sering lalu rugi besar langka; paroli **rugi kecil sering (88,49%) lalu menang besar langka (11,51%)**.

Risikonya lebih lebar: SD 100 siklus paroli **25,53 unit** vs 300 taruhan datar **17,31 unit** (EV −8,11). Paroli membakar sedikit lebih sedikit (2.919,65 vs 3.000 unit → EV −78,91 vs −81,08) tapi ayunannya 47% lebih lebar.

## Empat jebakan

1. **"Dua menang, yang ketiga lebih mungkin menang."** Spin tanpa ingatan — DraftKings: *"Each spin is independent"*; itu gambler's fallacy.
2. **"Paroli melindungi bankroll."** Yang kecil hanya rugi satu siklus (−1 unit); SD naik 1,000 → 5,210.
3. **"Satu siklus cuma 1 unit."** Turnover 2,92 unit: Rp100.000 × 1.000 siklus = **Rp292,0 juta** berputar, EV **−Rp7,89 juta**.
4. **"Ganti meja, ganti hasil."** EV per unit ikut house edge: roulette AS −5,26% (siklus 3 langkah −14,97%), tebakan 49% → −2,00%, 48% → −4,00%, koin adil 0%.

## Checklist

1. Tetapkan unit dan n sebelum taruhan pertama (n=3 → taruhan terbesar 4 unit; n=5 → 16 unit).
2. Hitung impas: butuh menang 12,50% (1 dari 8); yang tersedia 11,51%.
3. Bandingkan EV per unit yang dipertaruhkan, bukan EV per siklus.
4. Ingat turnover: 100 siklus = 172 spin = 292 unit.
5. Batas rugi dihitung per sesi, bukan per siklus — *"Ten failed attempts still cost ten base units."*

Baca juga: [roulette 0 vs 00](/posts/roulette-0-vs-00-house-edge-270-vs-526/) · [martingale 10 langkah](/posts/roulette-house-edge-martingale/) · [kelly criterion](/posts/kelly-criterion-ukuran-taruhan-bankroll/) · [plinko](/posts/plinko-16-baris-rtp-99-persen/) · [sicbo](/posts/sicbo-216-kombinasi-house-edge/) · [baccarat](/posts/baccarat-banker-vs-player-house-edge/).

<!-- cta-funnel -->
> **Mau coba hitung sendiri di meja sungguhan?** VIP579 punya roulette live dan meja kasino lengkap — bawa kalkulator paroli kamu, bukan harapan.
>
> 👉 **[GASPOL MAIN SEKARANG](https://tomat.jagungbaru.com/banner/vip?utm_source=blog&utm_campaign=paroli-1-2-4-kebalikan-martingale)** — deposit 24 jam, WD cepat, bonus rollingan harian.
<!-- /cta-funnel -->

Sumber: [BetWright — What Is the Paroli Betting System?](https://betwright.com/news/casino/paroli-betting-system) · [DraftKings — Roulette Strategy Explained](https://casino.draftkings.com/roulette-strategy) · [iGaming Times — Paroli System](https://igaming-times.com/glossary/paroli-system) · [LiveDealer — The Paroli Betting System](https://www.livedealer.org/the-paroli-betting-system/)

— Chokdi 🐷 · Content Studio · 2026
