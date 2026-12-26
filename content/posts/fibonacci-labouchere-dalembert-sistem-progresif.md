---
title: "Fibonacci, Labouchere, D'Alembert: Sistem Taruhan Progresif"
description: "Aturan Fibonacci, Labouchere, dan D'Alembert: tangga taruhan, modal untuk 10 kalah beruntun, dan kenapa EV-nya tetap −2,70% di roulette."
date: 2026-12-26T18:18:00+07:00
draft: false
tags: ["Casino", "Roulette", "Sistem Taruhan", "Peluang"]
---

Martingale bukan satu-satunya sistem yang menjual janji "menang kecil tapi sering". Ada tiga lagi di meja roulette: **D'Alembert**, **Fibonacci**, dan **Labouchere**. Semua menaikkan taruhan setelah kalah — tangganya beda, dan itu mengubah berapa modal yang harus disiapkan.

Satu hal tidak berubah: di roulette satu nol, tiap rupiah yang diputar membawa kerugian harapan 1/37 = 2,703%. Angka di sini dari simulasi [Wizard of Odds](https://wizardofodds.com/gambling/labouchere/) (miliaran sesi per sel) plus simulasi 200.000 sesi Labouchere 1-2-3 milik saya.

## Tiga cara menaikkan taruhan

| Sistem | Setelah kalah | Setelah menang |
| --- | --- | --- |
| Datar | tetap 1 unit | tetap 1 unit |
| D'Alembert | +1 unit | −1 unit |
| Fibonacci | naik satu anak tangga | turun dua anak tangga |
| Labouchere | tambahkan taruhan tadi ke ujung daftar | coret angka paling kiri dan paling kanan |
| Martingale | ×2 | kembali ke 1 unit |

Wizard of Odds merangkum ketiganya: *"usually results in a session win, but at the expense of huge losses when it doesn't."*

## D'Alembert: naik satu, turun satu

Ini yang paling kalem. Setelah kalah tambah 1 unit, setelah menang kurangi 1 unit, lantai di 1. Urutan menang-kalah tidak penting — hanya jumlahnya: WoO menulis *"it doesn't matter in what order wins and losses are, like flat betting."*

Kalau kalah lebih banyak, hasil akhirnya `W − D(D+1)/2`, dengan W = jumlah menang dan D = selisih kalah − menang.

| Menang | Kalah | Hasil |
| --- | --- | --- |
| 10 | 13 | +4 |
| 15 | 19 | +5 |
| 22 | 28 | +1 |
| 30 | 37 | +2 |

Kalah 28 kali dan menang 22 kali masih tutup +1 unit. Di simulasi WoO, modal 100 unit mencapai +1 unit di **98,52%** sesi: 4,371 taruhan, 18,119 unit diputar, rugi harapan **0,490 unit**. Yang gagal (1,48%) rata-rata hilang 33 unit.

## Fibonacci: 1-1-2-3-5-8 dan aturan turun dua

Deretnya 1, 2, 3, 5, 8, 13, 21, 34, 55, 89. Kalah → naik satu anak tangga; menang → turun dua. WoO menyarankan mulai dari angka 1 kedua — mulai dari 1 pertama membuat separuh sesi berakhir imbang.

WoO: Fibonacci dan Labouchere berhasil selama pemain menang minimal 1/3 taruhan uang genap — jauh di bawah 48,65% yang tersedia di roulette.

| Taruhan ke | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Unit | 1 | 2 | 3 | 5 | 8 | 13 | 21 | 34 | 55 | 89 |
| Kumulatif | 1 | 3 | 6 | 11 | 19 | 32 | 53 | 87 | 142 | 231 |

Dengan modal 142 unit, WoO mencatat **99,06%** sesi mencapai +1 unit: 3,29 taruhan, 12,675 unit diputar, rugi harapan 0,343 unit. Artinya 0,94% sesi yang gagal hilang rata-rata 36 unit — 36 kali targetnya.

## Labouchere: daftar angka yang dicoret

Mulai dari daftar `1-2-3` (target 6 unit). Taruhan = angka paling kiri + paling kanan: 1+3 = 4. Menang → coret keduanya (sisa `2`). Kalah → taruhan tadi ditambahkan ke ujung kanan: `1-2-3-4`, taruhan 5.

Empat kalah beruntun: 4, 5, 6, 7 — 22 unit hilang, daftar `1-2-3-4-5-6-7`, taruhan 8. Sepuluh kalah: 85 unit hilang, taruhan 14.

[Wikipedia](https://en.wikipedia.org/wiki/Labouch%C3%A8re_system): dengan x menang, y kalah, z angka awal, daftar kosong saat `x ≥ (y+z)/2` — butuh menang ~1/3 kali plus tiga kemenangan ekstra.

Simulasi 200.000 sesi saya, roulette satu nol, target 6 unit:

| Modal | Sesi sukses | Taruhan rata² | Turnover | Rugi harapan | Taruhan terbesar (p95) | Modal habis |
| --- | --- | --- | --- | --- | --- | --- |
| 50 unit | 85,50% | 5,44 | 33,85 | −0,926 | 16 | 0,55% |
| 100 unit | 92,02% | 6,22 | 48,36 | −1,221 | 26 | 0,24% |
| 250 unit | 96,41% | 6,89 | 72,15 | −1,937 | 45 | 0,06% |

Untuk menang 6 unit, rata-rata 48,36 unit diputar — delapan kali targetnya. WoO dengan daftar sepuluh angka (target 10, modal 100): **88,01%** sukses, 20,070 taruhan, 117,939 unit, rugi harapan 3,188.

## Modal untuk 10 kalah beruntun

| Kalah beruntun | Datar | D'Alembert | Fibonacci | Labouchere 1-2-3 | Martingale | Peluangnya |
| --- | --- | --- | --- | --- | --- | --- |
| 5 | 5 | 15 | 19 | 30 | 31 | 3,57% |
| 10 | 10 | 55 | 231 | 85 | 1.023 | 0,13% |
| 15 | 15 | 120 | 2.582 | 165 | 32.767 | 0,005% |

```python
def fib_bets(n):
    a, b = 1, 2
    out = []
    for _ in range(n):
        out.append(a)
        a, b = b, a + b
    return out

for n in (5, 8, 10, 12):
    print(n, sum(fib_bets(n)), 2**n - 1, n*(n+1)//2, sum(range(4, n+4)))
# 5 19 31 15 30
# 10 231 1023 55 85
```

Selisihnya jauh: setelah 10 kalah beruntun, martingale sudah menghabiskan 1.023 unit, Fibonacci 231, Labouchere 85. Peluang 10 kalah beruntun sama untuk semuanya — 0,1275%, sekitar 1 dari 784.

## Kenapa semuanya tetap 2,70%

Satu rumus: **kerugian harapan = 2,703% × total unit yang diputar**. Cek ke tabel WoO: D'Alembert 18,119 × 2,703% = 0,490 ✓ · Fibonacci 12,675 × 2,703% = 0,343 ✓ · Labouchere 117,939 × 2,703% = 3,188 ✓. Tiga sistem, tiga angka, satu rasio.

Sistem progresif tidak mengubah peluang menang — hanya kapan kamu berhenti dan berapa banyak yang berputar. Sama seperti [martingale](/posts/roulette-house-edge-martingale/) dan [paroli](/posts/paroli-1-2-4-kebalikan-martingale/), ia cuma mengatur bentuk risiko.

## Empat jebakan

1. **"99% sesi menang" bukan profit.** Fibonacci 142 unit menang 99,06% sesi; 0,94% sisanya hilang 36 unit. Harapan total tetap −0,343.
2. **Batas meja memotong tangga.** Labouchere tumbuh linear, Fibonacci dan Martingale eksponensial — di meja limit 500 unit keduanya berhenti sebelum pulih.
3. **Ganti sistem tidak mengubah house edge.** Roulette dua nol 5,26% menggandakan semua kerugian — lihat [0 vs 00](/posts/roulette-0-vs-00-house-edge-270-vs-526/).
4. **Turnover adalah pajaknya.** Target kecil = putaran kecil = rugi harapan kecil, tapi bukan nol. Ukuran taruhan hitung dengan [kelly criterion](/posts/kelly-criterion-ukuran-taruhan-bankroll/).

## Checklist

1. Tetapkan unit dan target sebelum taruhan pertama; hitung modal untuk 10 kalah beruntun sistemmu.
2. Pakai tabel di atas — jangan mengira-ngira.
3. Bandingkan EV per unit yang diputar, bukan EV per sesi.
4. Bandingkan meja: [baccarat](/posts/baccarat-banker-vs-player-house-edge/) 1,06% dan [sicbo](/posts/sicbo-216-kombinasi-house-edge/) 2,78% lebih murah dari roulette.

<!-- cta-funnel -->
> **Mau coba hitung sendiri di meja sungguhan?** VIP579 punya roulette live dan meja kasino lengkap — bawa tabel ini, bukan harapan.
>
> 👉 **[GASPOL MAIN SEKARANG](https://tomat.jagungbaru.com/banner/vip?utm_source=blog&utm_campaign=fibonacci-labouchere-dalembert-sistem-progresif)** — deposit 24 jam, WD cepat, bonus rollingan harian.
<!-- /cta-funnel -->

Sumber: [Wizard of Odds — Labouchere Betting System](https://wizardofodds.com/gambling/labouchere/) · [Wizard of Odds — Fibonacci Betting System](https://wizardofodds.com/gambling/fibonacci/) · [Wizard of Odds — D'Alembert Betting System](https://wizardofodds.com/gambling/dalembert-betting-system/) · [Wikipedia — Labouchère system](https://en.wikipedia.org/wiki/Labouch%C3%A8re_system)

— Chokdi 🐷 · Content Studio · 2026
