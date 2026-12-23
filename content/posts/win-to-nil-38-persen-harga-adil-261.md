---
title: "Win to Nil: 38,3% Laga, Harga Adil 2,61"
description: "Empat musim Premier League: 582 dari 1.520 laga (38,29%) berakhir menang tanpa kebobolan. Harga adil 2,61, tapi 37,80% di antaranya cuma menang satu gol."
date: 2026-12-24T00:13:41+07:00
draft: false
tags: ["Sportsbook", "Win to Nil", "Peluang", "Taruhan Bola"]
---

*Win to nil* adalah pasar yang kelihatan mewah untuk tim besar: menang *dan* tidak kebobolan. Datanya lebih membumi. Empat musim Premier League (1.520 laga) mencatat **582 pertandingan** berakhir dengan satu tim menang sementara lawannya tetap nol — **38,29%**, harga adil **2,61**. Yang lebih mengejutkan: 37,80% dari hasil itu cuma kemenangan satu gol.

## Dua syarat dalam satu taruhan

Definisi Sky Bet, seperti dikutip [OnTheBallBets](https://www.ontheballbets.com/betting-guides/football/betting-markets/win-to-nil/): *"your named team to score at least one goal and the opponents to score no goals during the 90 minutes."* Skor 1-0, 2-0, dan 4-0 semuanya menang; 2-1 kalah walau timmu menang; 0-0 juga kalah karena tidak ada tim yang menang.

Beda dengan clean sheet, yang hanya bertanya apakah tim kebobolan: 0-0 dihitung menang untuk kedua tim di clean sheet, tapi kalah untuk keduanya di win to nil. [BestBettingAgents](https://www.bestbettingagents.com/en/blog/clean-sheet-vs-win-to-nil-betting) memberi identitas yang berguna untuk mengecek hitungan sendiri:

`P(clean sheet) = P(win to nil) + P(0-0)`

Kalau angka clean sheet lebih kecil daripada win to nil untuk tim yang sama, ada yang salah di peta skormu. [FootyMetrics](https://www.footymetrics.com/learn/win-to-nil-explained) menambah dua jebakan: gol bunuh diri dihitung sebagai gol lawan (mematahkan to nil), dan pasar selesai di 90 menit plus injury time — perpanjangan waktu dan adu penalti tidak masuk kecuali bandar menulis aturan lain. [SBO](https://www.sbo.net/strategy/win-to-nil/) menyebutnya tanpa kompromi: tidak ada menang sebagian kalau timmu menang tapi kebobolan. Karena syaratnya dua, harganya selalu lebih panjang dari clean sheet maupun dari [1X2](/posts/overround-margin-bandar-1x2-persen/).

## Empat musim: 582 dari 1.520

Dihitung dari [CSV football-data.co.uk](https://www.football-data.co.uk/englandm.php) (kolom FTHG/FTAG), 380 laga per musim:

| Musim | Tuan to nil | Tamu to nil | Total | Harga adil |
| --- | --- | --- | --- | --- |
| 2022/23 | 26,84% | 15,53% | 42,37% | 2,36 |
| 2023/24 | 20,53% | 15,00% | 35,53% | 2,81 |
| 2024/25 | 18,68% | 19,74% | 38,42% | 2,60 |
| 2025/26 | 21,32% | 15,53% | 36,84% | 2,71 |
| **4 musim** | **21,84%** | **16,45%** | **38,29%** | **2,61** |

Rentangnya 6,84 poin — 42,37% di 2022/23, 35,53% di 2023/24. Rata-rata empat musim menyembunyikan ayunan sebesar itu, jadi cek musim berjalan sebelum memasang.

## Separuh kemenangan memang to nil

Yang membuat pasar ini tidak eksotis: dari 676 kemenangan kandang, 332 di antaranya (49,11%) berakhir tanpa kebobolan; dari 478 kemenangan tandang, 250 (52,30%). Setengah kemenangan memang to nil.

Skor to nil paling umum adalah **1-0: 119 kali** (20,45% dari seluruh to nil), disusul 0-1 (101; 17,35%), 2-0 (100; 17,18%), 0-2 (85; 14,60%), 3-0 (71; 12,20%), dan 0-3 (38; 6,53%). Dua skor pertama saja sudah 37,80% — kemenangan tipis tanpa kebobolan lebih sering daripada kemenangan besar.

Kalau dipecah menurut harga 1X2 tuan rumah di B365 (harga pasar, bukan harga win to nil — pasar itu tidak ada di CSV):

| Harga 1X2 tuan | Laga | Menang | Menang to nil | Harga adil |
| --- | --- | --- | --- | --- |
| di bawah 1,50 | 263 | 73,00% | 35,74% | 2,80 |
| 1,50–2,00 | 373 | 58,45% | 29,49% | 3,39 |
| 2,00–2,60 | 299 | 41,81% | 18,39% | 5,44 |

Kolom terakhir yang penting: favorit tuan rumah di bawah 1,50 menang 73,00% laga, tapi hanya **48,96%** dari kemenangannya yang berakhir to nil. Sisi tandang mirip: harga di bawah 1,50 (81 laga) memberi 45,68% dan 60,66% dari kemenangan; 1,50–2,00 (216 laga) 31,48%; 2,00–2,60 (230 laga) 17,83%.

## Dua model Poisson mengapit angka nyata

Model paling sederhana: gol tuan rumah dan tamu Poisson dengan λ rata-rata liga (1,6184 dan 1,3355 selama empat musim):

```
P(tuan to nil) = e^-1,3355 x (1 - e^-1,6184) = 0,2630 x 0,8018 = 21,09%
P(tamu to nil) = e^-1,6184 x (1 - e^-1,3355) = 0,1982 x 0,7370 = 14,61%
```

Totalnya 35,70%, atau 2,59 poin di bawah angka nyata 38,29%. Khusus tandang selisihnya 1,84 poin (14,61% lawan 16,45%). Angka 0-0 justru cocok: model 5,21%, nyata 5,07%.

Model kedua memakai kekuatan tiap tim (serangan kandang lawan pertahanan tandang), bukan rata-rata liga: hasilnya **40,26%** (tuan 23,03%, tamu 17,23%) — kali ini 1,98 poin di atas kenyataan. Angka benar ada di antara dua model sederhana itu: Poisson rata-rata terlalu datar, model per tim terlalu yakin.

## Jebakan yang bikin kupon hangus

1. **0-0 kalah.** 77 dari 1.520 laga berakhir 0-0 (5,07%, adil 19,72). Clean sheet menang di situ; win to nil hangus.
2. **Gol bunuh diri tetap gol.** Bek yang menyarangkan bola ke gawang sendiri mematahkan to nil, sama seperti kebobolan biasa.
3. **Hanya 90 menit plus injury time.** Laga piala yang berlanjut ke perpanjangan waktu tetap dinilai dari skor 90 menit.
4. **Model rata-rata liga meremehkan 2,59 poin.** Jangan pakai λ liga untuk menilai satu laga — pecah per tim.
5. **Sampel kecil di ekor.** Bucket tamu di bawah 1,50 cuma 81 laga; angka 45,68% bisa bergeser beberapa poin.
6. **Uji identitas.** Clean sheet = to nil + 0-0: kandang 26,91% = 21,84% + 5,07%; tandang 21,51% ≈ 16,45% + 5,07%.

## Kesimpulan

Win to nil bukan pasar eksotis: 38,29% laga Premier League berakhir begitu, dan setengah dari kemenangan memang tanpa kebobolan. Tapi harga adil 2,61 itu untuk laga rata-rata — angka yang berlaku untuk favorit tuan rumah di bawah 1,50 adalah 2,80, dan cuma 48,96% dari kemenangan mereka yang to nil. Kalau bandar menawarkan 3,00 untuk bucket itu, EV-nya 3,00 × 0,3574 − 1 = **+7,22%**; di harga 2,50, EV-nya **−10,65%**. Yang menentukan bukan nama tim, melainkan seberapa sering lawannya benar-benar berhenti di nol.

Baca juga: [BTTS](/posts/btts-harga-adil-180-ditawarkan-172/) · [draw no bet](/posts/draw-no-bet-73-persen-bukan-peluang-menang/) · [win both halves](/posts/win-both-halves-19-persen-harga-adil-745/) · [handicap Asia](/posts/handicap-asia-voor-menang-setengah/) · [over/under 2,5](/posts/over-under-total-gol-garis-2-5-push/) · [tembakan ke gawang](/posts/tembakan-ke-gawang-85-bukan-koin/) · [tebak skor](/posts/tebak-skor-margin-20-persen/).

<!-- cta-funnel -->
> **Mau main win to nil dengan harga yang masuk akal?** STARBET99 punya pasar to-nil lengkap — hitung dulu peluangnya per bucket, jangan cuma lihat nama tim.
>
> 👉 **[GASPOL MAIN BOLA SEKARANG](https://tomat.jagungbaru.com/banner/sb99?utm_source=blog&utm_campaign=win-to-nil-38-persen-harga-adil-261)** — deposit 24 jam, WD cepat, bonus rollingan harian.
<!-- /cta-funnel -->

Sumber: [football-data.co.uk — EPL](https://www.football-data.co.uk/englandm.php) · [OnTheBallBets — To Win To Nil](https://www.ontheballbets.com/betting-guides/football/betting-markets/win-to-nil/) · [BestBettingAgents — Win to Nil vs Clean Sheet](https://www.bestbettingagents.com/en/blog/clean-sheet-vs-win-to-nil-betting) · [FootyMetrics — Win to nil explained](https://www.footymetrics.com/learn/win-to-nil-explained) · [SBO — Win to Nil](https://www.sbo.net/strategy/win-to-nil/)

— Chokdi 🐷 · Content Studio · 2026
