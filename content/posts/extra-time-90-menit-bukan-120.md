---
title: "Extra Time: 32,8% Laga Knockout Berlanjut ke 120 Menit"
description: "Extra time dihitung di pasar to qualify, tapi nol di pasar 90 menit. 65 dari 198 laga knockout Piala Dunia masuk ET, 60% berujung adu penalti."
date: 2026-12-25T18:14:46+07:00
draft: false
tags: ["Sportsbook", "Sepak Bola", "Peluang", "Aturan Taruhan"]
---

Laga knockout berakhir 1-1 setelah 90 menit, lalu tim Anda mencetak dua gol di 30 menit tambahan dan menang 3-1. Tiket *over 2,5 gol* Anda tetap kalah. Itu bukan kebijakan aneh satu bandar: pasar biasa diselesaikan pada menit ke-90 plus injury time, dan hanya pasar seperti **to qualify** yang menghitung 120 menit. Angkanya besar — **65 dari 198** laga knockout Piala Dunia (32,8%) masuk extra time, dan **60%** di antaranya berakhir di adu penalti.

## Aturan 90 menit: berhenti di injury time, bukan 120

[iGaming Times](https://igaming-times.com/glossary/90-minute-rule) merumuskannya begini: *"A standard football bet is settled on the score at the end of normal time, including the stoppage time the referee adds. Extra time and penalty shoot-outs do not count unless the market says they do."*

Dasarnya bukan aturan bandar, tapi [Law 7 IFAB](https://www.theifab.com/laws/latest/the-duration-of-the-match/): pertandingan terdiri dari dua babak 45 menit, dan wasit menambah waktu untuk mengembalikan waktu yang hilang. Extra time — maksimal dua babak 15 menit — adalah tambahan yang dipakai kompetisi untuk mencari pemenang. Pasar bola mengikuti pembagian yang sama.

| Pasar | Skor yang dipakai | Hasil |
| --- | --- | --- |
| Tim A menang (match result) | 1-1 | Kalah |
| Seri | 1-1 | Menang |
| Tim A to qualify | 2-1 setelah extra time | Menang |
| Over 2,5 gol | 2 gol | Kalah |
| Both teams to score | 1-1 | Menang |

*Contoh: 1-1 setelah 90 menit, Tim A menang 2-1 di extra time.*

## 65 dari 198 laga knockout Piala Dunia masuk extra time

Tabel statistik di [Wikipedia](https://en.wikipedia.org/wiki/List_of_FIFA_World_Cup_penalty_shoot-outs) mencatat 198 laga knockout sejak 1978: 65 berlanjut ke extra time, 39 berakhir adu penalti.

| Periode | Laga knockout | Extra time | % lanjut ET | Adu penalti |
| --- | --- | --- | --- | --- |
| 1978 | 2 | 1 | 50,0% | 0 |
| 1982–1994 | 52 | 18 | 34,6% | 11 |
| 1998–2010 | 64 | 19 | 29,7% | 11 |
| 2014–2026 | 80 | 27 | 33,8% | 17 |
| Total | 198 | 65 | 32,8% | 39 |

Dari 64 laga ET sejak 1982, 39 (60,9%) berakhir adu penalti dan 25 selesai di 30 menit tambahan. Studi Namra10 atas 283 laga knockout 1930–2026 ([The Football Faculty](https://thefootballfaculty.com/2026/12/02/world-cup-extra-time-penalty-shootouts-in-numbers/)) menghitung 80 laga ET (28%) dan membagi era jadi tiga blok: 35%, 30%, 34% — tidak ada tren naik.

Turnamen 48 tim 2026 menambah ronde 32: dari 32 laga knockout, 9 (28,1%) masuk ET — lima selesai di ET, empat lewat penalti. Final lebih sering: 9 dari 22 final Piala Dunia masuk ET, dan sejak 1986 enam dari 11.

Adu penalti pun bukan koin: 247 dari 360 tendangan masuk (68,6%) menurut tabel yang sama, bandingkan dengan penalti biasa yang [dikonversi 79,1%](https://theanalyst.com/articles/world-cup-penalty-shootouts-the-facts).

## 30 menit tambahan yang lebih sepi gol

Kalau 30 menit ET dimainkan dengan laju 90 menit pertama, ia terasa seperti sepertiga laga biasa. Piala Dunia 2022 mencetak 172 gol dalam 64 laga — 2,69 per 90 menit, jadi 30 menit setara 0,90 gol. Model Poisson dengan laju itu memberi 49,4% ET berakhir tanpa pemenang; kenyataannya 60,9%.

Angka tersiratnya: 0,58 gol per ET, sekitar 1,73 per 90 menit atau 64% dari laju normal. Masuk akal — di 30 menit terakhir kedua tim lebih takut kebobolan daripada ingin mencetak. Ingat juga: pasar extra time mulai dari 0-0, bukan melanjutkan skor 90 menit.

## Menghitung harga to qualify dari papan 1X2

Misalkan papan menunjukkan 2,10 / 3,40 / 3,60. Peluang tersiratnya 47,62% / 29,41% / 27,78% = 104,81% (margin 4,81%). Setelah dinormalkan: 45,4% / 28,1% / 26,5%. Kalau seri di 90 menit dianggap koin, peluang lolos = 45,4% + 28,1%/2 = **59,5%** → harga adil **1,68**.

Model Poisson memberi angka yang mirip untuk laga dengan λ 1,45 melawan 1,15:

```python
from math import exp, factorial

def poisson(lam, k):
    return exp(-lam) * lam**k / factorial(k)

def p1x2(lh, la, n=15):
    h = sum(poisson(lh, i) * poisson(la, j) for i in range(n) for j in range(i))
    d = sum(poisson(lh, k) * poisson(la, k) for k in range(n))
    return h, d, 1 - h - d

lh, la = 1.45, 1.15                      # 90 menit
ph, pd, pa = p1x2(lh, la)
peh, ped, pea = p1x2(lh / 3, la / 3)     # 30 menit = lam/3
lolos = ph + pd * (peh + ped / 2)
print(f"1X2 {ph:.1%} {pd:.1%} {pa:.1%}")
print(f"lolos {lolos:.1%} adil {1/lolos:.2f}")
```

Keluarannya `1X2 44.0% 26.0% 30.0%` dan `lolos 57.9% adil 1.73`. Konsekuensinya: **24,1%** tiket to qualify yang menang lahir dari skor seri di 90 menit — tiket yang akan kalah kalau Anda pasang di pasar menang 90 menit.

## Empat jebakan

1. **Pencetak gol ikut berhenti di 90 menit.** Gol menit 105 tidak dihitung untuk *anytime, first,* maupun *last goalscorer*, dan penalti adu penalti bukan gol untuk pasar ini.
2. **"Menang 90 menit lebih mahal" bukan value.** Di model yang sama 2,27 vs 1,73; harganya lebih panjang karena tiketnya bisa kalah justru saat tim Anda menang.
3. **Bet builder mencampur dua aturan.** Leg "to qualify" jalan terus, leg lain ditutup di menit ke-90.
4. **Dua leg, dua laga.** "To qualify" dan "to win the tie" mencakup kedua pertandingan, bukan satu.

## Kesimpulan

Sebelum pasang, tanya satu hal: pasar ini diselesaikan jam berapa? Kalau namanya bukan *to qualify*, *to win the tie*, atau *to lift the trophy*, jawabannya menit ke-90. Dengan 1 dari 3 laga knockout berlanjut ke extra time, pertanyaan itu menentukan tiket lebih sering daripada yang Anda kira.

Baca juga: [over/under 2,5 gol](/posts/over-under-total-gol-garis-2-5-push/) · [BTTS](/posts/btts-harga-adil-180-ditawarkan-172/) · [win to nil](/posts/win-to-nil-38-persen-harga-adil-261/) · [draw no bet](/posts/draw-no-bet-73-persen-bukan-peluang-menang/) · [corner satu tim](/posts/corner-satu-tim-55-kandang-vs-tandang/).

<!-- cta-funnel -->
> **Mau pasang di pasar yang aturannya jelas?** STARBET99 punya papan 1X2, over/under, sampai to qualify — baca dulu aturan penyelesaiannya, baru pasang.
>
> 👉 **[GASPOL MAIN SEKARANG](https://tomat.jagungbaru.com/banner/sb99?utm_source=blog&utm_campaign=extra-time-90-menit-bukan-120)** — deposit 24 jam, WD cepat, bonus rollingan harian.
<!-- /cta-funnel -->

Sumber: [Wikipedia — List of FIFA World Cup penalty shoot-outs](https://en.wikipedia.org/wiki/List_of_FIFA_World_Cup_penalty_shoot-outs) · [iGaming Times — 90-Minute Rule](https://igaming-times.com/glossary/90-minute-rule) · [The Football Faculty — World Cup extra time and penalty shootouts, by the numbers](https://thefootballfaculty.com/2026/12/02/world-cup-extra-time-penalty-shootouts-in-numbers/) · [Opta Analyst — World Cup Penalty Shootouts: The Facts](https://theanalyst.com/articles/world-cup-penalty-shootouts-the-facts) · [IFAB — Law 7](https://www.theifab.com/laws/latest/the-duration-of-the-match/)

— Chokdi 🐷 · Content Studio · 2026
