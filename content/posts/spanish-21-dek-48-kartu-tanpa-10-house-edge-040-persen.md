---
title: "Spanish 21: Dek 48 Kartu Tanpa 10, House Edge 0,40%"
description: "Spanish 21 membuang empat kartu 10 tiap deck: blackjack turun 4,75% ke 4,18%, asuransi jadi −24,74%. Aturan bonusnya mengembalikan house edge ke 0,40%."
date: 2026-12-21T12:05:00+07:00
draft: false
tags: ["Kasino", "Blackjack", "House Edge", "Matematika Taruhan", "Spanish 21"]
---

Spanish 21 adalah blackjack dengan satu perubahan di dek: empat kartu 10 dibuang dari setiap deck, jadi 48 kartu. Kelihatannya sepele, tapi kartu 10 adalah bahan bakar blackjack — peluang blackjack turun dari 4,75% ke 4,18%, dan asuransi berubah jadi taruhan dengan house edge 24,74%. Yang menyelamatkannya adalah setumpuk aturan bonus. House edge akhirnya 0,40% kalau dealer berhenti di soft 17.

## Dek 48 kartu: 12 kartu bernilai 10, bukan 16

Deck Spanish 21 berisi As, 2 sampai 9, plus J, Q, K — hanya kartu 10 yang hilang. Per deck: 4 As, 32 kartu 2–9, dan 12 kartu bernilai 10. Probabilitas kartu bernilai 10 turun dari 16/52 (30,77%) menjadi 12/48, tepat 25%. Sepatu 6 deck berisi 288 kartu dengan 72 kartu bernilai 10. Di Australia dan Malaysia, versi ini dijual dengan nama Pontoon.

## Yang langsung hilang: blackjack dan asuransi

Dua kartu pertama yang berjumlah 21 hanya bisa dari As + kartu 10, jadi frekuensinya ikut hitungan deck:

| Deck | Spanish 21 | Blackjack biasa |
| --- | --- | --- |
| 6 deck | 4,181% | 4,749% |
| 8 deck | 4,178% | 4,745% |

Turun 12%: blackjack datang 1 dari 23,9 tangan, bukan 1 dari 21,1.

Asuransi lebih parah. Dealer membuka As, sisa kartu bernilai 10 tinggal 72 dari 287 (25,09%) — bandingkan 96 dari 311 (30,87%) di blackjack biasa. Asuransi tetap membayar 2:1, jadi EV-nya 3 × 0,2509 − 1 = **−24,74%** (blackjack biasa: −7,40%). Harga adilnya 2,99:1, bukan 2:1. Wikipedia menyebutnya salah satu taruhan terburuk di kasino.

## Dealer tidak ikut lebih sering bust

Simulasi 500.000 tangan dari sepatu 6 deck (H17, kartu pemain diabaikan, galat baku ±0,06 poin):

| Hasil dealer | Blackjack biasa | Spanish 21 |
| --- | --- | --- |
| Bust | 28,69% | 27,54% |
| 17 | 13,32% | 14,08% |
| 18 | 14,08% | 15,15% |
| 19 | 13,52% | 14,37% |
| 20 | 18,16% | 16,26% |
| 21 | 12,22% | 12,60% |

Kartu 10 yang lebih sedikit membuat dealer lebih jarang bust, dan yang paling terasa: 20 dealer turun dari 18,16% ke 16,26%, sementara 18 dan 19 naik. Jadi pembuangan kartu 10 bukan cuma mengurangi blackjack pemain — tangan 20 juga ikut menipis.

## Aturan yang mengembalikan keseimbangan

Semua ini aturan yang menguntungkan pemain di meja Spanish 21 (kebanyakan berlaku umum):

- **21 pemain selalu menang**, termasuk saat dealer juga 21 — di blackjack biasa posisi itu push.
- **Blackjack pemain mengalahkan blackjack dealer.** Nilainya bisa dihitung: peluang keduanya blackjack 0,1675%, dan pemain mengubah push menjadi menang 3:2 → 0,25% dari taruhan awal.
- **Bonus 21 banyak kartu**: 5 kartu 3:2, 6 kartu 2:1, 7 kartu atau lebih 3:1.
- **6-7-8 dan 7-7-7**: campur suit 3:2, satu suit 2:1, sekop 3:1.
- **Double down rescue**: boleh menyerah setelah double dan hanya kehilangan taruhan awal.
- **Late surrender, double after split, re-split As, double di kartu berapa pun, dan redouble** — tergantung meja.

## House edge per aturan

| Aturan | 6 deck | 8 deck |
| --- | --- | --- |
| Dealer stand soft 17 (S17) | 0,37% | 0,38% |
| H17 + redouble | 0,42% | 0,45% |
| H17 tanpa redouble | 0,78% | 0,80% |

Wizard of Odds memberi 0,40% / 0,42% / 0,76% untuk tiga set aturan yang sama — selisih 0,01–0,03 poin karena asumsi berbeda. Rentangnya sepakat: di meja dengan semua aturan bagus, Spanish 21 setara blackjack terbaik; cabut redouble-nya dan house edge naik ke 0,76–0,80%. Perubahan aturan kecil juga terukur: tanpa surrender +0,018%, tanpa boleh menarik kartu setelah split As +0,28–0,29%, dan blackjack setelah split dibayar 3:2 justru menurunkan edge 0,16%.

## Super Bonus dan side bet

Suited 7-7-7 melawan 7 dealer membayar $1.000 (taruhan di bawah $25) atau $5.000; peluangnya 1 dalam 668.382 di 6 deck, 1 dalam 549.188 di 8 deck. Match the Dealer, side bet yang menebak kartu pemain cocok dengan upcard dealer, house edge-nya 3,06% (6 deck) dan 2,99% (8 deck). Asuransi −24,74%. Tiga-duanya jauh lebih mahal daripada taruhan utamanya.

Satu catatan strategi: basic strategy Spanish 21 berbeda dari blackjack biasa, karena aturan 21-selalu-menang dan hilangnya kartu 10. Wizard of Odds menyarankan hit 17 (tiga kartu atau lebih) melawan As — hemat sekitar 2,8% taruhan awal. Kartu strategi blackjack standar tidak berlaku di sini.

## Kesimpulan

Buang empat kartu 10 itu merusak dua sumber pemasukan pemain sekaligus: blackjack turun 12% dan asuransi jadi lubang −24,74%. Aturan kompensasinya cukup untuk menutup kerusakan — tapi cuma kalau lengkap. Dengan S17 atau redouble, house edge 0,40–0,42%, kompetitif dengan blackjack terbaik. Tanpa redouble, 0,76–0,80%: lebih buruk daripada blackjack biasa. Baca kartu aturan dulu, baru lihat deknya.

Baca juga: [basic strategy blackjack](/posts/blackjack-basic-strategy-ev-per-kartu/) · [asuransi blackjack](/posts/asuransi-blackjack-5-88-persen-rata-rata-bukan-tetap/) · [Buster Blackjack](/posts/buster-blackjack-dealer-bust-28-6-persen-house-edge-6-21-persen/) · [side bet 21+3](/posts/21-plus-3-blackjack-1-deck-13-30-persen-8-deck-2-74-persen/) · [Lucky Ladies](/posts/lucky-ladies-20-10-59-persen-house-edge-24-71/) · [Perfect Pairs](/posts/perfect-pairs-7-4-persen-pasangan-25-1-cuma-1-6-persen/).

<!-- cta-funnel -->
> **Mau coba blackjack dengan aturan yang jelas?** STARBET99 punya meja live casino lengkap — baca kartu aturannya dulu, hitung sendiri house edge-nya, baru pasang taruhan.
>
> 👉 **[GASPOL MAIN KASINO SEKARANG](https://tomat.jagungbaru.com/banner/sb99?utm_source=blog&utm_campaign=spanish-21-dek-48-kartu-tanpa-10-house-edge-040-persen)** — deposit 24 jam, WD cepat, bonus rollingan harian.
<!-- /cta-funnel -->

Sumber: [Wizard of Odds — Spanish 21](https://wizardofodds.com/games/spanish-21/) · [Wikipedia — Spanish 21](https://en.wikipedia.org/wiki/Spanish_21) · [online-blackjack-tips.co.uk — Spanish 21](https://www.online-blackjack-tips.co.uk/spanish-21)

— Chokdi 🐷 · Content Studio · 2026
