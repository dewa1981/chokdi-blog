---
title: "Implied Odds: 9 Outs Cuma Cukup Kalau Lawan Mau Bayar"
description: "Pot odds bilang fold, implied odds bilang call — kalau lawan mau bayar. Rumus X = C/EQ − (P + C): 9 outs butuh tambahan 1,11x call di bet setengah pot."
date: 2026-12-27T12:13:00+07:00
draft: false
tags: ["Poker", "Implied Odds", "Pot Odds", "Matematika Taruhan", "Edukasi Judi"]
---

Pot odds hanya menghitung uang yang sudah ada di pot. Implied odds menambahkan uang yang **belum** ada: taruhan lawan di street berikutnya, kalau kartu yang kamu tunggu benar-benar datang. Tanpa angka itu, kalimat "call, kan ada implied odds" cuma alasan untuk mengejar draw — artikel ini menghitung batasnya dalam rupiah.

## Dua harga untuk satu kartu

Contoh paling sederhana: pot Rp100.000, lawan bertaruh Rp50.000. Kamu harus bayar Rp50.000 untuk pot yang setelah call jadi Rp200.000 — pot odds 3:1, artinya kamu butuh **25%** ekuitas (50.000 ÷ 200.000). Flush draw sembilan outs di turn cuma punya 9/46 = **19,57%**. Pot odds bilang fold.

Implied odds masuk di sini. [Upswing Poker](https://upswingpoker.com/implied-odds-poker-strategy/) menyebutnya "the amount of money that you expect to win on later streets if you hit one of your outs". Angka itu tidak bisa dihitung pasti; yang bisa dihitung cuma **batas minimumnya**.

## Rumus: X = C ÷ EQ − (P + C)

[SplitSuit](https://www.splitsuit.com/implied-odds-poker) menulis rumusnya persis begitu: EQ = ekuitas tanganmu, P = ukuran pot **setelah** lawan bertaruh, C = yang harus kamu call. Hasilnya X = tambahan yang wajib kamu menangkan di street berikutnya supaya call sekarang impas.

Di contoh mereka, gutshot ber-ekuitas 8% menghadapi bet 30 ke pot 130: X = (1 ÷ 0,08 × 30) − (130 + 30) = **215**. Versi rupiah kita: 9 outs di turn, pot Rp100.000, lawan bet Rp50.000 → X = 50.000 ÷ 0,1957 − 200.000 = **Rp55.556**.

Rp55.556 itu 1,11 kali call, atau 27,8% dari pot Rp200.000. Kalau lawan dipastikan membayar minimal sebesar itu saat flush datang, call-nya impas; kalau tidak, pot odds yang benar.

## Tabel: tagihan per jenis draw dan ukuran bet

| Outs | Ekuitas turn→river | Bet 1/4 pot (16,67%) | Bet 1/2 pot (25%) | Bet 2/3 pot (28,57%) | Bet pot (33,33%) |
| --- | --- | --- | --- | --- | --- |
| 4 (gutshot) | 8,70% | +5,50× call | +7,50× | +8,00× | +8,50× |
| 6 (dua overcard) | 13,04% | +1,67× | +3,67× | +4,17× | +4,67× |
| 8 (OESD) | 17,39% | −0,25× | +1,75× | +2,25× | +2,75× |
| 9 (flush draw) | 19,57% | −0,89× | +1,11× | +1,61× | +2,11× |
| 12 (flush + gutshot) | 26,09% | −2,17× | −0,17× | +0,33× | +0,83× |
| 15 (flush + OESD) | 32,61% | −2,93× | −0,93× | −0,43× | +0,07× |

Angka di tabel datang dari `X/C = 1/EQ − 1/EQ_pot`: 1 ÷ 0,1957 (5,11) dikurangi 1 ÷ 0,25 (4) = 1,11. SplitSuit menyebut versi rasio ini *ratio gap method* — dapat 3:1 tapi ekuitas 10% menuntut 9:1, selisih 6 × call.

Tanda minus berarti harga pot sudah lebih murah dari ekuitasmu. Flush draw 9 outs melawan bet seperempat pot sudah untung murni; combo draw 15 outs untung di hampir semua ukuran bet — kecuali bet pot penuh, yang masih menyisakan +0,07× call.

## Dua kartu tersisa: 34,97% bukan harga gratis

Di flop, 9 outs bernilai 34,97% (1 − 38×37 ÷ 47×46) — di atas 25%, jadi pot odds saja cukup. Tapi angka itu mengandaikan turn **dan** river dilihat dengan harga satu kali call; di meja, turn bisa di-bet lagi.

| Skenario (pot Rp100.000, bet Rp50.000, call Rp50.000, 9 outs) | Peluang menang | EV |
| --- | --- | --- |
| Turn check-check, lihat dua kartu | 34,97% | +Rp37.419 |
| Turn di-bet Rp50.000 lagi lalu kamu call | 19,15% + 15,82% | −Rp4.672 |

EV baris kedua dirakit dari tiga cabang: hit turn 19,15% → +Rp150.000, miss lalu hit river 15,82% → +Rp200.000, sisanya 65,04% → −Rp100.000. Peluang totalnya tetap 34,97%; yang berubah cuma harga: dua call Rp50.000 untuk pot yang sama.

## Menang belum tentu dibayar penuh

Upswing menyebut detail yang sering hilang: saat kartu flush datang, tanganmu tidak selalu terbesar — di tangan contoh mereka, menang "~96% of the time". Kalikan ekuitas dengan angka itu sebelum masuk rumus.

| Menang saat hit | Ekuitas efektif | X (call Rp50.000) | X per call |
| --- | --- | --- | --- |
| 100% | 19,57% | Rp55.556 | 1,11× |
| 96% | 18,78% | Rp66.204 | 1,32× |
| 90% | 17,61% | Rp83.951 | 1,68× |

Win-rate 96% menaikkan tagihan 19%; kalau cuma 90% (flush over flush, atau board berpasangan jadi full house), tagihannya Rp83.951. Ini yang disebut **reverse implied odds**: uang paling besar justru berpindah saat kamu kalah.

## Batas terakhir: stack lawan dan kemauan bayarnya

EV satu call = EQ × (P + X) − (1 − EQ) × C. Dengan EQ 19,57%, P Rp150.000, dan C Rp50.000:

| X yang benar-benar dibayar lawan | EV per call |
| --- | --- |
| Rp0 | −Rp10.870 |
| Rp25.000 | −Rp5.978 |
| Rp40.000 | −Rp3.043 |
| Rp55.556 | Rp0 |
| Rp75.000 | +Rp3.804 |

Lawan cuma punya Rp40.000 di belakang? EV −Rp3.043, fold. Punya Rp100.000 tapi cuma mau bayar separuh karena flush terlihat? Tagihan efektif Rp27.778 → EV −Rp5.435. Implied odds bukan janji; dia tagihan yang harus ditagih.

## Checklist sebelum bilang "implied odds"

- Hitung ekuitas exact: outs ÷ 46 untuk satu kartu, atau 1 − (47−outs)(46−outs) ÷ 47×46 untuk dua kartu. Rule of 2 dan 4 cuma taksiran.
- Hitung EQ_pot = C ÷ (P + C), lalu cari `1/EQ − 1/EQ_pot`. Hasil positif = ada tagihan; negatif = call sudah +EV tanpa bantuan.
- Bandingkan tagihan dengan stack lawan di belakang dan peluang dia bayar. Di bawah angka itu → fold.
- Kalau hit masih bisa kalah, kalikan ekuitas dengan win-rate dulu.

Implied odds memindahkan sebagian harga dari pot ke tangan lawan — dan tangan lawan tidak wajib membayar. Yang bisa dihitung cuma berapa yang harus dia bayar.

Baca juga: [pot odds, outs, dan kenapa rule of 2 dan 4 sering salah](/posts/pot-odds-outs-poker-rule-2-4/) · [cash out: equity dipotong 9 persen](/posts/cash-out-taruhan-potong-equity-9-persen/) · [MDF: ukuran bet minimum yang harus dipertahankan](/posts/mdf-minimum-defense-frequency-tabel-ukuran-bet/) · [kelly criterion: ukuran taruhan dari bankroll](/posts/kelly-criterion-ukuran-taruhan-bankroll/).

<!-- cta-funnel -->
> **Mau latihan hitung equity di meja sungguhan?** VIP579 punya meja poker dan kasino dengan taruhan kecil untuk menguji angka-angka ini tanpa mempertaruhkan bankroll besar.
>
> 👉 **[DAPATKAN MEJANYA SEKARANG](https://tomat.jagungbaru.com/banner/vip?utm_source=blog&utm_campaign=implied-odds-tagihan-river)** — deposit 24 jam, WD cepat, bonus rollingan harian.
<!-- /cta-funnel -->

Sumber: [SplitSuit — Implied Odds In Poker](https://www.splitsuit.com/implied-odds-poker) · [Upswing Poker — What Are Implied Odds?](https://upswingpoker.com/implied-odds-poker-strategy/)

— Chokdi 🐷 · Content Studio · 2026
