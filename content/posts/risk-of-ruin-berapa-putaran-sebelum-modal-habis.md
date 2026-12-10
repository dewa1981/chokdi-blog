---
title: "Modal Rp 1 Juta, Taruhan Rp 10 Ribu: Habis di Putaran 379"
description: "RTP 96,5% bukan jaminan modal tahan lama. Simulasi 20.000 sesi: taruhan 1% modal bikin separuh sesi habis di putaran ke-379. Ukuran taruhan menentukan."
date: 2026-12-10T12:10:00+07:00
draft: false
tags: ["Risk of Ruin", "Bankroll", "Matematika Taruhan", "RTP Slot", "Edukasi Judi", "Manajemen Modal"]
---

Pemain biasanya memilih game dari RTP-nya: makin dekat 100%, makin bagus. Pertanyaannya sendiri sering salah. Yang menentukan modal bertahan atau tidak bukan cuma RTP, tapi berapa besar taruhan dibanding modal — dan berapa putaran yang kamu rencanakan untuk dimainkan.

Artikel ini mengukur hal yang jarang dihitung: peluang modal habis, dan berapa putaran yang tersedia sebelum itu terjadi — pada RTP yang sama.

## 💀 Ruin bukan kalah — ruin berarti tidak bisa pasang lagi

**Risk of ruin** adalah peluang kehilangan seluruh modal sampai tidak bisa memasang taruhan lagi. Bukan sesi yang berakhir minus, bukan saldo yang menipis. Ruin berarti sisa modal lebih kecil dari satu taruhan.

Wikipedia mendefinisikan gambler's ruin lebih keras: pemain dengan nilai harapan non-positif akan **akhirnya bangkrut, apa pun sistem taruhannya**. Bukan karena bandar curang, bukan karena mesin diatur — matematikanya memang begitu.

Bedanya penting. Kalah Rp 300 ribu lalu pulang masih bisa dicicil besok. Ruin tidak punya besok.

## 🧪 Simulasi: 20.000 sesi, modal Rp 1 juta

Modelnya dibuat transparan: slot dengan RTP tepat 96,5%, hit rate 28,1%, payout 0 sampai 4.384 kali taruhan, simpangan baku 16,2 kali taruhan per putaran — kategori volatilitas tinggi. Modal Rp 1 juta, 20.000 sesi, maksimal 10.000 putaran per sesi, taruhan tetap. Ruin dicatat saat sisa modal lebih kecil dari satu taruhan.

Kode di bawah versi kecilnya yang bisa kamu jalankan sendiri dalam hitungan detik:

```python
import numpy as np

rng  = np.random.default_rng(20261210)
mult = np.array([0, .4, .6, 1, 1.5, 2.5, 5, 10, 25, 50, 100, 500, 3075], float)
prob = np.array([.719, .10, .06, .04, .03, .02, .015, .01, .004,
                 .0015, .0004, .00009, .00001])
mult *= 0.965 / (mult * prob).sum()          # paksa RTP tepat 96,5%

modal, taruhan, sesi, putaran = 1_000_000, 10_000, 2_000, 5_000
habis = []
for _ in range(sesi):
    sisa = modal + np.cumsum(rng.choice(mult, putaran, p=prob) * taruhan - taruhan)
    kena = np.flatnonzero(sisa < taruhan)
    habis.append(kena[0] + 1 if kena.size else 0)

habis = [h for h in habis if h]
print(len(habis), "dari", sesi, "bangkrut | median putaran", int(np.median(habis)))
```

Hasilnya: **1.886 dari 2.000 sesi bangkrut, median di putaran 371**. Simulasi besarnya (20.000 sesi × 10.000 putaran) memberi median 379 — selisih 2% cuma soal ukuran sampel.

## 📊 Hasil: taruhan 1% modal, separuh sesi habis di putaran ke-379

| Taruhan | % modal | Habis ≤ 1.000 putaran | Habis ≤ 10.000 putaran | Median putaran habis |
|---|---|---|---|---|
| Rp 1.000 | 0,1% | 0,0% | 54,3% | **5.898** |
| Rp 5.000 | 0,5% | 48,6% | 93,7% | **965** |
| Rp 10.000 | 1% | 79,0% | 97,2% | **379** |
| Rp 25.000 | 2,5% | 92,9% | 98,8% | **103** |
| Rp 50.000 | 5% | 96,8% | 99,4% | **39** |

Baris pertama dan ketiga adalah pelajaran utamanya. Modal sama, RTP sama, yang berbeda cuma ukuran taruhan — dan median umur modal melompat dari 379 ke 5.898 putaran, **15,6 kali lebih panjang**. Bukan karena yang satu lebih beruntung: yang satu membagi modalnya jadi 1.000 potongan, yang lain cuma 100.

## 🧮 Aritmetika yang lebih cepat dari simulasi

Ada satu baris yang menjelaskan hampir semuanya: **rugi harapan = putaran × taruhan × house edge**.

Taruhan 1% modal × 1.000 putaran = 10 kali modal berputar. House edge 3,5% memakan 0,35 modal — 35% modal hilang sebagai rata-rata, sebelum urusan sial. Di taruhan 5%, 1.000 putaran berarti 50 kali turnover dan 175% modal: kamu bermain dengan uang yang secara statistik belum tentu ada.

Itu sebabnya tabel di atas tidak linier. Kelipatan taruhan menaikkan kerugian harapan secara lurus, tapi menaikkan peluang ruin jauh lebih cepat. Perilaku ini yang dibahas lebih detail di [kenapa volatilitas mengubah perjalanan modal](/posts/volatilitas-slot-rtp-sama-drawdown-beda/) dan [hitungan rugi per jam](/posts/rugi-per-jam-house-edge-hitungan-main-lama/).

## 🎲 Roulette: modal 50 unit, peluang dobel cuma 6,3%

Untuk taruhan genap 1:1 rumusnya sudah ada sejak abad ke-17. Dengan modal *i* unit, target *N* unit, dan peluang menang *p*:

```
P = (1 − (q/p)^i) / (1 − (q/p)^N)      q = 1 − p
```

Roulette single-zero: p = 18/37, q/p = 1,0556. Modal 50 unit dengan target dobel → peluang berhasil **6,3%**. Dengan 10 unit, peluangnya 36,8%; dengan 100 unit, tinggal 0,45%.

House edge-nya cuma 2,7%, tapi peluang dobel sebelum habis cuma 6,3%. Di sinilah "cuma rugi sedikit" berubah jadi "hampir pasti habis kalau main lama" — dan itu tanpa mesin curang, tanpa RTP palsu.

## ✅ Yang benar-benar bisa dikontrol

1. **Taruhan ≤ 0,5% modal.** Di simulasi, 0,5% memberi median 965 putaran; 1% cuma 379.
2. **Anggarkan dalam putaran, bukan jam.** "Main dua jam" tidak berarti apa-apa; "300 putaran" bisa dihitung.
3. **Batas kerugian ditetapkan sebelum duduk**, bukan setelah modal tinggal separuh.
4. **Tambah modal, jangan tambah taruhan.** Efeknya ke peluang ruin jauh lebih besar daripada mengejar RTP 0,2% lebih tinggi.

Kalau mau menghitung ukuran taruhan yang optimal secara matematis, [rumus Kelly](/posts/kelly-criterion-ukuran-taruhan-bankroll/) memberi batas atasnya — dan untuk hampir semua meja kasino, jawabannya adalah nol.

## 🎯 Kesimpulan

RTP 96,5% bukan janji. Itu rata-rata dari jutaan putaran yang sebagian besar pemain tidak akan pernah selesaikan, karena modalnya habis di tengah jalan. Yang bisa dikontrol cuma dua: besar taruhan relatif modal, dan kapan berhenti. Sisanya bukan strategi — itu keberuntungan yang dipinjam.

Kalau mau lihat promo dengan syarat yang ditulis terbuka dan rollover yang tidak menggerus nilai, [cek halaman Slot161](https://tomat.jagungbaru.com/banner/s161) dan hitung sendiri angkanya pakai rumus di atas.

— Chokdi 🐷 · Content Studio · 2026

---

**Sumber:** [Wikipedia — Gambler's ruin](https://en.wikipedia.org/wiki/Gambler%27s_ruin) · [Wolfram MathWorld — Gambler's Ruin](https://mathworld.wolfram.com/GamblersRuin.html) · [MathPages — The Gambler's Ruin](https://www.mathpages.com/home/kmath084/kmath084.htm)
