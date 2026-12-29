---
title: "Blind, Ante, Straddle: Ongkos Orbit di Meja Poker"
description: "Belum lihat kartu sudah bayar. Ongkos orbit 6-max 25 bb/100, big blind ante 2,5 bb, straddle 4 bb — plus tabel M dan harga steal dari small blind."
date: 2026-12-29T18:05:00+07:00
draft: false
tags: ["Poker", "Blinds", "Matematika Judi", "House Edge", "Kasino"]
---

Di meja poker kamu membayar sebelum melihat satu kartu. Di $0,5/$1 enam kursi, 100 tangan berarti 16,67 putaran tombol dan 1,5 big blind per putaran: **25 bb/100** keluar dari saku tanpa satu keputusan pun. Itu 4,06 kali rake NL100 (6,16 bb/100). Angkanya bisa dihitung sendiri, dan hasilnya mengubah cara membaca meja pendek, ante, dan straddle.

## Satu orbit = 1,5 big blind

Orbit adalah satu putaran tombol: sekali small blind (0,5 bb), sekali big blind (1 bb). Kalau kamu fold semua kartu, itulah tagihannya. Satu orbit = sejumlah kursi tangan, jadi ongkos per 100 tangan ikut berubah dengan jumlah pemain.

| Kursi | Orbit / 100 tangan | Ongkos orbit | bb/100 |
| --- | --- | --- | --- |
| 2 (heads-up) | 50,00 | 1,5 bb | 75,00 |
| 6 (6-max) | 16,67 | 1,5 bb | 25,00 |
| 8 | 12,50 | 1,5 bb | 18,75 |
| 9 | 11,11 | 1,5 bb | 16,67 |

Rumusnya `1,5 × 100 ÷ kursi`. Meja 6-max dan 9-max di stakes yang sama: 25,00 vs 16,67 bb/100, 50% lebih mahal per tangan. Per jam juga begitu — 9-max 25 tangan/jam: `1,5 × 25 ÷ 9` = 4,17 bb/jam; 6-max 35 tangan/jam: `1,5 × 35 ÷ 6` = 8,75 bb/jam. Dua sebabnya: blinds datang lebih sering dan dealer membagi lebih banyak tangan.

Bandingkan dengan [rake PokerStars 5,5%](/posts/rake-poker-5-5-persen-pajak-meja/) yang mengambil 6,16 bb/100 di NL100 — ongkos buta 4,06 kali lipatnya, dan 31,16 bb/100 kalau dijumlah. Tapi ingat: ini outlay, bukan laju kerugian.

## Big blind ante: 1,5 jadi 2,5 bb

Format turnamen sekarang: big blind membayar ante 1 bb untuk seluruh meja. Per orbit kamu tetap membayar 0,5 + 1 + 1 = **2,5 bb**, dan pot sebelum kartu dibuka naik dari 1,5 ke 2,5 bb — 66,7% lebih besar. Di 6-max ongkosnya jadi `2,5 × 100 ÷ 6` = 41,67 bb/100; di 9-max 27,78 bb/100.

BBA juga lebih mahal dari ante klasik: 6 pemain × 0,1 bb = 0,6 bb per tangan vs BBA 1 bb = 1 bb, 1,67 kali.

Yang lebih praktis adalah **M**: jumlah orbit yang bisa kamu bayar sebelum stack habis. `M = stack ÷ (SB + BB + ante satu tangan)`.

| Stack | 100/200 tanpa ante | 200/400 + ante 400 |
| --- | --- | --- |
| 10 bb | 6,67 | 4,00 |
| 20 bb | 13,33 | 8,00 |
| 30 bb | 20,00 | 12,00 |
| 40 bb | 26,67 | 16,00 |
| 100 bb | 66,67 | 40,00 |

40 bb yang sama: M 26,67 (zona hijau) tanpa ante, M 16 (kuning) dengan BBA. Ambang Harrington: hijau ≥20, kuning 10–20, oranye 6–10, merah 1–6. Meja pendek mempercepat semuanya lewat effective M = `M × pemain ÷ 10` — M 12 di 6-max jadi 7,2, turun satu zona ke oranye.

## Straddle: 8 dari 3

Straddle $5 di game $1/$2 menaikkan ongkos orbit dari 1 + 2 = 3 menjadi 1 + 2 + 5 = 8, atau 4 bb. Di 6-max, 100 tangan = `4 × 16,67` = 66,67 bb/100, 2,67 kali ongkos normal. Straddler sendiri memasang 5 dari 8 (62,5%) uang mati per orbit. Per jam: 9-max 25 tangan/jam = 11,11 bb/jam, 6-max 35 tangan/jam = 23,33 bb/jam.

## Outlay bukan laju kerugian

Kalkulator Overshove menulis catatan penting: ini *outlay*, bukan loss rate. Blinds kembali setiap kali kamu menang pot, dan semua pemain membayar tarif yang sama. Yang benar-benar berubah adalah harga menunggu: satu orbit 1,5 bb di 6-max, jadi "tunggu kartu bagus" punya harga yang bisa dihitung — dan di meja pendek harganya dua kali.

## Harga steal dari small blind

Kalau SB raise ke 2,5 bb dan BB fold, SB untung 1 bb. Kalau BB call, pot jadi 5 bb dan SB sudah memasang 2,5. Dengan ekuitas e melawan range call BB, `EV = f × 1 + (1 − f) × (5e − 2,5)`, f = frekuensi fold BB.

| Ekuitas SB | Fold BB impas | Fold BB agar lebih baik dari fold |
| --- | --- | --- |
| 28% | 52,38% | 28,57% |
| 30% | 50,00% | 25,00% |
| 33% | 45,95% | 18,92% |
| 35% | 42,86% | 14,29% |
| 40% | 33,33% | 0,00% |
| 45% | 20,00% | — |

Kolom kedua titik EV nol; kolom ketiga titik di mana raise mengalahkan fold (−0,5 bb). Di ekuitas 40%, raise apa pun lebih baik daripada fold. Dari sisi BB: setelah SB raise 2,5, pot 3,5 dan BB butuh 1,5 — pot odds 30%, MDF 70%. Kalau BB lanjut kurang dari 70% range-nya, SB bisa steal dengan dua kartu apa saja — [hitungan pot odds](/posts/pot-odds-outs-poker-rule-2-4/) yang sama berlaku di sini.

## Checklist

- 1 orbit = 1,5 bb; bb/100 = `1,5 × 100 ÷ kursi` → 6-max 25,00 · 9-max 16,67 · HU 75,00
- BBA 1 bb: orbit 2,5 bb → 6-max 41,67 bb/100 (+66,7%)
- M = stack ÷ (SB + BB + ante). 40 bb: 26,67 tanpa ante vs 16 dengan BBA
- Straddle $5 di $1/$2: orbit 8 (4 bb) → 66,67 bb/100 di 6-max
- Steal 2,5× impas di fold 50% kalau ekuitas 30%; MDF BB 70%

Baca juga: [rake poker 5,5%](/posts/rake-poker-5-5-persen-pajak-meja/) · [pot odds dan outs](/posts/pot-odds-outs-poker-rule-2-4/) · [implied odds](/posts/implied-odds-tagihan-river/) · [kelly criterion](/posts/kelly-criterion-ukuran-taruhan-bankroll/) · [hitungan kartu Hi-Lo](/posts/hitung-kartu-hi-lo-true-count-2-cuma-19-7-persen-tangan/) · [rugi per jam](/posts/rugi-per-jam-house-edge-hitungan-main-lama/).

<!-- cta-funnel -->
> **Mau meja yang aturannya terbuka sebelum kamu duduk?** VIP579 punya meja kartu, roulette, dan slot dengan struktur taruhan serta RTP yang bisa kamu hitung sendiri.
>
> 👉 **[GASPOL MAIN SEKARANG](https://tomat.jagungbaru.com/banner/vip?utm_source=blog&utm_campaign=blind-ante-straddle-ongkos-orbit)** — deposit 24 jam, WD cepat, bonus rollingan harian.
<!-- /cta-funnel -->

Sumber: [Overshove — Poker Orbit Cost Calculator](https://overshove.com/calculators/blind-cost-calculator/) · [PokerAcademy — How do blinds and antes work](https://pokeracademy.app/learn/blinds-and-antes/) · [PokerPro — M-Ratio Calculator](https://pokerpro.tools/tools/m-ratio-calculator)

— Chokdi 🐷 · Content Studio · 2026
