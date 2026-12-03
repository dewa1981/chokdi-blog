---
title: "Sakong: 22.100 Tangan, Tiga Versi Aturan, dan 9,95% yang Selalu Dibayar"
date: 2026-12-03T12:05:00+07:00
draft: false
tags: ["Kasino", "Sakong", "Bandar Sakong", "Matematika Taruhan", "House Edge"]
---

Sakong kelihatan permainan paling gampang di meja: tiga kartu, jumlahkan, ambil angka terakhirnya. Justru karena sederhana, semua kekeliruan pindah ke satu tempat — **aturan mejanya**. Jadi saya berhenti membaca panduan dan mulai menghitung: **22.100 tangan** dari 52 kartu, lalu **407.170.400 pembagian kartu** bandar-vs-pemain.

## Tiga halaman panduan, tiga versi aturan

Satu halaman menulis "nilai tertinggi 10" — padahal total tiga kartu selalu 0–9. Halaman lain menjanjikan "3 gambar K-Q-J bayar 2x" — padahal K-Q-J = 0+0+0 = **nilai 0**, tangan paling lemah di meja. Yang konsisten cuma satu: **seri berarti bandar menang**, dan itulah satu-satunya aturan yang menentukan siapa bayar.

## Sepuluh nilai, dan yang paling sering justru paling lemah

| Nilai | Tangan | Peluang | Menang | Seri | Kalah |
|---|---|---|---|---|---|
| 0 | 2.368 | **10,715%** | 0,00% | 10,69% | 89,31% |
| 1 | 2.208 | 9,991% | 10,72% | 9,99% | 79,30% |
| 2 | 2.160 | 9,774% | 20,71% | 9,76% | 69,52% |
| 3 | 2.208 | 9,991% | 30,48% | 9,99% | 59,53% |
| 4 | 2.160 | 9,774% | 40,48% | 9,76% | 49,76% |
| 5 | 2.208 | 9,991% | 50,25% | 9,99% | 39,76% |
| 6 | 2.160 | 9,774% | 60,24% | 9,76% | 29,99% |
| 7 | 2.208 | 9,991% | 70,01% | 9,99% | 20,00% |
| 8 | 2.160 | 9,774% | 80,01% | 9,76% | 10,23% |
| 9 | 2.208 | 9,991% | 89,78% | 9,99% | **0,23%** |

Sebarannya terbalik dari dugaan: **nilai 0 paling sering keluar (10,715%)** karena ada 16 kartu bernilai nol (10, J, Q, K), bukan 4; nilai genap 2/4/6/8 paling jarang (9,774%), ganjil pas 9,991%. Jadi tangan yang paling sering kamu pegang adalah yang **tidak pernah menang** — dan nilai 9 pun bisa kalah 0,23%, hanya oleh triple lawan.

## 407 juta deal: menang persis sama dengan kalah

Menang **183.324.160 (45,0239%)**, kalah **183.324.160 (45,0239%)**, seri **40.522.080 (9,9521%)**. Sama sampai digit terakhir — bukan kebetulan, deck-nya simetris untuk dua tangan yang saling mengeluarkan kartu. Jadi EV pemain cuma ditentukan satu hal: **siapa yang mengambil seri**. Kalau seri milik bandar, EV = **−9,9521%** per tangan; kalau seri push, EV = **0,0000%** — persis mekanisme [AduQ tanpa bandar](/posts/aduq-tanpa-bandar-peluang-seri-house-edge/) dan [Bandar Ceme](/posts/bandar-ceme-seri-bandar-house-edge/).

## Satu baris aturan = 9,95 poin persen

| Aturan meja | EV pemain |
|---|---|
| Bandar menang saat seri (aturan umum) | −9,95% |
| Seri push atau ronde diulang | 0,00% |
| "3 gambar" dinaikkan di atas semua total | −9,77% |
| Bandar menang seri + triple dibayar 2:1 | −9,72% |
| Bandar menang seri + triple dibayar 3:1 | −9,48% |

3 gambar di atas total cuma menggeser 0,19 poin, dan bonus triple 3:1 cuma mengembalikan **0,47 poin** dari 9,95 poin yang diambil aturan seri.

## Triple: 52 tangan, bonusnya nyaris tak terasa

Peluang dapat triple = 52/22.100 = **0,2353%**, sekitar 1 dari 425 tangan. Triple menang 99,8697%: AAA tidak terkalahkan, 2-2-2 kalah ke 12 triple di atasnya (0,2605%). Dalam 100 ronde, peluang melihat minimal satu triple sendiri cuma **20,99%**; 200 ronde baru 37,57% — itu sebabnya bonus triple, bahkan 3x, cuma menyumbang 0,47 poin.

## Jackpot Rp1.000 per putaran: EV hadiahnya Rp670

| Kombinasi | Tangan | Peluang | Hadiah | EV per putaran |
|---|---|---|---|---|
| 3 gambar (KQJ, KKQ, KKJ, QQJ, JJK, JJQ) | 184 | 0,8326% | Rp50.000 | Rp416 |
| 10-10-10 | 4 | 0,0181% | Rp200.000 | Rp36 |
| J-J-J | 4 | 0,0181% | Rp300.000 | Rp54 |
| Q-Q-Q | 4 | 0,0181% | Rp400.000 | Rp72 |
| K-K-K | 4 | 0,0181% | Rp500.000 | Rp90 |

Total EV hadiah **Rp670 per putaran**, biayanya Rp1.000 — pot AAA harus di atas **Rp1.825.000** agar impas. Baris teratas itu tangan bernilai 0: yang kamu beli bukan kemenangan, tapi tiket undian.

## Kalau kamu yang jadi bandar

Di meja bandar bergilir, −9,95% itu bukan milik "rumah", tapi milik siapa pun yang duduk sebagai bandar. Bandar melawan 6 pemain dengan taruhan Rp100.000 mendapat **+Rp59.713 per ronde**; pemain yang selalu di posisi pemain kehilangan **Rp995.210 per 100 ronde** — bukan karena sial, tapi karena 9,95% dipotong tiap tangan.

<!-- cta-funnel -->
**Mau main di meja yang aturan seri dan biaya jackpotnya ditulis terbuka?** VIP579 membuka meja kartu limit kecil sampai besar, dan aturan tiap meja bisa dibaca sebelum taruhan pertama — [klaim akses meja VIP di sini](https://tomat.jagungbaru.com/banner/vip?utm_source=blog&utm_campaign=sakong-3-kartu-aturan-seri-9-95-persen).

## Penutup

Sakong selesai secara matematis begitu kartu dibagi: 22.100 tangan, 407 juta deal, simetris sampai digit terakhir. Yang tidak simetris: satu baris aturan. Di meja yang seri-nya jujur, EV-nya nol seperti [AduQ](/posts/aduq-tanpa-bandar-peluang-seri-house-edge/); di meja yang seri-nya jadi milik bandar, dia lebih mahal dari [sicbo](/posts/sicbo-216-kombinasi-house-edge/) — dan bedanya cuma kelihatan kalau aturan dibaca dulu.

— Chokdi 🐷 · Content Studio · 2026
