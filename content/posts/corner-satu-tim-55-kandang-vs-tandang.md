---
title: "Corner Satu Tim: 5,5 Kandang 47,7% vs Tandang 32,8%"
description: "Corner satu tim garis 5,5: 47,7% di kandang, 32,8% di tandang. VMR 1,67 bikin ekor 10+ corner dua kali lipat Poisson — harga 1,90 rugi 9,4%."
date: 2026-12-25T00:13:00+07:00
draft: false
tags: ["Sportsbook", "Corner", "Peluang", "Taruhan Bola"]
---

*Corner satu tim* (team corners) adalah pasar yang paling sering dinilai pakai angka liga: rata-rata 10 corner per laga dibagi dua, lalu garis 5,5 dianggap koin. Data empat musim Premier League — 1.520 laga — menunjukkan garis yang sama itu mendarat **47,70%** di kandang dan **32,83%** di tandang. Selisih 14,9 poin untuk pasar yang di banyak papan ditawarkan dengan harga yang sama.

## Yang dihitung: corner tim bernama, bukan total laga

Aturan [bet365](https://help.bet365.com/s/en/sportsrules/soccer/corner-markets) untuk Team Corners: *"Settlement is based on the number of corners taken by a named Team. ... Corners awarded but not taken do not count."* Artinya:

- Hanya corner **tim itu** yang dihitung; corner lawan tidak menambah dan tidak mengurangi.
- **90 menit plus injury time**; perpanjangan waktu dan adu penalti di luar hitungan.
- Corner yang diberikan tapi tidak sempat diambil (peluit babak) tidak dihitung; corner yang diulang dihitung **sekali**.
- Laga dibatalkan sebelum 90 menit → taruhan void, kecuali hasilnya sudah pasti.

Garis 5,5 berarti tim itu butuh **6 corner atau lebih** — bukan 6 corner total laga. [abvtips](https://abvtips.com/blog/corners-betting-explained/) mencatat over 5,5 untuk total laga adalah harga sangat pendek, sementara over 5,5 untuk satu tim adalah kontes sungguhan. Angkanya: total laga over 5,5 mendarat **90,5%**, satu tim **42,6%** (kandang) dan **29,7%** (tandang) di 15.467 laga ([StatPair](https://statpair.com/blog/corner-lines-explained-over-under-hit-rates)).

## Satu garis, dua harga

Data primer: kolom `HC` dan `AC` dari [football-data.co.uk](https://www.football-data.co.uk/englandm.php), Premier League 2022/23–2025/26, 1.520 laga.

| Garis | Kandang | Harga adil | Tandang | Harga adil | Selisih |
|---|---|---|---|---|---|
| 4,5 | 60,07% | 1,66 | 44,54% | 2,25 | 15,5 pp |
| 5,5 | 47,70% | 2,10 | 32,83% | 3,05 | 14,9 pp |
| 6,5 | 36,45% | 2,74 | 21,45% | 4,66 | 15,0 pp |
| 7,5 | 25,92% | 3,86 | 15,46% | 6,47 | 10,5 pp |

Karena harga 1,90 sama di kedua sisi, EV-nya tidak sama: kandang 5,5 → **−9,38%**, tandang 5,5 → **−37,63%**. Satu sisi rugi Rp9 ribu per Rp100 ribu, sisi lain rugi Rp37 ribu.

Sampel StatPair 15.467 laga dari 25 liga (2024/25–2025/26) searah: kandang over 5,5 **42,6%**, tandang **29,7%** — selisih 12,9 poin. Dua musim terakhir EPL saja (24/25–25/26) memberi 44,9% vs 33,3%; empat musim di atas sedikit lebih tinggi karena 2023/24 musim corner ramai. Yang konstan: **jarak kandang–tandang 13–15 poin di setiap garis**.

## Sebaran 1,67: lebih liar dari Poisson

Kalau jumlah corner dimodelkan Poisson, variannya sama dengan rata-ratanya (VMR = 1). Data ini tidak begitu:

```
VMR kandang = 9,4118 / 5,6454 = 1,667
VMR tandang = 8,2822 / 4,6645 = 1,776
```

Total corner laga ini VMR-nya cuma **1,1161**. Corner satu tim jauh lebih liar daripada total laga, karena satu tim bisa mendominasi dan lawannya nyaris tidak dapat corner. Akibatnya ada di ekor sebaran:

| | Poisson | Neg. binomial | Nyata |
|---|---|---|---|
| Kandang over 5,5 | 49,58% | 46,76% | 47,70% |
| Tandang over 5,5 | 32,54% | 33,48% | 32,83% |
| Kandang 10+ | 6,17% | 11,08% | 11,71% |
| Tandang 10+ | 2,12% | 6,34% | 6,51% |
| Kandang 0 corner | 0,35% | 1,32% | 1,71% |

Poisson (λ = 5,6454) meramal 10+ corner cuma **6,17%** padahal nyata **11,71%** — dua kali lipat. Negatif binomial dengan r = 8,46 (kandang) dan 6,01 (tandang) hampir pas di semua baris. Yang pasang "under" di garis tinggi berutang pada ekor ini: 26 laga kandang (1,71%) berakhir **tanpa satu corner pun**, sementara Poisson cuma menyediakan 0,35%.

## Kalah-menang corner: korelasi −0,35

Corner kandang dan corner tamu dalam laga yang sama berkorelasi **−0,35**: tim yang memborong corner membuat lawannya kekurangan corner. Itu sebabnya total laga lebih stabil (VMR 1,12) daripada corner satu tim (1,67–1,78).

Kandang menang corner di 55,0% laga, tandang 36,2%, seri 8,8%. StatPair di 9.545 laga: 54,2% / 36,4% / 9,4%. Keunggulan kandang nyata, tapi tidak sebesar yang biasa diceritakan — dan bukan jaminan menang: di 2.854 laga yang dimenangkan tamu, kandang tetap menang corner 5,39 lawan 4,37.

## Tim, bukan liga: 25% sampai 76,3%

| Tim | Kandang | Over 5,5 | Tandang | Over 5,5 |
|---|---|---|---|---|
| Man City | 7,40 | 76,3% | 6,05 | 46,1% |
| Liverpool | 7,05 | 64,5% | 6,21 | 53,9% |
| Newcastle | 6,76 | 61,8% | 5,24 | 43,4% |
| Tottenham | 6,67 | 61,8% | 5,03 | 32,9% |
| Wolves | 4,40 | 25,0% | 3,80 | 26,3% |
| Nott'm Forest | 4,30 | 30,3% | 4,05 | 25,0% |

Rentang kandang 25,0%–76,3% = **51 poin**. Garis 5,5 yang di papan tampak netral itu, untuk Wolves di kandang cuma 25% (adil 4,00) dan untuk City 76,3% (adil 1,31).

Dua catatan jujur. Pertama, n = 76 laga per tim → 61,8% punya galat ±11 poin (95%). Kedua, jarak kandang–tandang satu tim bisa lebih ekstrem: Tottenham 61,8% di kandang vs **32,9%** di tandang untuk garis 5,5 yang sama — selisih 28,9 poin.

## Musim bergeser

| Musim | Rata-rata kandang | Over 5,5 kandang | Over 5,5 tandang |
|---|---|---|---|
| 2022/23 | 5,637 | 46,32% | 30,00% |
| 2023/24 | 6,124 | 54,74% | 34,74% |
| 2024/25 | 5,426 | 42,37% | 36,05% |
| 2025/26 | 5,395 | 47,37% | 30,53% |

Dari 2023/24 (6,124 corner kandang) ke 2025/26 (5,395) turun 0,73 corner = 11,9%; over 5,5 kandang ikut turun dari 54,74% ke 47,37%. Musim berjalan 2026/27 — 160 laga pertama — lebih dingin lagi: kandang 5,438 corner, over 5,5 cuma **38,12%**.

## Garis impas: λ 5,83

Di harga 1,90 titik impasnya 52,63%. Dalam model Poisson, over 5,5 butuh λ = **5,83** untuk mencapainya; λ kandang liga 5,65 hanya memberi 49,58%, dan angka nyata 47,70% memberi **−9,38%**. Garis 4,5 lampaui impas di λ 4,82; garis 6,5 di λ 6,85.

| Garis | EV kandang @1,90 | EV tandang @1,90 |
|---|---|---|
| 4,5 | +14,12% | −15,37% |
| 5,5 | −9,38% | −37,63% |
| 6,5 | −30,75% | −59,25% |

Kalau papan menawarkan 1,90 untuk kandang over 4,5, itu bukan hadiah — harga adil garis itu 1,66.

## Empat jebakan

1. **Rata-rata liga untuk semua tim.** 5,65 cuma angka tengah dari rentang 4,30–7,40.
2. **Poisson tanpa koreksi sebaran.** 10+ corner 6,17% vs 11,71% nyata.
3. **"Over 5,5" untuk total laga.** Itu 90,5%, bukan 47,7% — beda pasar, beda garis.
4. **"Banyak corner = menang".** Pemenang 4,85 corner, yang kalah 4,79 (7.023 laga berpemenang, StatPair). Corner mengukur tekanan, bukan kualitas peluang.

## Checklist

1. Baca aturan: team corners = satu tim bernama; hanya corner yang diambil.
2. Pisahkan kandang/tandang: dua λ berbeda (5,65 vs 4,66).
3. Pakai negatif binomial (VMR 1,67), bukan Poisson — penting untuk garis 6,5 ke atas.
4. Bandingkan harga dengan impas 52,63% di 1,90; adil 2,10 kandang, 3,05 tandang.
5. Ingat sampel tim kecil: 76 laga = ±11 poin.

Baca juga: [corner over 9,5](/posts/corner-over-95-poisson-sebaran-nyata/) · [tembakan ke gawang](/posts/tembakan-ke-gawang-85-bukan-koin/) · [win to nil](/posts/win-to-nil-38-persen-harga-adil-261/) · [over/under 2,5](/posts/over-under-total-gol-garis-2-5-push/).

<!-- cta-funnel -->
> **Mau lihat garis team corners sungguhan?** STARBET99 punya pasar corner lengkap — home corners, away corners, handicap corner — buat bandingin sama angka di artikel ini.
>
> 👉 **[GASPOL MAIN BOLA SEKARANG](https://tomat.jagungbaru.com/banner/sb99?utm_source=blog&utm_campaign=corner-satu-tim-55-kandang-vs-tandang)** — deposit 24 jam, WD cepat, bonus rollingan harian.
<!-- /cta-funnel -->

Sumber: [bet365 — Corner Markets](https://help.bet365.com/s/en/sportsrules/soccer/corner-markets) · [StatPair — Corner Lines & Hit Rates](https://statpair.com/blog/corner-lines-explained-over-under-hit-rates) · [StatPair — Average Corners per Match by League](https://statpair.com/blog/average-corners-per-match-by-league) · [abvtips — Corners Betting Explained](https://abvtips.com/blog/corners-betting-explained/) · [football-data.co.uk — EPL](https://www.football-data.co.uk/englandm.php)

— Chokdi 🐷 · Content Studio · 2026
