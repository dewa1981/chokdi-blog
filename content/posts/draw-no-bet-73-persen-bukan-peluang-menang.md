---
title: "Draw No Bet: 73% di Harga Bukan Peluang Menang"
description: "380 laga Premier League 2025/26: 27,37% seri. DNB di harga 1,25–1,50 menyiratkan 73%, padahal timnya cuma menang 47,4%. Harga wajarnya 1 + O_H/O_A."
date: 2026-12-18T18:25:00+07:00
draft: false
tags: ["Sepak Bola", "Draw No Bet", "Asian Handicap", "Peluang", "Premier League", "Taruhan"]
---

Draw No Bet (DNB) dijual sebagai versi "aman" dari taruhan menang: kalau laga berakhir seri, modalmu kembali utuh. Betul. Tapi ada satu angka yang hampir selalu salah dibaca — persentase di odds DNB. Itu **bukan** peluang timmu menang. Dari 380 laga Premier League 2025/26, 104 laga (27,37%) berakhir seri; di rentang harga 1,25–1,50, odds DNB rata-rata menyiratkan 73,06%, padahal tim yang dipegang cuma menang 45 dari 95 laga (47,4%).

## Tiga hasil, satu di antaranya cuma modal balik

Aturan Sky Bet, seperti dikutip On The Ball Bets: *"Draw No Bet removes the option of a draw from a bet."* Kalau seri, stake kembali — tidak menang, tidak kalah. Kalau timmu kalah, uangnya hangus.

Tiga pembeda cepat:

- **Beda dari double chance.** Di double chance seri = menang; di DNB seri = modal kembali (SBO).
- **Waktu penyelesaian.** DNB sepak bola diselesaikan pada 90 menit + injury time, bukan extra time atau penalti.
- **Cuma di pasar tiga arah.** DNB ada karena 1X2 punya kolom seri; di BTTS atau over/under tidak ada.

## Harga wajar: 1 + O_H / O_A

DNB membuang kolom seri lalu menormalkan dua yang tersisa. Hasilnya rumus dari odds 1X2 (O = odds desimal):

- DNB tuan rumah = **1 + O_H / O_A**
- DNB tamu = **1 + O_A / O_H**

| Laga (odds B365) | 1X2 | DNB tuan | DNB tamu | Hedge tuan |
| --- | --- | --- | --- | --- |
| Liverpool–Bournemouth (4-2) | 1,30 / 6,00 / 8,50 | 1,153 | 7,538 | 1,083 |
| Brighton–Fulham (1-1) | 1,91 / 3,60 / 4,00 | 1,478 | 3,094 | 1,379 |
| Sunderland–West Ham (3-0) | 3,25 / 3,40 / 2,25 | 2,444 | 1,692 | 2,294 |
| Wolves–Man City (0-4) | 6,25 / 4,75 / 1,45 | 5,310 | 1,232 | 4,934 |

Cek cepat: peluang tersirat DNB tuan + tamu = **100% persis** (1/1,153 + 1/7,538 = 1,000), sedangkan 1X2 rata-rata berjumlah 105,52% (margin 5,52%). Perhatikan: **odds seri tidak dipakai** — seri cuma mengembalikan uang.

## Bikin sendiri lewat 1X2 bayar dua margin

Kalau tidak ada pasar DNB, Smarkets memberi rumusnya: taruh `TOTAL / O_D` di seri, sisanya di tim → harga setara **(1 − 1/O_D) × O_H** (kolom "Hedge" tabel atas).

```python
h, d, a = 1.91, 3.60, 4.00        # odds 1X2 Brighton–Fulham
fair  = 1 + h/a                   # 1.478  harga wajar
hedge = (1 - 1/d) * h             # 1.379  DIY lewat 1X2
print(round(fair, 3), round(hedge, 3))   # 1.478 1.379
```

Di 380 laga, rumus hedge cuma menghasilkan **93,07%** dari harga wajar — 6,9% lebih rendah, karena odds seri dan odds tuan dua-duanya sudah membawa margin. Dengan Rp 1.000.000 di Brighton: DNB wajar memberi profit Rp 477.500 kalau menang, hedge cuma Rp 379.444 (Rp 277.778 di seri, Rp 722.222 di tuan). ROI satu unit per laga: DNB wajar **−0,59%**, hedge **−5,58%**, 1X2 **−9,24%**.

## 380 laga: 104 seri

| Hasil | Jumlah | Porsi |
| --- | --- | --- |
| Tuan rumah menang | 162 | 42,63% |
| Seri | 104 | 27,37% |
| Tamu menang | 114 | 30,00% |

Musim 2026/27 sampai 18 Desember (150 laga): 45 seri (30,00%). Smarkets menghitung lima musim Premier League 2012/13–2016/17: rata-rata 25% laga seri.

## 73% di harga bukan 73% menang

| Harga DNB tuan | Laga | Tersirat | Menang | Seri | Kalah | Menang (semua laga) |
| --- | --- | --- | --- | --- | --- | --- |
| 1,00–1,25 | 54 | 85,80% | 40 | 9 | 5 | 74,1% |
| 1,25–1,50 | 95 | 73,06% | 45 | 29 | 21 | 47,4% |
| 1,50–1,80 | 64 | 61,19% | 28 | 13 | 23 | 43,8% |
| 1,80–2,20 | 53 | 50,86% | 21 | 18 | 14 | 39,6% |
| 2,20+ | 114 | 32,09% | 28 | 35 | 51 | 24,6% |

Di kotak 1,25–1,50: odds DNB rata-rata menyiratkan 73,06%, tapi timnya cuma menang 45 kali dari 95 (47,4%) — 29 kali seri (modal balik), 21 kali kalah. Angka 73% itu adalah peluang menang **setelah seri dibuang**: 45 / (45 + 21) = 68,2%. Selisih 4,9 poin antara 73,06% dan 68,2% itulah margin bandar.

Catatan: tiap kotak cuma 53–114 laga (SE ROI ±5–10 poin persen) — jangan baca ROI per kotak sebagai hukum alam.

## Empat jebakan

1. **"Maksudnya 73% peluang menang."** Tidak — itu peluang bersyarat (menang kalau tidak seri). Peluang menang tanpa syarat 47,4%.
2. **"DNB = Asian handicap 0, jadi harganya pasti sama."** Hasil akhirnya sama, tapi harganya bisa beda — Asian Handicap Bet mencatat 1,95 (DNB) vs 1,98 (AH 0,0), kadang kebalikannya. Cek dua-duanya, ambil yang tertinggi.
3. **"Seri = menang."** Di DNB seri cuma modal kembali; jangan dihitung sebagai kemenangan waktu menghitung break-even.
4. **"Harga DNB = 1 + O_H/O_A."** Itu harga acuan dari 1X2. Kalau tawaran bandar jatuh di bawah (1 − 1/O_D) × O_H, bikin sendiri lewat 1X2 lebih murah.

## Yang dibawa pulang

1. DNB = menang dapat odds, seri modal balik, kalah hangus.
2. Harga wajar = 1 + O_H/O_A; DIY lewat 1X2 = (1 − 1/O_D) × O_H, rata-rata 6,9% lebih rendah.
3. 104 dari 380 laga (27,37%) seri di Premier League 2025/26; 25% di lima musim sebelumnya.
4. Angka 73% di odds adalah peluang menang *kalau tidak seri*.
5. DNB ≈ Asian handicap 0: sama hasil, harga bisa beda — cek dua-duanya.

Seri pasar sepak bola: [handicap Asia](/posts/handicap-asia-voor-menang-setengah/) · [garis kuarter 0,25](/posts/asian-handicap-kuarter-025-belah-dua-stake/) · [format odds](/posts/format-odds-desimal-malay-indo-hk/) · [margin 1X2](/posts/overround-margin-bandar-1x2-persen/) · [win both halves](/posts/win-both-halves-19-persen-harga-adil-745/) · [BTTS](/posts/btts-harga-adil-180-ditawarkan-172/) · [over/under 2,5](/posts/over-under-total-gol-garis-2-5-push/).

<!-- cta-funnel -->
> **Mau lihat DNB dan Asian handicap 0 berdampingan di pasar bola yang marginnya lebih tipis?** STARBET99 punya 1X2, DNB, AH 0, sampai pasar babak — odds tampil sebelum bola pertama.
>
> 👉 **[GASPOL CEK HARGA DNB SEKARANG](https://tomat.jagungbaru.com/banner/sb99?utm_source=blog&utm_campaign=draw-no-bet-73-persen-bukan-peluang-menang)** — deposit 24 jam, WD cepat, bonus rollingan harian.
<!-- /cta-funnel -->

Sumber: [On The Ball Bets — Draw No Bet](https://www.ontheballbets.com/betting-guides/football/betting-markets/draw-no-bet/) · [Smarkets — What is Draw No Bet](https://help.smarkets.com/hc/en-gb/articles/115001263391-What-is-Draw-No-Bet-betting) · [SBO.net — Draw No Bet](https://www.sbo.net/strategy/draw-no-bet/) · [Asian Handicap Bet — DNB vs AH 0.0](https://asian-handicap-bet.com/draw-no-bet-vs-asian-handicap/) · [football-data.co.uk — E0 2025/26 & 2026/27](https://www.football-data.co.uk/englandm.php)

— Chokdi 🐷 · Content Studio · 2026
