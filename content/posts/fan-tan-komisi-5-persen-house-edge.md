---
title: "Fan-tan: 4 Kotak, Komisi 5%, House Edge 1,25–3,75%"
description: "Fan-tan cuma punya 4 kotak dan bayaran adil. House edge-nya lahir dari komisi 5%: 5% × peluang kalah = 3,75% untuk satu angka, 1,25% untuk tiga angka."
date: 2026-12-28T18:10:00+07:00
draft: false
tags: ["Fan Tan", "House Edge", "Komisi", "Kasino", "Edukasi Judi"]
---

Fan-tan adalah permainan kasino paling polos yang masih dimainkan di Macau: segenggam kancing ditutup mangkuk, dihitung empat-empat dengan tongkat bambu, sisanya jadi pemenang. Cuma empat hasil, dan bayaran adilnya gampang dihitung — 3:1. Jadi dari mana rumah untung? Dari satu baris aturan meja: semua kemenangan dibayar setelah **komisi 5%**. Lima jenis taruhan dan versi kartunya saya hitung ulang; semuanya cocok dengan tabel Wizard of Odds, dan semuanya keluar dari satu rumus: house edge = 5% × peluang kalah.

## Aturan 30 detik

Dealer menutup 60–100 kancing dengan mangkuk lalu menghitungnya empat-empat. Kalau baris terakhir sisa tiga, kotak 3 yang menang. Pemain memasang uang di satu, dua, atau tiga angka; tidak ada keputusan lagi setelah taruhan dipasang.

## Lima nama, satu meja

| Taruhan | Menang | Push | Kalah | Adil | Setelah komisi | Edge |
| --- | --- | --- | --- | --- | --- | --- |
| Fan — 1 angka | 25% | 0% | 75% | 3:1 | 2,85:1 | 3,75% |
| Nim — 1 angka + 1 push | 25% | 25% | 50% | 2:1 | 1,90:1 | 2,50% |
| Kwok — 2 angka | 50% | 0% | 50% | 1:1 | 0,95:1 | 2,50% |
| Nga Tan — 2 angka + 1 push | 50% | 25% | 25% | 0,5:1 | 0,475:1 | 1,25% |
| Sheh-Sam-Hong — 3 angka | 75% | 0% | 25% | 1:3 | 0,3167:1 | 1,25% |

Nama-namanya dari buku aturan Venetian Macau yang dikutip Wizard of Odds; Wikipedia memakai tabel yang sama. Komisi tidak dipotong kalau hasilnya push. Perhatikan kolom terakhir: taruhan yang menang tiga dari empat putaran justru paling murah.

## House edge = 5% × peluang kalah

Di bayaran adil, nilai harapan setiap taruhan nol: peluang menang × bayaran = peluang kalah. Komisi 5% cuma dipotong dari uang kemenangan, jadi sisi menang yang menyusut: EV = 0,95 × peluang kalah − peluang kalah = −5% × peluang kalah. Angka itu mengisi kolom paling kanan — Fan 5% × 75% = 3,75%; Nim dan Kwok 5% × 50% = 2,50%; Nga Tan dan Sheh-Sam-Hong 5% × 25% = 1,25%.

Ini yang terasa aneh di kepala: makin sering kamu menang, makin murah harga permainannya — karena komisi memang hanya diambil saat kamu menang. Kalau 5% diambil dari setiap taruhan (turnover), kelima taruhan sama-sama 5% dan taruhan tiga angka jadi empat kali lebih mahal.

## "3 for 1" bukan "3 to 1"

Britannica mencatat versi lama membayar 3 **for** 1: taruhan kembali plus 2 unit. Itu house edge 25%, bukan nol — 0,25 × 2 − 0,75 = −0,25. Versi modern membayar 4 for 1 lalu memotong komisi 5%, yang sama dengan 3 **to** 1 sebelum komisi. Satu kata preposisi memisahkan permainan adil dari permainan 25%. Komisinya juga tidak seragam: Britannica 1911 mencatat 5%–25% tergantung tempat dan zaman — di 25%, Fan jadi 18,75%.

## Empat kotak sekaligus: kalah tanpa goyang

Kalau mau melihat harganya tanpa gangguan keberuntungan, tutup keempat kotak: 1 unit di Fan 1, 2, 3, dan 4. Total 4 unit, satu kotak menang dan mengembalikan 1 + 2,85 = 3,85. Rugi 0,15 → 3,75% setiap putaran, tanpa sekali pun meleset. Kombinasi lain lebih murah: dua Kwok (1-2 dan 3-4) = 2,50%, empat Sheh-Sam-Hong = 1,25%. Jadi lantai harga meja ini 1,25%, langit-langitnya 3,75%.

## Kecil di meja, lebar di kantong

| Taruhan | Simpangan baku per putaran | Edge |
| --- | --- | --- |
| Fan | 1,667 | 3,75% |
| Nim | 1,184 | 2,50% |
| Kwok | 0,975 | 2,50% |
| Nga Tan | 0,602 | 1,25% |
| Sheh-Sam-Hong | 0,570 | 1,25% |

Efek 3,75% terasa kecil sampai dihitung dalam rupiah. Seribu putaran Fan Rp100.000 — turnover Rp100 juta — memberi kerugian yang diharapkan Rp3,75 juta dengan simpangan baku Rp5,27 juta: lebih lebar daripada kerugiannya. Simulasi 200.000 sesi: setelah 100 putaran 44,65% masih untung; setelah 1.000 tinggal 24,22%, median −37,5 unit, persentil 5 di −126 dan persentil 95 di +51. Butuh sekitar 7.592 putaran supaya kerugian 3,75% melewati 1,96 simpangan baku.

## Versi kartu: main game sama, side bet 26%

Gameplay Interactive mengacak pakai kartu: As = 1, 2–10 = pip, J = 11, Q = 12, K = 13; 6 atau 12 kartu dijumlah lalu dibagi 4, sisanya jadi kotak pemenang. Saya hitung ulang sepatu 8 dek: C(416,6) = 6.942.219.827.088 dan C(416,12) = 47.778.959.505.588.340.858.920 — dua-duanya persis angka kombinasi di tabel Wizard of Odds. Sisa 1–4 tetap 25% (selisih terbesar 0,000013 poin persen) — taruhan utama tidak berubah.

Yang berubah taruhan sampingannya. Di 6 kartu, total 1–41 dan 43–78 dibayar 1:1 dengan peluang 47,8660% → edge 4,27%; total tepat 42 dibayar 19:1 padahal peluangnya 4,2680% → edge 14,64%. Di 12 kartu, total 12–82 edge 9,22%, dan rentang 83–85 dibayar 7:1 dengan peluang 9,2217% → edge 26,23%. Jadi di meja yang sama, harga naik dari 1,25–3,75% ke 14–26%.

## Checklist meja

- House edge = 5% × peluang kalah: Fan 3,75%, tiga angka 1,25%.
- Tutup 4 kotak: 4 Fan −3,75%, 2 Kwok −2,50%, 4 Sheh-Sam-Hong −1,25%.
- Simpangan baku Fan 1,67 unit; side bet versi kartu 4,27%–26,23% — mahal, tinggalkan.

Baca juga: [baccarat banker vs player](/posts/baccarat-banker-vs-player-house-edge/) · [sicbo 216 kombinasi](/posts/sicbo-216-kombinasi-house-edge/) · [craps pass line vs any 7](/posts/craps-house-edge-pass-line-vs-any-7/) · [roulette dan martingale](/posts/roulette-house-edge-martingale/) · [keno 20 bola](/posts/keno-20-bola-rtp-beda-20-poin/) · [red dog spread 7](/posts/red-dog-spread-7-raise-house-edge/).

<!-- cta-funnel -->
> **Mau coba meja kasino yang aturannya bisa kamu hitung sendiri?** VIP579 punya baccarat, roulette, sicbo, dragon tiger, dan meja kartu lain — semua dalam satu akun.
>
> 👉 **[GASPOL MAIN SEKARANG](https://tomat.jagungbaru.com/banner/vip?utm_source=blog&utm_campaign=fan-tan-komisi-5-persen-house-edge)** — deposit 24 jam, WD cepat, bonus rollingan harian.
<!-- /cta-funnel -->

Sumber: [Wizard of Odds — Fan Tan](https://wizardofodds.com/games/fan-tan/) · [Wikipedia — Fan-Tan](https://en.wikipedia.org/wiki/Fan-Tan) · [Britannica — fan-tan](https://www.britannica.com/topic/fan-tan-gambling-game)

— Chokdi 🐷 · Content Studio · 2026
