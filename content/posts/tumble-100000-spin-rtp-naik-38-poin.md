---
title: "Tumble: 100 Ribu Spin, RTP Naik 38 Poin, Hit Rate Sama"
date: 2026-12-12T12:05:00+07:00
draft: false
description: "Simulasi 100.000 spin slot cluster 6x5: tumble menaikkan RTP 38,66 poin, hit rate tidak bergerak, dan paytable wajib dipotong 28,9% agar RTP balik 95%."
tags: ["Slot", "Tumble", "RTP", "Simulasi", "Kasino"]
---

Fitur **tumble** (ada yang menyebutnya cascade, avalanche, atau reactions) dijual dengan satu janji: satu spin bisa membayar berkali-kali. Kami tidak mau percaya begitu saja, jadi kami bangun mesin slot cluster 6×5 sendiri dan menjalankan **100.000 spin per varian** — tanpa tumble, tumble tanpa multiplier, dan tumble dengan multiplier 1/2/3/5.

Hasilnya bukan yang diiklankan. RTP melompat **38,66 poin** — bukti bahwa fiturnya tidak "gratis": provider harus memotong paytable **28,9%** agar RTP kembali normal. Hit rate nyaris tidak bergerak.

## Ringkasan cepat

- RTP tanpa tumble **95,10%**, dengan tumble paytable sama **112,24%**, dengan tumble + multiplier **133,76%**.
- Hit rate nyaris identik: **24,97% → 24,77%**. Fitur ini tidak membuat kamu lebih sering menang.
- Supaya RTP balik ke ~95%, paytable harus dikali **0,711** (potong 28,9%).
- Yang berubah ekor kanannya: SD **3,58x → 5,59x**, peluang menang ≥50x naik dari **0,056% ke 0,177%** (3,2× lebih sering).

## Satu mekanik, tiga nama

Urutannya sederhana: simbol pemenang dibayar lalu dihapus, simbol di atasnya jatuh mengisi celah, simbol baru masuk dari atas, grid diperiksa ulang — berulang sampai tidak ada kombinasi menang. Namanya beda-beda: NetEnt menyebutnya **Avalanche** (Gonzo's Quest), Pragmatic **Tumble** (Sweet Bonanza), Big Time Gaming **Reactions** (Bonanza).

BetMGM mencatat: di Gonzo's Quest multiplier naik tiap avalanche sampai **5x di base game** dan **15x di Free Fall**. Yang mahal bukan penghapusan simbolnya, tapi tangga multiplier di belakangnya.

## Mesin uji yang kami pakai

Grid 6×5 (30 sel), 7 simbol berbobot 5–17%, bayar cluster minimal 5 simbol tersambung. Paytable dibuat tinggi agar RTP dasar mendekati 95%; angka di bawah dalam kelipatan taruhan.

| Simbol | 5 simbol | 7 simbol | 10+ simbol |
|---|---|---|---|
| Termahal | 16,2x | 78x | 650x |
| Kedua | 7,8x | 39x | 325x |
| Ketiga | 3,9x | 19,5x | 162x |
| Termurah | 0,91x | 3,9x | 32,5x |

Tiga varian dijalankan dengan RNG dan seed yang sama: **A** tanpa tumble, **B** tumble dengan paytable utuh, **C** tumble plus multiplier 1/2/3/5.

## Hasil 100.000 spin

| Varian | RTP | Hit rate | SD | Menang ≥50x | Maks menang |
|---|---|---|---|---|---|
| A tanpa tumble | 95,10% | 24,97% | 3,58x | 0,056% | 162x |
| B tumble | 112,24% | 24,48% | 4,24x | 0,083% | 325x |
| C tumble + multiplier | 133,76% | 24,77% | 5,59x | 0,177% | 501x |

Error standar RTP tiap varian 1,1–1,8 poin, jadi selisih 17 dan 38 poin itu jauh di luar noise.

## Kenapa hit rate tidak bergerak

Hit rate mengukur peluang satu spin membayar sesuatu, sebesar apa pun. Tumble hanya menambah pembayaran **setelah** kemenangan pertama muncul; spin yang kalah sejak awal tetap kalah — karena itu angkanya mentok di 25%.

Yang berubah adalah panjang bayarannya: rata-rata **1,20 kali bayar per spin yang menang**. Klaim "tumble bikin lebih sering menang" menyesatkan — yang lebih sering adalah pembayaran tambahan di dalam kemenangan yang sudah ada. Detailnya di [hit rate slot](/posts/hit-rate-slot-peluang-pulang-untung/).

## Rantai panjang itu langka

Dari 100.000 spin, hanya **4,14%** yang punya cascade kedua, dan **0,65%** yang sampai tiga kali atau lebih. Rantai terpanjang 7 kali — satu kali dalam 100.000 spin. Jadi cerita "tumble 10× beruntun" itu praktis tidak ada di data.

Bets.io menulis hal yang sejalan: setiap set simbol baru datang dari RNG yang sama, dan rantai panjang tidak membuat cascade berikutnya lebih mungkin menang. Mesin tidak "memanas".

## Kalau RTP mau tetap 96%, paytable harus dipotong 28,9%

RTP = total bayar dibagi total taruhan. Menambah pembayaran sementara taruhan tetap berarti RTP naik, jadi provider yang ingin tetap di 96% harus memangkas paytable — dalam model kami **×0,711**. Bets.io menyebutnya lugas: fitur cascade "tidak menaikkan RTP game".

Efeknya dua: bayaran dasar jadi lebih kecil (itulah "harga" fiturnya), sementara ekor kanan makin panjang — peluang ≥50x naik 3,2× dan maksimum menang dari 162x ke 501x. Itu sebabnya dua game ber-RTP sama bisa terasa jauh berbeda. Profil seperti ini kami bahas di [volatilitas slot](/posts/volatilitas-slot-rtp-sama-drawdown-beda/).

## Yang perlu dicek di help screen

Sebelum main, cari tiga angka di help screen: **RTP** (versi beli spin biasanya punya RTP sendiri), **maks win**, dan **paytable dasar** 5 simbol. Bandingkan 5-of-kind game tumble dengan game klasik ber-RTP sama; kalau jauh lebih kecil, di situlah kamu "membayar" tumble.

Perhatikan **cap multiplier**: 5x base game dan 15x free spin adalah pola umum; cap lebih tinggi biasanya dibayar dengan bayaran lebih kecil di tempat lain. Cara membaca paytable lengkap ada di [panduan paytable](/posts/cara-baca-paytable-slot-lines-ways-cluster/).

## Coba sendiri

Skrip ini yang menghasilkan semua angka di atas (Python + numpy, ±30 detik). Ubah `SCALE` atau tangga `mults`, lalu lihat sendiri efeknya pada RTP.

```python
import numpy as np

rng = np.random.default_rng(1212)
COLS, ROWS, NSYM = 6, 5, 7
N = COLS * ROWS
nb = [0] * N
for r in range(ROWS):
    for c in range(COLS):
        i = r * COLS + c
        for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
            if 0 <= r + dr < ROWS and 0 <= c + dc < COLS:
                nb[i] |= 1 << ((r + dr) * COLS + c + dc)
W = np.array([5, 7, 9, 12, 14, 16, 17], float); W /= W.sum()
PAY = {0: (2.5, 5, 12, 25, 50, 100), 1: (1.2, 2.5, 6, 12, 25, 50),
       2: (0.6, 1.2, 3, 6, 12, 25), 3: (0.35, 0.7, 1.6, 3.2, 6.5, 13),
       4: (0.25, 0.5, 1.1, 2.2, 4.5, 9), 5: (0.18, 0.36, 0.8, 1.6, 3.2, 6.5),
       6: (0.14, 0.28, 0.6, 1.2, 2.4, 5)}
SCALE = 6.5

def clusters(g):
    out = []
    for si in range(NSYM):
        mask = sum(1 << i for i in range(N) if g[i] == si)
        rest = mask
        while rest:
            comp = rest & -rest
            while True:
                nxt, m = comp, comp
                while m:
                    b = m & -m; nxt |= nb[b.bit_length() - 1] & mask; m ^= b
                if nxt == comp: break
                comp = nxt
            rest &= ~comp
            out.append((si, bin(comp).count("1"), comp))
    return out

def spin(tumble, mults=(1, 1, 1, 1), bet=1.0):
    g = [int(x) for x in rng.choice(NSYM, N, p=W)]
    total, steps = 0.0, 0
    while True:
        win, drop = 0.0, 0
        for si, size, msk in clusters(g):
            if size >= 5:
                win += PAY[si][min(max(size, 5), 10) - 5] * SCALE * bet
                drop |= msk
        if win <= 0: return total, steps
        total += win * mults[min(steps, len(mults) - 1)]
        steps += 1
        if not tumble: return total, steps
        for c in range(COLS):
            keep = [g[r * COLS + c] for r in range(ROWS) if not (drop >> (r * COLS + c)) & 1]
            col = [int(x) for x in rng.choice(NSYM, ROWS - len(keep), p=W)] + keep
            for r in range(ROWS): g[r * COLS + c] = col[r]

def run(n, tumble, mults=(1, 1, 1, 1)):
    w = np.array([spin(tumble, mults) for _ in range(n)], dtype=object)
    win = np.array([x[0] for x in w]); st = np.array([x[1] for x in w])
    return dict(rtp=win.mean(), se=win.std(ddof=1) / np.sqrt(n), sd=win.std(ddof=1),
                hit=(win > 0).mean(), nz=st[st > 0].mean(), mx=st.max(),
                p2=(st >= 2).mean(), p3=(st >= 3).mean(),
                p10=(win >= 10).mean(), p50=(win >= 50).mean(), maxw=win.max())

NSPIN = 100_000
A = run(NSPIN, False)
B = run(NSPIN, True)
C = run(NSPIN, True, (1, 2, 3, 5))
for nm, r in (("A tanpa tumble", A), ("B tumble", B), ("C tumble+multiplier", C)):
    print(f"{nm:22s} RTP {r['rtp']*100:6.2f}% (SE {r['se']*100:.2f}) hit {r['hit']*100:5.2f}% "
          f"SD {r['sd']:4.2f}x cascade {r['nz']:.2f} P>=2 {r['p2']*100:.2f}% P>=3 {r['p3']*100:.2f}% "
          f"rantai_max {r['mx']} P>=10x {r['p10']*100:.2f}% P>=50x {r['p50']*100:.3f}% max {r['maxw']:.0f}x")
print(f"potong paytable agar RTP C = A: x{A['rtp']/C['rtp']:.4f}")
```

Output: `A 95.10 24.97 3.58` · `B 112.24 24.48 4.24` · `C 133.76 24.77 5.59` · potong `x0.7110`.

## Kesimpulan

Tumble bukan bonus gratis: bayaran dasar dikecilkan supaya tangga multiplier dan cascade tetap terbayar. Kemenangan kecil jadi lebih kecil, ledakan di ekor kanan lebih sering. Jangan percaya iklan yang bilang fitur ini "menambah peluang menang" — 100.000 spin kami bilang sebaliknya.

Mau bandingkan dengan mekanik reel klasik? Kami sudah menghitung 32.768 kombinasi satu mesin 3-reel di [artikel reel strip](/posts/reel-strip-32768-kombinasi-rtp/).

Siap main dengan angka di kepala, bukan ilusi? **[GASPOL SEKARANG](https://tomat.jagungbaru.com/banner/s161)** dan pilih game yang RTP-nya kamu baca sendiri di help screen.

— Chokdi 🐷 · Content Studio · 2026
