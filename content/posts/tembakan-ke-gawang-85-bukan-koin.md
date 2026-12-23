---
title: "Tembakan ke Gawang 8,5 Bukan Koin: 46,6% vs 61,6% di Garis yang Sama"
description: "Garis 8,5 tembakan ke gawang terlihat 50-50, tapi empat musim EPL memberi 46,58% sampai 61,58%: Poisson cocok, λ-nya yang bergeser dari 8,67 ke 8,86."
date: 2026-12-23T18:14:00+07:00
draft: false
tags: ["Sportsbook", "Shots on Target", "Peluang", "Taruhan Bola"]
---

Garis 8,5 tembakan ke gawang terlihat seperti koin seimbang: di harga 1,90 lawan 1,90, wajar kalau orang mengira peluangnya setengah-setengah. Empat musim Premier League (1.520 laga) membantahnya: peluang *over* 8,5 berkisar dari **46,58%** di 2025/26 sampai **61,58%** di 2023/24 — selisih 15 poin di garis yang sama. Yang menarik, model Poisson justru cocok dengan datanya; yang salah adalah angka rata-rata yang dimasukkan ke model.

## Yang dihitung: tembakan yang kena gawang

Definisi yang dipakai bandar hampir selalu mengikuti [Opta Event Definitions](https://www.statsperform.com/opta-event-definitions/): tembakan ke gawang adalah percobaan mencetak gol yang mengarah ke gawang, termasuk gol, tembakan yang ditepis kiper, dan tembakan yang dihalau bek terakhir di garis gawang.

| Kejadian | Shot | Shots on target |
| --- | --- | --- |
| Masuk jadi gol | 1 | 1 |
| Ditepis kiper | 1 | 1 |
| Dihalau bek terakhir di garis | 1 | 1 |
| Kena tiang, tidak masuk | 1 | 0 |
| Diblok pemain lapangan (kiper masih di belakang) | 1 | 0 |

Tiga hal kecil yang sering salah dibaca: tiang gawang **tidak** dihitung (itu *off target*), blok pemain lapangan juga tidak (itu *blocked shot*, kategori terpisah), dan [KickoffScore](https://kickoffscore.com/knowledgebase/betting-markets) mengingatkan bahwa penyedia data bisa berbeda soal blok. [BetSlip Live](https://betsliplive.app/blog/how-to-read-soccer-shots-on-target-bets/) menambahkan dua hal lain: jendela waktunya 90 menit plus injury time (tanpa perpanjangan babak), dan pasar pemain umumnya batal kalau pemain tidak jadi starter.

Di 2025/26, satu laga Premier League rata-rata memuat **25,00 tembakan** — hanya **8,37** yang mengarah ke gawang. Akurasi 33,50%: satu dari tiga tembakan.

## Empat musim, satu garis, 15 poin

Angka di bawah dihitung sendiri dari [CSV football-data.co.uk](https://www.football-data.co.uk/englandm.php) (kolom HST/AST), 380 laga per musim:

| Musim | Rata-rata SOT | SD | P(over 8,5) | Harga adil |
| --- | --- | --- | --- | --- |
| 2022/23 | 8,80 | 3,09 | 52,11% | 1,92 |
| 2023/24 | 9,87 | 3,26 | 61,58% | 1,62 |
| 2024/25 | 9,10 | 2,99 | 54,74% | 1,83 |
| 2025/26 | 8,37 | 2,85 | 46,58% | 2,15 |
| **4 musim** | **9,04** | **3,10** | **53,75%** | **1,86** |

Rata-rata empat musim (53,75%) menyembunyikan fakta bahwa musim terakhir sudah turun ke 46,58%. Penurunannya terlihat di dua komponen sekaligus: tembakan total turun dari 27,58 ke 25,00 per laga, dan akurasinya turun dari 35,78% ke 33,50% (27,58 × 0,3578 = 9,87; 25,00 × 0,3350 = 8,37).

## Poisson tidak salah, λ-nya yang bergeser

Kalau total tembakan ke gawang dimodelkan Poisson dengan rata-rata λ, peluang over 8,5 adalah 1 − P(X ≤ 8). Diuji ke 1.520 laga (λ = 9,04):

| Garis | Sebaran nyata | Poisson λ 9,04 |
| --- | --- | --- |
| 6,5 | 80,33% | 79,65% |
| 7,5 | 67,17% | 68,03% |
| 8,5 | 53,75% | 54,91% |
| 9,5 | 40,86% | 41,74% |
| 10,5 | 29,54% | 29,83% |

Selisih terbesarnya cuma 1,16 poin persen. Model Poisson sehat untuk pasar ini — beda dengan pasar corner, di mana Poisson cenderung melebih-lebihkan (lihat [corner over 9,5](/posts/corner-over-95-poisson-sebaran-nyata/)). Yang menentukan semuanya cuma λ:

- Garis 8,5 jadi 50-50 kalau λ = **8,669**.
- Di harga 1,90 (titik impas 52,63%), λ yang dibutuhkan **8,864**.
- Musim 2023/24 punya λ 9,87. Kalau angka itu dipakai untuk 2025/26, model bilang over 8,5 = 65,22% dan EV di 1,90 = **+23,91%** — padahal kenyataannya 46,58% dan EV −11,50%.

## Harga 1,90 di garis 8,5, per musim

| Musim | P(over 8,5) | EV di 1,90 | 380 laga × Rp100.000 |
| --- | --- | --- | --- |
| 2022/23 | 52,11% | −1,00% | −Rp0,4 juta |
| 2023/24 | 61,58% | +17,00% | +Rp6,5 juta |
| 2024/25 | 54,74% | +4,00% | +Rp1,5 juta |
| 2025/26 | 46,58% | −11,50% | −Rp4,4 juta |

Dengan peluang 46,58%, menaruh over 8,5 di harga 1,90 selama 100 laga hanya punya peluang **11,78%** selesai untung (butuh minimal 53 kemenangan dari 100). Pakai angka gabungan 53,75%, peluangnya 59,98%; pakai angka musim 2023/24, 96,79%. Tiga angka dari data yang sama, tiga keputusan yang berbeda.

## Tembakan ke gawang vs gol: korelasi 0,56

| Total SOT | Laga | Rata-rata gol |
| --- | --- | --- |
| 0–4 | 31 | 1,07 |
| 5–6 | 69 | 2,04 |
| 7–8 | 103 | 2,49 |
| 9–10 | 98 | 3,06 |
| 11–12 | 46 | 3,76 |
| 13+ | 33 | 4,30 |

Korelasinya 0,557 (r² 0,31) — nyata, tapi bukan takdir. Satu gol lahir dari sekitar 3,05 tembakan ke gawang, dan rasio itu stabil empat musim (0,324–0,332). Laga dengan 4 tembakan ke gawang atau kurang tetap bisa berakhir 1-1.

## Per tim: 4,19 dan 97,76%

Dari 760 penampilan tim di 2025/26, rata-ratanya 4,19 tembakan ke gawang. Sebarannya: over 0,5 → 97,76% (adil 1,02) · over 1,5 → 90,13% (1,11) · over 2,5 → 77,37% (1,29) · over 3,5 → 58,03% (1,72). Tim tuan rumah mengambil 53,77% (4,50 vs 3,87), turun dari 55,75% di 2022/23. Tujuh tim tuan rumah dan sepuluh tim tamu pulang dengan nol tembakan ke gawang; tidak ada satu pun laga tanpa SOT (paling sedikit 2).

## Yang sering dilupakan

1. **Garis 8,5 bukan konstanta.** Empat musim memberi 46,58% sampai 61,58% — cek λ musim berjalan, bukan rata-rata liga.
2. **Definisi bisa beda antar bandar.** Blok bek terakhir = SOT di Opta, blok pemain lapangan bukan; pastikan aturan bandarmu.
3. **33,50%.** Cuma sepertiga tembakan yang mengarah ke gawang, dan cuma 0,33 gol per SOT.
4. **λ per laga, bukan per liga.** Dua tim dengan λ masing-masing tidak sama dengan rata-rata 9,04.
5. **Di 1,90 titik impasnya 52,63%** — butuh λ ≥ 8,864 sekadar supaya taruhan itu impas.

## Kesimpulan

Garis 8,5 tembakan ke gawang adalah garis yang paling enak dibaca salah: angkanya kelihatan tetap, padahal bergeser 15 poin dalam empat musim. Poisson sudah benar — yang perlu dihitung ulang adalah λ-nya, per musim dan per laga.

Baca juga: [corner over 9,5](/posts/corner-over-95-poisson-sebaran-nyata/) · [over/under 2,5](/posts/over-under-total-gol-garis-2-5-push/) · [BTTS](/posts/btts-harga-adil-180-ditawarkan-172/) · [booking points](/posts/booking-points-garis-405-bukan-50-50/) · [overround 1X2](/posts/overround-margin-bandar-1x2-persen/) · [tebak skor](/posts/tebak-skor-margin-20-persen/).

<!-- cta-funnel -->
> **Mau main total shots on target dengan odds yang masuk akal?** STARBET99 punya pasar tembakan ke gawang lengkap — hitung dulu λ-mu, jangan asal ikut garis 8,5.
>
> 👉 **[GASPOL MAIN BOLA SEKARANG](https://tomat.jagungbaru.com/banner/sb99?utm_source=blog&utm_campaign=tembakan-ke-gawang-85-bukan-koin)** — deposit 24 jam, WD cepat, bonus rollingan harian.
<!-- /cta-funnel -->

Sumber: [football-data.co.uk — EPL 2025/26](https://www.football-data.co.uk/mmz4281/2526/E0.csv) · [Opta Event Definitions](https://www.statsperform.com/opta-event-definitions/) · [KickoffScore — Football betting markets explained](https://kickoffscore.com/knowledgebase/betting-markets) · [BetSlip Live — How to Read Soccer Shots on Target Bets](https://betsliplive.app/blog/how-to-read-soccer-shots-on-target-bets/)

— Chokdi 🐷 · Content Studio · 2026
