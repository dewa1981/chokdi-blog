---
title: "Double Chance: 1,30 Butuh 76,9% Menang — EPL 2025/26 Cuma 68,6%"
description: "380 laga Premier League 2025/26: 1X menang 70,00%, X2 57,37%, 12 72,63%. Harga adil double chance = 1 ÷ (peluang A + peluang B); menjumlah 1/odds mentah malah membayar margin 5,52%."
date: 2026-12-19T00:13:00+07:00
draft: false
tags: ["Sepak Bola", "Double Chance", "Peluang", "Premier League", "Taruhan"]
---

Double chance (DC) menjual satu tiket untuk dua hasil sekaligus: 1X, X2, atau 12. Karena itu DC terasa seperti versi "aman" dari taruhan menang — dan memang lebih sering menang. Tapi ada dua angka yang gampang tertukar: peluang menangnya, dan harga yang harus dibayar untuk itu. Di odds 1,30 kamu butuh kemenangan **76,9%** hanya untuk balik modal; di 380 laga Premier League 2025/26, tuan rumah cuma menghindari kalah 70,00%.

## Satu tiket, dua hasil, satu yang dikecualikan

Cara termudah membacanya: lihat hasil yang TIDAK dicakup.

| Hasil | 1X | X2 | 12 |
| --- | --- | --- | --- |
| Tuan rumah menang | Menang | Kalah | Menang |
| Seri | Menang | Menang | Kalah |
| Tamu menang | Kalah | Menang | Menang |

**1X** kalah cuma kalau tamu menang; **X2** kalah cuma kalau tuan rumah menang; **12** kalah cuma kalau seri. Semua diselesaikan pada 90 menit plus injury time — extra time dan penalti tidak dihitung.

## Harga adil = 1 ÷ (peluang A + peluang B)

Peluang DC adalah jumlah peluang dua hasil yang dicakupnya. Sumbernya papan 1X2, tapi angkanya harus dinormalkan dulu supaya totalnya 100%.

Contoh Brighton–Fulham: papan 1,91 / 3,60 / 4,00 → total buku 105,13% → peluang rapi 49,80% + 26,42% + 23,78%. Untuk 1X: 49,80 + 26,42 = 76,22% → **harga adil 1,312**.

Kalau iseng menjumlah 1/1,91 + 1/3,60 = 80,13% lalu 1 ÷ 0,8013 = 1,248 — angka itu **4,9% di bawah harga adil**, karena margin 1X2 (5,13% di laga ini) ikut terjumlah. Di 380 laga, rata-rata total buku 105,52% dan rumus mentah itu selalu menghasilkan 0,9478 × harga adil. Artinya: menjumlah odds mentah = membayar margin 1X2 penuh. Ingat juga bahwa pasar DC bisa punya margin sendiri, jadi 1,312 hanyalah harga acuan dari 1X2 — bandingkan dengan yang benar-benar ditawarkan.

```python
h, d, a = 1.91, 3.60, 4.00            # 1X2 Brighton–Fulham
p = [1/h, 1/d, 1/a]; s = sum(p)        # 1.0513 = total buku
fair = 1 / ((p[0] + p[1]) / s)         # 1.312
naive = 1 / (p[0] + p[1])              # 1.248  (margin ikut)
```

## 1,30 butuh 76,9% — bukan "cuma 70%"

| Odds DC | Menang yang dibutuhkan |
| --- | --- |
| 1,10 | 90,91% |
| 1,20 | 83,33% |
| 1,30 | 76,92% |
| 1,40 | 71,43% |
| 1,50 | 66,67% |
| 2,00 | 50,00% |

Angka kolom kanan itu 1 ÷ odds. Di 1,20, lima kemenangan cuma menutup satu kekalahan (5 × 0,20 = 1,00). Di 1,30, satu kekalahan menghapus profit lebih dari tiga kemenangan.

## 380 laga EPL 2025/26

| Pasar | Menang | Porsi | Harga adil (1 ÷ porsi) |
| --- | --- | --- | --- |
| 1X | 266 | 70,00% | 1,429 |
| X2 | 218 | 57,37% | 1,743 |
| 12 | 276 | 72,63% | 1,377 |

Musim 2026/27 sampai 18 Desember (150 laga): 1X 72,00%, X2 58,00%, 12 70,00% — mirip.

Kalau dipecah menurut harga adil 1X:

| Harga adil 1X | Laga | Tersirat | Menang nyata |
| --- | --- | --- | --- |
| 1,00–1,15 | 32 | 90,24% | 90,62% |
| 1,15–1,25 | 65 | 83,45% | 86,15% |
| 1,25–1,40 | 86 | 75,86% | 68,60% |
| 1,40–1,60 | 72 | 67,26% | 70,83% |
| 1,60–2,00 | 69 | 56,25% | 63,77% |
| 2,00+ | 56 | 41,76% | 48,21% |

Kotak 1,25–1,40 menyiratkan 75,86%, tapi tuan rumah cuma 68,60% tidak kalah dari 86 laga. Selisih 7,26 poin itu baru 1,57 standar error (SE ±4,61 poin) — belum cukup disebut celah; poinnya cuma satu: **1,30 bukan tiket pasti**.

## Tiga jebakan lain

1. **"1X + X2 = pasti ada yang menang."** Betul, tapi belum tentu untung. Dengan stake diseimbangkan di harga adil Brighton (Rp60.291 di 1X, Rp39.709 di X2), kalau tidak seri uang kembali cuma Rp79.101 dari Rp100.000 — modal susut 20,9%; kalau seri dua-duanya menang jadi Rp158.201 (+58,2%). Bentuknya sama seperti taruhan seri yang menyamar.
2. **"DC 1X beda dengan AH +0,5."** Hasilnya sama persis: tuan rumah +0,5 = 1X. Harga bisa beda — pasar Asian handicap sering lebih tipis marginnya; cek dua-duanya, ambil yang lebih tinggi.
3. **"12 itu bonus."** 12 adalah taruhan melawan seri. EPL 2025/26 punya 27,37% laga seri; 12 menang 72,63% (adil 1,377). Di harga 1,33, break-even-nya 75,19% → EV −3,4%.

Bandingkan juga dengan **draw no bet**: DNB 1X membayar odds kalau menang, modal kembali kalau seri (harga adil 1,478 untuk Brighton); DC 1X tetap membayar saat seri (1,312). Mana yang lebih baik tergantung penilaianmu atas peluang seri.

## Yang dibawa pulang

1. DC = satu tiket untuk dua hasil; kalah cuma kalau hasil yang dikecualikan terjadi.
2. Harga adil = 1 ÷ (peluang A + peluang B) dari 1X2 yang sudah dinormalkan. Menjumlah 1/odds mentah = membayar margin 1X2 (rata-rata 5,52%).
3. 1,30 butuh 76,92% menang; 1,20 butuh 83,33%.
4. EPL 2025/26: 1X 70,00%, X2 57,37%, 12 72,63%; di kotak harga adil 1,25–1,40 cuma 68,60%.
5. DC 1X = AH +0,5; harga bisa beda — cek dua-duanya.

Seri pasar sepak bola: [draw no bet](/posts/draw-no-bet-73-persen-bukan-peluang-menang/) · [handicap Asia](/posts/handicap-asia-voor-menang-setengah/) · [garis kuarter 0,25](/posts/asian-handicap-kuarter-025-belah-dua-stake/) · [margin 1X2](/posts/overround-margin-bandar-1x2-persen/) · [format odds](/posts/format-odds-desimal-malay-indo-hk/) · [BTTS](/posts/btts-harga-adil-180-ditawarkan-172/) · [HT/FT](/posts/ht-ft-sembilan-kombinasi-margin-20-persen/) · [over/under 2,5](/posts/over-under-total-gol-garis-2-5-push/).

<!-- cta-funnel -->
> **Mau lihat harga 1X dan X2 berdampingan dengan AH +0,5 di pasar bola yang marginnya lebih tipis?** STARBET99 punya 1X2, double chance, sampai Asian handicap 0,5 — semua tampil sebelum kick-off.
>
> 👉 **[GASPOL CEK HARGA 1X vs AH +0,5 SEKARANG](https://tomat.jagungbaru.com/banner/sb99?utm_source=blog&utm_campaign=double-chance-130-butuh-769-persen-menang)** — deposit 24 jam, WD cepat, bonus rollingan harian.
<!-- /cta-funnel -->

Sumber: [GoalIQAI — Double Chance Betting Explained](https://www.goaliqai.com/double-chance-betting-explained-how-the-market-works/) · [BettingStats — Double Chance Betting Explained](https://bettingstats.org/blog/double-chance-betting-explained) · [ABVTips — Double Chance Explained](https://abvtips.com/blog/double-chance-betting-explained/) · [football-data.co.uk — E0 2025/26 & 2026/27](https://www.football-data.co.uk/englandm.php)

— Chokdi 🐷 · Content Studio · 2026
