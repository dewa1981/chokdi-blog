---
title: "Rake Poker 5,5%: Pajak Meja yang Membuat Pemain Unggul Rugi"
description: "Rake dipotong dari pot, bukan dari taruhanmu. 5,5% dengan cap $8 di NL100 mengambil 6,16 bb/100 per pemain — yang unggul 4 bb/100 pun berakhir minus."
date: 2026-12-29T00:05:00+07:00
draft: false
tags: ["Poker", "Rake", "Matematika Judi", "House Edge", "Kasino"]
---

Di meja poker ada satu kursi yang tidak pernah bluff, tidak pernah tilt, dan tidak pernah kena bad beat: dia mengambil **5,5% dari setiap pot** yang melihat flop. Namanya rake. Saya hitung ulang tarifnya dengan rumus yang dipublikasikan Mobius Poker — dikalibrasi dari solver, bukan dari brosur — lalu membandingkan struktur PokerStars sebelum dan sesudah kenaikan November 2024. Hasilnya: di NL100 rake mengambil **6,16 bb/100** dari setiap pemain. Keunggulan 4 bb/100 habis, dan kamu masih minus.

## Rake itu pajak pot, bukan pajak taruhan

Rumusnya satu baris: `rake = min(pot × persentase, cap)`. Di meja 6-max PokerStars, pot yang tidak melihat flop tidak dipotong (no flop, no drop). Artinya yang menang yang membayar: kalau lawan fold sebelum flop, pot bersih — kalau lawan call, pot 60 bb, rake 3,3 bb, pemenang menerima 56,7 bb.

| Pot | Rake 5,5% | Efektif |
| --- | --- | --- |
| 4 bb | 0,22 bb | 5,50% |
| 20 bb | 1,10 bb | 5,50% |
| 40 bb | 2,20 bb | 5,50% |
| 80 bb | 4,40 bb | 5,50% |
| 150 bb | 8,00 bb | 5,33% |
| 300 bb | 8,00 bb | 2,67% |

## Kapan cap mulai mengikat

Cap $8 baru mengikat setelah pot melewati **$145,45** (8 ÷ 0,055). Dalam big blind ambang itu bergeser sesuai stakes: NL50 291 bb, NL100 145,5 bb, NL200 72,7 bb, NL500 29,1 bb. Struktur lama (5%, cap $4) mengikat mulai pot $80 — NL200 40 bb, NL500 16 bb.

Jadi di 500NL, pot 30 bb sudah kena cap penuh, dan menaikkan cap $4 → $8 menaikkan tagihan maksimum dari 0,8 bb ke 1,6 bb per pot. Di 50NL, cap 16 bb praktis tidak pernah tersentuh: butuh pot 291 bb.

## Berapa bb/100 yang diambil rake

Mobius mempublikasikan kurvanya: R = K × [(1+S)q / (S+q)] × [1 − (1 + C / (H·q^0,56))^(−B)], dengan q = persentase ÷ 5% dan C = cap dalam big blind. Untuk 6-max standar 100 bb: K 7,3 · H 0,40 · S 0,93 · B 0,55. Titik ceknya cocok: 5% cap 3 bb → 5,05 bb/100; 9-max → 3,53 (30% lebih murah per pemain); GGPoker 6-max yang ikut me-rake pot 3-bet sebelum flop → 6,22 (+23%). Mari kita jalankan di struktur lama dan baru.

| Stakes | BB | Cap lama | Lama | Cap baru | Baru | Naik |
| --- | --- | --- | --- | --- | --- | --- |
| 2NL | $0,02 | 15 bb | 6,03 | 25 bb | 6,83 | +0,81 |
| 25NL | $0,25 | 16 bb | 6,35 | 32 bb | 6,93 | +0,58 |
| 50NL | $0,50 | 8 bb | 5,93 | 16 bb | 6,62 | +0,68 |
| 100NL | $1 | 4 bb | 5,35 | 8 bb | 6,16 | +0,82 |
| 200NL | $2 | 2 bb | 4,58 | 4 bb | 5,54 | +0,96 |
| 500NL | $5 | 0,8 bb | 3,31 | 1,6 bb | 4,41 | +1,10 |

Semua angka bb/100, sebelum rakeback. Kenaikan terbesar justru di stakes tinggi (+1,10 di 500NL): cap yang digandakan lebih cepat mengikat di sana.

## Pemain unggul 4 bb/100 tetap minus

| Menang sebelum rake | Setelah rake | Setelah rakeback 33% |
| --- | --- | --- |
| 2 | −4,16 | −2,13 |
| 4 | −2,16 | −0,13 |
| 6 | −0,16 | +1,87 |
| 8 | +1,84 | +3,87 |

Yang harus dikejar bukan cuma menang dari lawan, tapi menang dari lawan **plus** 6,16 bb/100. Panduan kasar: rake load di bawah 4 bb/100 ringan, 4–8 berarti, 8+ tekanan tinggi. Di 500NL, 33% rakeback cuma mengembalikan 1,46 bb/100.

Cara mengukur sendiri: rake load = (total rake ÷ big blind) ÷ (tangan ÷ 100). Contoh: 50.000 tangan NL10 dengan $450 rake → $450 ÷ $0,10 = 4.500 bb → 4.500 ÷ 500 = **9,00 bb/100**; rakeback 40% menambah 3,60, sisa 5,40 yang harus dikalahkan.

## Satu meja, 37 bb hilang tiap 100 tangan

6 pemain × 6,16 = 36,98 bb per 100 tangan di NL100 — $37, atau **24,7% dari 150 bb** buta yang masuk pot. Per jam (75 tangan) 4,62 bb = $4,62 per pemain. Dalam 1.000 tangan: $61,63 per pemain, $369,79 per meja. Angka inilah yang membuat poker bukan permainan zero-sum: jumlah kemenangan semua orang nol hanya kalau rake nol.

## Harga call ikut naik

Pot 20 bb, lawan bet 20 bb, kamu call 20: tanpa rake butuh 33,33%. Dengan 5,5% jadi 20 ÷ (60 × 0,945) = **35,27%**. Rake menaikkan harga setiap call hampir 2 poin persen — dan di pot besar cap yang menentukan, bukan persentase. Seperti disinggung di [artikel pot odds](/posts/pot-odds-outs-poker-rule-2-4/): keputusan "benar" bisa rugi setelah potongan meja.

## Yang tidak dihitung kalkulator

GGPoker me-rake pot 3-bet yang selesai sebelum flop (+23% vs standar). CoinPoker 6-max dengan ante 0,25 bb: 10,2 bb/100 pada 5% cap 1,6 bb — 2,4 kali struktur standar. Jackpot drop dan bad beat pool di luar itu semua. Meja 9-max membagi beban ke sembilan kursi: 3,53 vs 5,05 bb/100, sekitar 30% lebih murah per pemain.

## Checklist

- Rumus: min(pot × p, cap). Cap mengikat hanya saat pot > cap ÷ p.
- NL100 struktur baru: 6,16 bb/100 per pemain; 6 kursi = 37 bb keluar meja tiap 100 tangan.
- Menang 4 bb/100 → −2,16. Butuh lebih dari 6,16 sebelum rakeback.
- Rakeback 33% = 2,03 bb/100; sisa 4,13.
- Cap $8 baru mengikat mulai pot $145 (145 bb di NL100, 73 bb di NL200).

Baca juga: [pot odds dan outs](/posts/pot-odds-outs-poker-rule-2-4/) · [implied odds](/posts/implied-odds-tagihan-river/) · [kelly criterion](/posts/kelly-criterion-ukuran-taruhan-bankroll/) · [rugi per jam](/posts/rugi-per-jam-house-edge-hitungan-main-lama/) · [capsa banting](/posts/capsa-banting-flush-lebih-sering-straight/).

<!-- cta-funnel -->
> **Mau coba meja yang potongannya terang-terangan?** VIP579 punya meja kartu, roulette, dan slot dengan aturan serta RTP yang bisa kamu hitung sendiri sebelum duduk.
>
> 👉 **[GASPOL MAIN SEKARANG](https://tomat.jagungbaru.com/banner/vip?utm_source=blog&utm_campaign=rake-poker-5-5-persen-pajak-meja)** — deposit 24 jam, WD cepat, bonus rollingan harian.
<!-- /cta-funnel -->

Sumber: [Mobius Poker — Rake Calculator](https://www.mobiuspoker.com/tools/rake-calculator) · [PokerListings — PokerStars Raises Rake Across US and Ontario](https://www.pokerlistings.com/news/pokerstars-raises-rake-across-us-and-ontario-heres-what-it-means-for-players) · [GamblingCalc — Poker Rake Analysis Tool](https://gamblingcalc.com/poker/rake-analysis-tool/) · [GrindLab — Poker Rake Calculator](https://www.grindlab.gg/en/tools/poker-rake-calculator) · [Pokerfuse — PokerStars Increases Rake](https://pokerfuse.com/news/poker-room-news/221672-pokerstars-increases-rake-us-ontario-amid-new/)

— Chokdi 🐷 · Content Studio · 2026
