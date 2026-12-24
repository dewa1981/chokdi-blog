---
title: "Race to 2 Gol: 30,59% Laga Tanpa Pemenang"
description: "Empat musim Premier League: 30,59% laga tak pernah sampai 2 gol. Harga adil race to 2 gol 2,50/3,41/3,27 dan margin tersembunyi 24% di pasar dua pilihan."
date: 2026-12-24T12:14:00+07:00
draft: false
tags: ["Sportsbook", "Race to 2 Gol", "Peluang", "Taruhan Bola"]
---

*Race to 2 goals* terdengar seperti cara lain bertanya siapa yang menang. Bukan. Pasar ini selesai begitu satu tim mencetak gol keduanya, dan di 1.520 laga Premier League empat musim (2022/23–2025/26) **30,59%** pertandingan berakhir tanpa satu pun tim sampai ke dua gol. Hampir sepertiga tiket hangus tanpa perlu ada yang kalah telak.

## Pasar tiga pilihan yang selesai lebih awal

Aturan [William Hill](https://help.williamhill.com/hc/en-gb/articles/28860648769565--Other-Football-Rules) tegas: *"If the specified number of goals aren't scored, the winning selection in the market will be neither team."* Jadi ada tiga pilihan — tuan rumah, tamu, dan *neither* — dan yang ketiga paling sering dilupakan. Pasar selesai di 90 menit plus injury time, perpanjangan waktu tidak dihitung. Gol bunuh diri dihitung untuk tim yang diuntungkan ([FootyMetrics](https://www.footymetrics.com/learn/first-team-to-score-race-to)). Race to 3 gol dan race to 3/5/7/9 corner memakai struktur sama.

Di hoki, *neither* dilempar ke **+1600** ([BettingPros](https://www.bettingpros.com/articles/what-are-race-to-bets/), contoh NHL). Di bola, *neither* bukan langka: 30,59%, harga adil 3,27.

## Bukan pertanyaan "siapa menang"

Kalau tandang unggul 2-0 lalu tuan rumah bangkit menang 3-2, tandang tetap menang race — dia yang duluan menyentuh dua gol. Dari 1.154 laga yang punya pemenang, pemenang race cuma beda dengan pemenang laga di **3,21%**. Hampir selalu sama, tapi harganya beda jauh karena 30,59% laga tidak menghasilkan pemenang sama sekali.

| Pasar | Tuan rumah | Tamu | Seri / tanpa pemenang |
|---|---|---|---|
| 1X2 | 44,47% (2,25) | 31,45% (3,18) | 24,08% (4,15) |
| Race to 2 | 40,08% (2,50) | 29,33% (3,41) | 30,59% (3,27) |

Pasar race memindahkan massa seri ke *neither*: selisih 6,51 poin itu laga 1-0 dan 0-1 yang di 1X2 masuk kemenangan tipis.

## Tiga gol pertama sudah menentukan

Untuk target dua gol, pemenang race sudah pasti begitu tiga gol pertama masuk: dari tiga gol, satu tim mesti punya minimal dua. Tersisa satu kemungkinan lain — total gol cuma dua dan keduanya milik satu tim (2-0 atau 0-2). Dengan λh dan λa (gol harapan tuan rumah dan tamu) serta p = λh/(λh+λa):

```python
from math import exp

def race2(lh, la):
    s = lh + la
    p = lh / s
    n3 = 1 - exp(-s) * (1 + s + s**2 / 2)          # P(total gol >= 3)
    home = n3 * p**2 * (3 - 2*p) + exp(-s) * lh**2 / 2
    away = n3 * (1-p)**2 * (1 + 2*p) + exp(-s) * la**2 / 2
    return home, away, 1 - home - away

for lh, la in [(1.6184, 1.3355), (1.3, 1.3), (2.1, 0.8)]:
    h, a, n = race2(lh, la)
    print(f"{lh:.4f}/{la:.4f} -> {h:.4f} {a:.4f} {n:.4f}")
```

Uji angka liga: λh 1,6184 dan λa 1,3355 → p 0,5479, P(N≥3) 0,5664, jadi 0,3238 + 0,0683 = **0,3920**.

## Model vs data: selisih 1,29 poin

Model Poisson di atas memberi 39,20% / 28,91% / 31,88%. Data 1.520 laga memberi 40,08% / 29,33% / 30,59%. Model melebih-lebihkan *neither* 1,29 poin, sejalan dengan sebaran gol nyata yang sedikit lebih lebar daripada Poisson (VMR gol 1,04 seperti dikutip di [artikel corner](/posts/corner-over-95-poisson-sebaran-nyata/)). Cek: total 2 gol atau kurang 42,76% di data, 43,37% di model.

| Target | Tuan rumah | Tamu | Neither | Adil (H / A / N) |
|---|---|---|---|---|
| 1 gol | 51,70% | 43,23% | 5,07% | 1,93 / 2,31 / 19,74 |
| 2 gol | 40,08% | 29,33% | 30,59% | 2,50 / 3,41 / 3,27 |
| 3 gol | 21,57% | 13,29% | 65,13% | 4,64 / 7,52 / 1,54 |
| 4 gol | 8,70% | 5,18% | 86,12% | 11,49 / 19,31 / 1,16 |

## "Neither" bukan taruhan seri

Dari 465 laga yang tak sampai dua gol, cuma 245 yang berakhir seri. Sisanya 220 laga berakhir 1-0 atau 0-1 — ada pemenangnya, tapi tidak ada yang menyentuh dua gol.

| Skor | Laga | Porsi |
|---|---|---|
| 0-0 | 77 | 5,07% |
| 1-0 | 119 | 7,83% |
| 0-1 | 101 | 6,64% |
| 1-1 | 168 | 11,05% |
| **Total neither** | **465** | **30,59%** |

Kebalikannya juga berlaku: 104 laga 2-2 (6,84%) adalah seri yang **tidak** masuk *neither*, karena kedua tim sudah mencapai dua gol dan race-nya punya pemenang. Di 255 laga kedua tim mencetak dua gol atau lebih (16,78%), urutan gol menentukan: kalau semua urutan sama mungkin, tuan rumah menang 52,61%.

## Di laga seimbang, "neither" jadi pilihan terpendek

Dengan λ 1,3 untuk kedua tim, *neither* 39,29% (adil 2,55) sementara tuan rumah dan tamu masing-masing cuma 30,35% (3,29). Untuk favorit kuat λ 2,1 lawan 0,8: tuan rumah 57,21% (1,75), tamu 12,08% (8,28), *neither* 30,70% (3,26).

## Margin yang tidak kelihatan

Di pasar dua pilihan dengan harga 1,90 (tuan rumah) dan 2,70 (tamu), jumlah peluang tersirat cuma 89,67% — kelihatan seperti bandar murah hati. Hitungan sebenarnya: 0,4008 × 1,90 − 1 = **−23,85%** untuk tuan rumah dan 0,2933 × 2,70 − 1 = **−20,80%** untuk tamu. Yang hilang 30,59% itu bukan kolom kosong, tapi pilihan ketiga yang tidak kamu pasang.

Men-dutch keduanya, modal dibagi supaya bayaran sama, memberi kembali 111,52% — tapi hanya di 69,41% laga. EV-nya 0,6941 × 1,1152 − 1 = **−22,60%**, dan turnover Rp10 juta di harga 1,90 berujung kerugian harapan **Rp2.385.484**. Di pasar tiga pilihan, harga adil 2,50 / 3,41 / 3,27; margin 5% per pilihan memberi 2,38 / 3,25 / 3,11. Break-even di 1,90 butuh 52,63%, angka nyatanya 40,08%.

## Kesimpulan

Race to 2 gol sebenarnya pertanyaan sederhana: seberapa sering laga sampai dua gol? Jawabannya 69,41% — sisanya 30,59% tiket mati tanpa pemenang. Selama bandar memasang tiga pilihan, angka 2,50 / 3,41 / 3,27 itu jujur; masalahnya cuma satu, *neither* hampir selalu diabaikan pembeli. Kalau kamu hanya melihat dua pilihan dan mengira buku 89,67% itu murah, margin yang kamu bayar bukan 10%, tapi 24%.

Baca juga: [win to nil](/posts/win-to-nil-38-persen-harga-adil-261/) · [over/under 2,5](/posts/over-under-total-gol-garis-2-5-push/) · [tebak skor](/posts/tebak-skor-margin-20-persen/) · [HT/FT](/posts/ht-ft-sembilan-kombinasi-margin-20-persen/) · [BTTS](/posts/btts-harga-adil-180-ditawarkan-172/) · [handicap Asia](/posts/handicap-asia-voor-menang-setengah/) · [same game parlay](/posts/same-game-parlay-korelasi-3-leg-dicukur-bandar/) · [corner over 9,5](/posts/corner-over-95-poisson-sebaran-nyata/).

<!-- cta-funnel -->
> **Mau main race to 2 gol dengan harga yang masuk akal?** STARBET99 punya pasar race to goals lengkap — cek dulu angka *neither* sebelum pasang, jangan cuma lihat dua nama tim.
>
> 👉 **[GASPOL MAIN BOLA SEKARANG](https://tomat.jagungbaru.com/banner/sb99?utm_source=blog&utm_campaign=race-to-2-gol-tanpa-pemenang)** — deposit 24 jam, WD cepat, bonus rollingan harian.
<!-- /cta-funnel -->

Sumber: [football-data.co.uk — EPL](https://www.football-data.co.uk/englandm.php) · [William Hill — Other Football Rules](https://help.williamhill.com/hc/en-gb/articles/28860648769565--Other-Football-Rules) · [FootyMetrics — First team to score and race-to markets](https://www.footymetrics.com/learn/first-team-to-score-race-to) · [BettingPros — What are 'Race To' Bets?](https://www.bettingpros.com/articles/what-are-race-to-bets/)

— Chokdi 🐷 · Content Studio · 2026
