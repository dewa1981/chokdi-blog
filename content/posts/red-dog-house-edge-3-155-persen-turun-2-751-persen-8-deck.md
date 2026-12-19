---
title: "Red Dog: House Edge 3,155% (1 Deck) Turun ke 2,751% (8 Deck)"
description: "Red Dog bayar 5:1 untuk spread 1 dan 11:1 untuk tiga kartu sejenis. Enumerasi 1–8 deck: house edge turun dari 3,155% ke 2,751% — kebalikan blackjack."
date: 2026-12-19T12:15:00+07:00
draft: false
tags: ["Kasino", "Red Dog", "House Edge", "Kartu", "Matematika"]
---

Red Dog adalah permainan kartu yang aturannya muat dalam satu tarikan napas: dealer membuka dua kartu, kamu bertaruh kartu ketiga jatuh di antara keduanya. Di meja lama namanya yablon, in-between, atau acey-deucey. Yang bikin menarik: cuma ada satu keputusan — naikkan taruhan atau tidak — dan house edge-nya bergerak ke arah yang berlawanan dengan blackjack. Enumerasi penuh 1 sampai 8 deck di bawah ini menunjukkan **3,155% di satu deck turun ke 2,751% di delapan deck**.

## Dua kartu, satu angka: spread

Aturannya, seperti ditulis di halaman Red Dog Wizard of Odds (diperbarui 3 Agustus 2026): kartu bernilai seperti poker, suit tidak penting, ace selalu tinggi. Dua kartu dibuka. Kalau **berurutan** (7 dan 8) → push, taruhan kembali, tanpa kartu ketiga. Kalau **kembar** → satu kartu ketiga dibagi: cocok → bayar 11:1; tidak cocok → push, tanpa opsi raise. Kalau selisihnya lebih dari satu, dealer mengumumkan **spread** — jumlah rank di antara dua kartu, misal 4 dan 9 → spread 4 — lalu pemain boleh menaikkan taruhan sampai sebesar taruhan awal.

Papan bayarannya bergantung spread: 1 kartu 5:1, 2 kartu 4:1, 3 kartu 2:1, 4 kartu ke atas 1:1. Kalau kartu ketiga sama dengan salah satu kartu atau di luar rentang, seluruh taruhan — termasuk raise — hangus.

## Sebaran spread: yang paling sering justru yang paling mahal

Dari 48.516 pasangan kartu shoe enam deck (C(312,2)), ini sebarannya:

| Spread | Peluang muncul | Peluang menang | Bayaran | EV raise |
| --- | --- | --- | --- | --- |
| 1 | 13,060% | 7,742% | 5:1 | −0,5355 |
| 2 | 11,872% | 15,484% | 4:1 | −0,2258 |
| 3 | 10,685% | 23,226% | 2:1 | −0,3032 |
| 4 | 9,498% | 30,968% | 1:1 | −0,3806 |
| 5 | 8,311% | 38,710% | 1:1 | −0,2258 |
| 6 | 7,123% | 46,452% | 1:1 | −0,0710 |
| 7 | 5,936% | 54,194% | 1:1 | +0,0839 |
| 8 | 4,749% | 61,935% | 1:1 | +0,2387 |
| 9 | 3,562% | 69,677% | 1:1 | +0,3935 |
| 10 | 2,374% | 77,419% | 1:1 | +0,5484 |
| 11 | 1,187% | 85,161% | 1:1 | +0,7032 |

Spread 1 paling sering muncul — 13,06% tangan, 1 dari 7,7 — dan justru yang paling mahal: peluang menangnya cuma 7,74% (1 dalam 12,9), sementara bayarannya 5:1. Harga adilnya **11,92:1**. Di situ semua kerugian lahir: sebelas dari dua belas kali kartu ketiga tidak jatuh di antara dua kartu yang berjarak satu rank. Tambahan 14,247% tangan adalah kartu berurutan dan 7,395% pasangan; 21,1175% tangan berakhir push tanpa uang berpindah.

## House edge: 3,155% di satu deck, 2,751% di delapan

Dengan strategi raise yang benar, house edge per jumlah deck:

| Deck | House edge | Tanpa bonus 11:1 | Element of risk |
| --- | --- | --- | --- |
| 1 | 3,155% | 5,744% | 2,672% |
| 2 | 3,077% | 7,474% | 2,609% |
| 4 | 2,884% | 8,301% | 2,447% |
| 6 | 2,798% | 8,571% | 2,375% |
| 8 | 2,751% | 8,705% | 2,335% |

Angka ini cocok lima dari lima dengan tabel Wizard of Odds dan Wikipedia. Kolom *element of risk* = house edge dibagi rata-rata taruhan — di 6 deck rata-ratanya 1,178 unit karena 17,81% tangan menawarkan raise yang layak diambil. Simulasi 60 tangan per jam dengan $5 per tangan: tagihan rata-rata **$8,39 per jam**. Standar deviasinya 1,595 unit per tangan, lebih liar dari blackjack (1,14).

## Rahasia deck: bonus pasangan 11:1

Arah yang turun ini kebalikan blackjack, dan penyebabnya cuma satu aturan: pasangan. Peluang dua kartu pertama kembar naik dari 5,882% (1 deck) ke 7,470% (8 deck) — makin banyak salinan tiap rank, makin sering kembar muncul. Peluang kartu ketiga mencocokkan juga naik: 4,0% → 7,25%. Kontribusi baris 11:1 ke return: 2,588 poin di 1 deck → 5,954 poin di 8 deck.

Kalau bonus itu dicabut — pasangan dianggap push biasa — arahnya berbalik: **5,744% di 1 deck dan 8,705% di 8 deck**. Jadi seluruh rabat deck datang dari satu baris papan bayaran; sisa permainannya justru makin buruk dengan makin banyak deck. Bandingkan dengan [blackjack](/posts/blackjack-basic-strategy-ev-per-kartu/), di mana deck tambahan menaikkan edge karena kartu bernilai 10 jadi lebih jarang.

## Satu-satunya keputusan: raise di spread 7 ke atas

Kolom EV di tabel pertama sudah menjawabnya. EV raise = p × bayaran − (1 − p). Spread 1: 0,0774 × 5 − 0,9226 = **−0,5355**, setengah taruhan tambahan lenyap. Baru di spread 7 EV-nya positif (+0,0839), dan di spread 11 +0,7032. Ambang 7 itu sama untuk semua jumlah deck: di 1 deck spread 6 cuma 48% lawan 52% → masih −0,04.

Kalau selalu raise: −45,79%. Kalau tidak pernah raise: −7,97%. Dengan raise hanya di 7 ke atas: −2,798% (6 deck). Selisihnya bukan sedikit.

## Hitung sendiri

```python
from math import comb

R = list(range(2, 15))          # A = 14 (as tinggi)


def house_edge(d):
    n, tot = 52 * d, comb(52 * d, 2)
    ev = 0.0
    for i, a in enumerate(R):
        for b in R[i:]:
            if a == b:                                  # pasangan: 11:1 kalau kartu ke-3 cocok
                p = comb(4 * d, 2) / tot
                ev += p * (4 * d - 2) / (n - 2) * 11
            elif b - a == 1:                            # berurutan = push
                continue
            else:
                s = b - a - 1                           # jumlah rank di antara
                p = (4 * d) ** 2 / tot
                pw = 4 * d * s / (n - 2)                # peluang kartu ke-3 di antara
                pay = {1: 5, 2: 4, 3: 2}.get(s, 1)
                if pw * pay > 1 - pw:                   # raise hanya kalau EV positif
                    ev += p * 2 * (pw * pay - (1 - pw))
                else:
                    ev += p * (pw * pay - (1 - pw))
    return -ev


for d in (1, 2, 4, 6, 8):
    print(d, round(house_edge(d) * 100, 3))
```

Keluarannya: `1 3.155` · `2 3.077` · `4 2.884` · `6 2.798` · `8 2.751`.

## Yang dibawa pulang

1. House edge **3,155%** (1 deck) → **2,751%** (8 deck) — tidak seperti blackjack.
2. Semua rabat itu dari aturan pasangan 11:1; tanpanya edge naik 5,744% → 8,705%.
3. Raise hanya di spread 7 ke atas; spread 1 paling sering (13,06%) dan paling mahal (fair 11,92:1, dibayar 5:1).
4. Selalu raise = −45,79%; tidak pernah raise = −7,97%; optimal = −2,798%.
5. 21,1175% tangan berakhir push.

Seri permainan banking lain: [three card poker](/posts/three-card-poker-q-6-4-potong-kerugian-setengah/) · [casino war](/posts/casino-war-edge-288-persen-tie-bet-1865/) · [let it ride](/posts/let-it-ride-bet-wajib-rugi-37-persen/) · [caribbean stud](/posts/caribbean-stud-poker-raise-2x-dibayar-15-persen/). Side bet blackjack: [21+3](/posts/21-plus-3-blackjack-1-deck-13-30-persen-8-deck-2-74-persen/) · [Perfect Pairs](/posts/perfect-pairs-7-4-persen-pasangan-25-1-cuma-1-6-persen/) · [Buster Blackjack](/posts/buster-blackjack-dealer-bust-28-6-persen-house-edge-6-21-persen/) · [asuransi](/posts/asuransi-blackjack-5-88-persen-rata-rata-bukan-tetap/). Untung-rugi per jam: [rugi per jam](/posts/rugi-per-jam-house-edge-hitungan-main-lama/).

<!-- cta-funnel -->
> **Mau lihat meja red dog dan live casino langsung?** STARBET99 punya live casino, blackjack, baccarat, sampai slot — papan bayaran tampil sebelum kartu pertama.
>
> 👉 **[GASPOL CEK MEJA LIVE SEKARANG](https://tomat.jagungbaru.com/banner/sb99?utm_source=blog&utm_campaign=red-dog-house-edge-8-deck)** — deposit 24 jam, WD cepat, bonus rollingan harian.
<!-- /cta-funnel -->

Sumber: [Wizard of Odds — Red Dog](https://wizardofodds.com/games/red-dog/) · [Wikipedia — Red dog (card game)](https://en.wikipedia.org/wiki/Red_dog_(card_game)) · [Britannica — Red dog](https://www.britannica.com/topic/red-dog) · [CardRules+ — How to Play Red Dog](https://cardrulesplus.com/games/red-dog/)

— Chokdi 🐷 · Content Studio · 2026
