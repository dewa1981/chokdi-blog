---
title: "Big Road Baccarat: 35 Kolom per Sepatu, Streak 8 di 1 dari 4"
description: "Big Road cuma mencatat, bukan meramal. Dari 60.000 sepatu 8 deck: setelah 5 Banker beruntun peluang Banker lagi 50,58%, dan 1 dari 4 sepatu punya streak 8."
date: 2026-12-17T18:05:00+07:00
draft: false
tags: ["Kasino", "Baccarat", "Big Road", "House Edge", "Matematika Taruhan"]
---

Di setiap meja baccarat live ada layar dengan lima papan: Bead Plate, Big Road, lalu tiga papan turunan — Big Eye Boy, Small Road, Cockroach Pig. Banyak pemain membacanya seperti ramalan. Padahal kelima papan itu cuma catatan hasil 70 tangan terakhir. Pertanyaannya satu: apakah catatan itu mengubah peluang tangan berikutnya? Kami enumerasi 8 deck — cocok 12 digit dengan tabel Wizard of Odds — lalu menjalankan 60.000 sepatu simulasi. Jawabannya: tidak.

## Lima papan, satu sumber

Bead Plate mencatat satu bulatan per tangan — merah Banker, biru Player, hijau Tie — diisi turun lalu pindah kolom setelah enam baris.

Big Road merangkumnya jadi kolom: sisi yang sama ditumpuk ke bawah, ganti sisi berarti kolom baru. Tie cuma jadi garis hijau di bulatan terakhir. Kalau satu sisi menang lebih dari enam kali, bulatan memutar ke kanan — itu "dragon tail".

Tiga papan sisanya turunan Big Road, bukan catatan hasil: Big Eye Boy membandingkan kolom satu langkah ke kiri, Small Road cycle 2, Cockroach Pig cycle 3. Merah kalau panjang kolom terlihat "teratur", biru kalau berubah. Tidak ada yang membaca kartu. Aturannya ada di [WGM8](https://wgm8.com/baccarat%CA%BCs-roads%CB%AE-explained/), [manual Microgaming di livedealer](https://www.livedealer.org/the-baccarat-roadmap-manual/), [dokumen Washington State Gaming Commission](https://wsgc.wa.gov/sites/default/files/2024-06/Baccarat%20Game%20Description_WA-specific_v2.3.1.pdf), dan [Wizard of Odds](https://wizardofodds.com/games/baccarat/history/).

## 70 tangan jadi 35 kolom

Delapan deck memberi 70–80 tangan per sepatu. Kami simulasikan 200.000 sepatu 70 tangan (tie dibuang, peluang Banker 50,6825%):

| Ukuran | Angka |
| --- | --- |
| Kolom Big Road per sepatu | rata-rata 35,50 · median 36 |
| 90% sepatu | 29–42 kolom |
| Panjang kolom rata-rata | 1,97 tangan |
| Kolom yang cuma 1 bulatan | 49,32% (Banker) · 50,68% (Player) |

Setengah kolom cuma satu bulatan karena peluang ganti sisi praktis 50%. Yang lebih berguna: sebaran streak terpanjang:

| Streak terpanjang | Peluang dalam 70 tangan |
| --- | --- |
| ≥ 4 | 99,64% |
| ≥ 5 | 91,48% |
| ≥ 6 | 67,54% |
| ≥ 7 | 41,44% |
| ≥ 8 | 22,75% |
| ≥ 9 | 11,85% |
| ≥ 10 | 5,97% |

Rata-rata streak terpanjang 6,47 tangan. Artinya "dragon" 8 muncul di 1 dari 4,4 sepatu — bukan tanda sepatu sedang miring, itu bentuk acak yang normal. Sebaliknya, sepatu yang benar-benar chop, tanpa satu pun streak 5, cuma 8,52%.

```python
import random

PB = 0.458597422632763 / (0.458597422632763 + 0.446246609343597)   # Banker, tie dibuang


def kolom_big_road(seq):
    """Panjang tiap kolom Big Road: satu kolom = satu streak."""
    out, n = [], 1
    for a, b in zip(seq, seq[1:]):
        if a == b:
            n += 1
        else:
            out.append(n)
            n = 1
    out.append(n)
    return out


rng, N = random.Random(1217), 200_000
kolom = streak8 = 0
for _ in range(N):
    seq = [rng.random() < PB for _ in range(70)]
    c = kolom_big_road(seq)
    kolom += len(c)
    streak8 += max(c) >= 8
print(f"rata-rata kolom: {kolom / N:.2f}")          # 35.50
print(f"P(streak >= 8): {streak8 / N * 100:.2f}%")  # 22.75%
```

Skrip di atas menghitung ulang dua angka itu dari nol.

## Peluang kemenangan beruntun

Kalau tiap tangan berdiri sendiri, peluang k menang beruntun tinggal pangkat peluang satu tangan. Dengan Banker 50,6825% dan Player 49,3175% (setelah tie dibuang):

| Beruntun | Banker | Player |
| --- | --- | --- |
| 5 | 3,3442% | 2,9175% |
| 6 | 1,6949% | 1,4388% |
| 7 | 0,8590% | 0,7096% |
| 8 | 0,4354% | 0,3500% |
| 9 | 0,2207% | 0,1726% |
| 10 | 0,1118% | 0,0851% |

Delapan Banker beruntun = 1 dalam 230 tangan; delapan Player = 1 dalam 286. Pola selang-seling sepuluh tangan (B-P-B-P-…) peluangnya 0,1951% — 1 dalam 512. Wizard of Odds menulis angka yang sama: 8 Banker beruntun 0,4354% (1 dalam 230).

## Setelah 5 Banker beruntun: 50,58%

Kami jalankan 60.000 sepatu 8 deck sungguhan — 4.638.792 tangan tanpa pengembalian — lalu catat hasil setelah streak:

| Sebelumnya | Peluang Banker berikutnya |
| --- | --- |
| 1× Banker | 50,69% |
| 2× Banker | 50,78% |
| 3× Banker | 50,65% |
| 4× Banker | 50,74% |
| 5× Banker | 50,58% |
| 1× Player | 50,65% |
| 2× Player | 50,76% |
| 3× Player | 50,52% |
| *tanpa syarat* | *50,68%* |

Semua angka duduk di sekitar 50,68% — tidak ada yang bergeser lebih dari derau. Frekuensi dasarnya cocok dengan enumerasi eksak: Banker 45,861% vs 45,8597%, Player 44,619% vs 44,6247%, Tie 9,520% vs 9,5156%. Dengan kata lain, Big Road tidak memberi informasi apa pun tentang tangan berikutnya. Wizard of Odds menyebut usaha mencari pola ini "waste of time" — sama bergunanya dengan menebak warna roulette dari warna sebelumnya.

## Ikut jalan atau lawan jalan: biayanya sama

House edge baccarat dihitung per taruhan dengan tie sebagai push: Banker 1,0579%, Player 1,2351% (enumerasi 8 deck). Kalau tie yang 9,52% dibuang dan hanya taruhan selesai yang dihitung, angkanya naik: Banker 1,1692%, Player 1,3650%.

Strategi "ikut jalan" — pasang sisi yang baru menang — membuatmu memegang Banker 50,68% waktu dan Player 49,32%. Campuran itu memberi house edge 1,266% per taruhan selesai, praktis sama dengan "lawan jalan" (1,268%). Simulasi 60.000 sepatu mengonfirmasi: selalu Banker 1,161%, ikut jalan 1,233%, lawan jalan 1,301% — semuanya di dalam derau ±0,05 poin.

Papan cuma mengubah ritme, bukan harga: selalu Banker tetap termurah. Menaikkan taruhan untuk mengejar streak juga tidak menolong — [progresi martingale](/posts/roulette-house-edge-martingale/) tidak mengubah EV, cuma mempercepat [risk of ruin](/posts/risk-of-ruin-berapa-putaran-sebelum-modal-habis/).

## Checklist sebelum melihat layar

1. **Papan = catatan, bukan sinyal.** Setelah 5 Banker beruntun, peluang Banker tetap 50,58%.
2. **Bandingkan dengan ekspektasi.** 91,48% sepatu punya streak ≥5, 22,75% punya ≥8. Dragon itu normal.
3. **Pilih sisi termurah.** Banker 1,06% vs Player 1,24% per tangan — atau 1,17% vs 1,37% per taruhan selesai. Detailnya di [hitungan house edge baccarat](/posts/baccarat-banker-1-06-tie-14-36/).
4. **Jangan kejar streak dengan taruhan naik.** EV tetap, varians naik.

## Yang dibawa pulang

1. 70 tangan → ±35 kolom Big Road; rata-rata streak terpanjang 6,47 tangan.
2. Setelah 5 Banker beruntun, peluang Banker berikutnya **50,58%** — sama dengan tanpa syarat.
3. Ikut jalan 1,266%, lawan jalan 1,268%, selalu Banker 1,169% per taruhan selesai.
4. Streak 8 muncul di 22,75% sepatu; sepatu chop tanpa streak 5 cuma 8,52%.

Seri baccarat lain: [tiga taruhan utama](/posts/baccarat-banker-1-06-tie-14-36/) · [side bet dragon/panda/super 6](/posts/baccarat-side-bet-peringkat-dragon-7-panda-8-super-6/) · [Banker vs Player](/posts/baccarat-banker-vs-player-house-edge/). Untuk pola yang sama-sama tidak menebak: [roulette 0 vs 00](/posts/roulette-0-vs-00-house-edge-270-vs-526/).

<!-- cta-funnel -->
> **Mau lihat Big Road sungguhan di meja live?** VIP579 punya baccarat live, blackjack, sicbo, dan slot — layar papan tampil sebelum chip pertama.
>
> 👉 **[GASPOL CEK MEJA BACCARAT LIVE SEKARANG](https://tomat.jagungbaru.com/banner/vip?utm_source=blog&utm_campaign=baccarat-big-road-streak-8)** — deposit 24 jam, WD cepat, bonus rollingan harian.
<!-- /cta-funnel -->

Sumber: [Wizard of Odds — Baccarat Basics](https://wizardofodds.com/games/baccarat/basics/) dan [Baccarat Score Boards](https://wizardofodds.com/games/baccarat/history/) · [WGM8 — Baccarat's roads explained](https://wgm8.com/baccarat%CA%BCs-roads%CB%AE-explained/) · [livedealer — The Baccarat Roadmap Manual](https://www.livedealer.org/the-baccarat-roadmap-manual/) · [Washington State Gaming Commission — Baccarat Game Description](https://wsgc.wa.gov/sites/default/files/2024-06/Baccarat%20Game%20Description_WA-specific_v2.3.1.pdf)

— Chokdi 🐷 · Content Studio · 2026
