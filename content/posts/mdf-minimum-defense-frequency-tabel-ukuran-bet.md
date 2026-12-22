---
title: "Minimum Defense Frequency: Bet 50% Pot, Bertahan 66,7%"
description: "MDF = pot ÷ (pot + bet): bet 50% pot minta 66,7% range lanjut, alpha 33,3%. Tabel 8 ukuran bet, rasio value-bluff, dan kapan MDF tak berlaku."
date: 2026-12-22T12:15:00+07:00
draft: false
tags: ["Poker", "Peluang", "Strategi", "Matematika", "MDF"]
---

Pot 100, lawan bet 50. Pertanyaannya bukan "tangan ini bagus atau tidak", tapi "berapa persen rangemu harus lanjut". Jawabannya 66,7%, bukan 25% — 25% itu pot odds untuk satu tangan. Angka 66,7% itu MDF (Minimum Defense Frequency).

## Rumus MDF: pot dibagi pot plus bet

`MDF = pot ÷ (pot + bet)`

Pot 100 dan bet 50 → 100 ÷ 150 = **66,7%**. Kebalikannya, `alpha = bet ÷ (pot + bet)` = **33,3%**: porsi yang boleh kamu fold sebelum bluff lawan jadi untung. MDF adalah sisanya, porsi yang harus lanjut (call atau raise). [MyPokerCoaching](https://www.mypokercoaching.com/poker-terms/mdf/) dan [GTO Wizard](https://blog.gtowizard.com/mathematical-misconceptions-in-poker/) menulis rumus yang sama; GTO Wizard menambahkan: alpha dan MDF hanya benar untuk **bet pertama**, bukan raise.

## Tabel 8 ukuran bet

Yang mengubah MDF cuma satu variabel: ukuran bet relatif terhadap pot.

| Bet | Alpha | MDF | Equity untuk call | Value : Bluff |
| --- | --- | --- | --- | --- |
| 25% pot | 20,0% | 80,0% | 16,7% | 5,0 : 1 |
| 33% pot | 25,0% | 75,0% | 20,0% | 4,0 : 1 |
| 50% pot | 33,3% | 66,7% | 25,0% | 3,0 : 1 |
| 75% pot | 42,9% | 57,1% | 30,0% | 2,3 : 1 |
| 100% pot | 50,0% | 50,0% | 33,3% | 2,0 : 1 |
| 150% pot | 60,0% | 40,0% | 37,5% | 1,7 : 1 |
| 200% pot | 66,7% | 33,3% | 40,0% | 1,5 : 1 |
| 300% pot | 75,0% | 25,0% | 42,9% | 1,3 : 1 |

Kolom equity dihitung dengan `bet ÷ (pot + 2×bet)`; kolom rasio adalah `(1 − equity) ÷ equity`. Semua angka dihitung sendiri lewat skrip. Perhatikan arahnya: bet 25% pot menuntut kamu lanjut 80% range, sedangkan bet 3× pot cuma 25%. Dua angka yang paling sering dipakai di meja: 66,7% (setengah pot) dan 50% (pot-size).

## Dari mana angka 33,3% muncul

Ambil kasus paling bersih: lawan mem-bet 50 ke pot 100 dengan kartu yang peluang menangnya nol. Kalau kamu fold dengan frekuensi `f`, EV bluff-nya `f × 100 − (1 − f) × 50`. Nol saat f = 33,3%. Begitu kamu fold lebih dari sepertiga, mem-bet dua kartu apa saja jadi untung.

| Kamu fold | EV bluff | Hasil per bet 50 |
| --- | --- | --- |
| 20% | −20,00 | −40% |
| 30% | −5,00 | −10% |
| 33,3% | 0,00 | 0% |
| 40% | +10,00 | +20% |
| 50% | +25,00 | +50% |
| 60% | +40,00 | +80% |

Selisih 6,7 poin dari titik impas — fold 40% padahal MDF 66,7% — sudah memberi lawan +20% per bluff. Karena itu MDF disebut "perisai", bukan patokan mutlak.

## Pot odds 25% bukan MDF 66,7%

Pada bet 50 ke pot 100, kamu call 50 untuk memperebutkan pot 200 → butuh ekuitas 25%. Pertanyaan pot odds: "tangan ini layak di-call?" Pertanyaan MDF: "seberapa sering seluruh rangemu harus lanjut supaya lawan tidak bisa mem-bet sembarang kartu?" Dua-duanya benar untuk pertanyaan berbeda: pot odds memilih tangan, MDF menjaga frekuensi. GTO Wizard menyebut pot odds angka paling kokoh secara teori; MDF dan alpha lebih mirip patokan toy game — asumsinya bluff ber-ekuitas nol, satu street.

## Sisi penyerang: 25% bluff, 3 berbanding 1

Kalau kamu yang bet, supaya pemanggil tidak peduli call atau fold, 25% dari range bet harus bluff dan 75% value — rasio 3 : 1. Untuk pot-size bet rasionya 2 : 1 (33,3% bluff). Angka bluff itu sama persis dengan pot odds yang kamu tawarkan, dan [Rule of 2 dan 4](/posts/pot-odds-outs-poker-rule-2-4/) menjelaskan sisi ekuitasnya untuk tangan yang masih punya outs.

## Tiga street: 66,7% pangkat tiga = 29,6%

Kalau kamu harus lanjut 66,7% di flop, lalu 66,7% dari sisanya di turn, lalu lagi di river, rangemu mengecil cepat.

| Ukuran bet | 1 street | 2 street | 3 street |
| --- | --- | --- | --- |
| 50% pot | 66,7% | 44,4% | 29,6% |
| 75% pot | 57,1% | 32,7% | 18,7% |
| 100% pot | 50,0% | 25,0% | 12,5% |

Angka-angka ini dihitung dengan mengalikan MDF per street, tanpa penyusutan range dari aksi sebelumnya. Di praktiknya range ikut terpangkas oleh raise dan fold, jadi 29,6% itu batas atas, bukan target.

## Kapan MDF justru bikin rugi

- **Lawan jelas kurang bluff.** GTO Wizard: tidak perlu ikut MDF kalau lawan kelihatan under-bluffing.
- **Bluff punya ekuitas.** Di preflop dan semi-bluff, model nol-ekuitas gugur; komentar di Run It Once menyebut MDF "tidak berlaku untuk preflop" karena bluffs di sana masih punya equity.
- **Bluff di-check back pun ada nilainya.** Yang perlu kamu buat cuma indifferent antara bet dan check, bukan 0 EV.
- **Posisi.** Di data solver GTO Wizard, BB over-fold menghadapi c-bet BTN di semua ukuran 20–200% pot, tapi mendekati MDF melawan c-bet SB saat dia punya posisi.

## Cek sendiri

```python
def mdf(pot, bet):
    return pot / (pot + bet)

def alpha(pot, bet):
    return bet / (pot + bet)

print(f"MDF {mdf(100, 50):.1%} | alpha {alpha(100, 50):.1%}")
# MDF 66.7% | alpha 33.3%
```

## Kesimpulan

1. MDF = pot ÷ (pot + bet); alpha = 1 − MDF = bet ÷ (pot + bet).
2. Bet 50% pot → 66,7%, pot-size → 50%, 3× pot → 25%.
3. Pot odds 25% memilih tangan; MDF 66,7% menjaga frekuensi seluruh range.
4. Bluff yang untung dihitung dari alpha, bukan dari perasaan.
5. MDF cuma alat bantu: lawan under-bluff → fold lebih banyak; punya posisi → mendekat ke MDF.

Baca juga: [ICM bubble factor](/posts/icm-bubble-factor-1-18-vs-2-67-equity-73-persen/) · [cash out memotong equity](/posts/cash-out-taruhan-potong-equity-9-persen/) · [kelly criterion](/posts/kelly-criterion-ukuran-taruhan-bankroll/) · [risk of ruin](/posts/risk-of-ruin-berapa-putaran-sebelum-modal-habis/) · [hitung kartu Hi-Lo](/posts/hitung-kartu-hi-lo-true-count-2-cuma-19-7-persen-tangan/).

<!-- cta-funnel -->
> **Mau latihan MDF di meja yang benar-benar jalan?** STARBET99 punya meja poker dan live casino dengan batas kecil — hitung MDF-mu dulu, baru tekan call.
>
> 👉 **[GASPOL LATIHAN MDF SEKARANG](https://tomat.jagungbaru.com/banner/sb99?utm_source=blog&utm_campaign=mdf-minimum-defense-frequency-tabel-ukuran-bet)** — deposit 24 jam, WD cepat, bonus rollingan harian.
<!-- /cta-funnel -->

Sumber: [MyPokerCoaching — What Is Minimum Defense Frequency (MDF) In Poker?](https://www.mypokercoaching.com/poker-terms/mdf/) · [GTO Wizard — Mathematical Misconceptions in Poker](https://blog.gtowizard.com/mathematical-misconceptions-in-poker/) · [Run It Once — Minimal Defense Frequency: 3bet 4bet 5bet](https://www.runitonce.com/nlhe/minimal-defense-frequency-3bet-4bet-5bet/) · [Wikipedia — Pot odds](https://en.wikipedia.org/wiki/Pot_odds)

— Chokdi 🐷 · Content Studio · 2026
