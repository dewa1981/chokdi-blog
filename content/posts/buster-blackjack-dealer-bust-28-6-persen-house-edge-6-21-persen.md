---
title: "Buster Blackjack: dealer bust 28,6% tapi house edge 6,21%"
description: "Buster Blackjack bayar 2:1 kalau dealer bust 3 kartu. Enumerasi 6 deck: bust 28,58%, tapi 60,55% di antaranya cuma 3 kartu — house edge 6,21%."
date: 2026-12-17T12:05:00+07:00
draft: false
tags: ["Kasino", "Blackjack", "Side Bet", "House Edge", "Matematika Taruhan"]
---

Buster Blackjack cuma menanyakan satu hal: apakah dealer akan bust? Kalau iya, taruhan dibayar menurut jumlah kartu yang dipakai dealer untuk bust — 3 kartu 2:1, 5 kartu 4:1, 8 kartu atau lebih 250:1. Terdengar murah karena dealer bust hampir 3 dari 10 tangan. Enumerasi 6 deck menunjukkan kenapa house edge-nya tetap **6,21%**: 60,55% dari semua bust cuma 3 kartu.

Angka di bawah: enumerasi eksak 6 deck (H17), cocok 8 dari 8 dengan tabel Wizard of Odds.

## Aturannya: bust, lalu dihitung kartunya

Kalau dealer bust, taruhan dibayar sesuai jumlah kartu di tangan dealer yang bust; kalau dealer berhenti di 17–21, taruhan hangus. Papan bayaran Versi 1 yang dipasarkan AGS: 3 atau 4 kartu 2:1, 5 kartu 4:1, 6 kartu 15:1, 7 kartu 50:1, 8 kartu atau lebih 250:1.

Side bet ini tidak peduli kartu Anda: boleh bust lebih dulu, dealer tetap dipaksa menyelesaikan tangannya selama masih ada taruhan buster — begitu aturan Yaamava' dan filing California 21st Century Blackjack 8.0, yang memakai papan lain: 1:1, 3:1, 5:1, 25:1, 100:1, 500:1.

## Enumerasi 6 deck: 28,58% bust, 60,55%-nya 3 kartu

Kartu pemain diabaikan, sama seperti tabel Wizard. Untuk setiap kartu up (As sampai 10) dealer menarik kartu tanpa pengembalian sampai berhenti di 17 atau lewat 21; tiap jalur ditelusuri, bukan disimulasikan. Hasil 6 deck, H17:

| Kartu dealer | Peluang | Porsi dari semua bust | Bayaran | Kontribusi |
|---|---|---|---|---|
| 3 kartu | 17,3032% | 60,55% | 2:1 | 0,3461 |
| 4 kartu | 8,9392% | 31,28% | 2:1 | 0,1788 |
| 5 kartu | 2,0473% | 7,16% | 4:1 | 0,0819 |
| 6 kartu | 0,2638% | 0,92% | 15:1 | 0,0396 |
| 7 kartu | 0,0214% | 0,075% | 50:1 | 0,0107 |
| 8+ kartu | 0,0012% | 0,004% | 250:1 | 0,0030 |
| Tidak bust | 71,4240% | — | −1 | −0,7142 |
| Total | 1,0000 | | | **−0,0542** |

Bust total 28,576% — lebih dari satu di empat tangan. Tapi tiga dan empat kartu bersama menelan **91,83%** dari seluruh bust, dan keduanya cuma dibayar 2:1. Ekor papannya tipis: 7 kartu atau lebih muncul 1 kali dalam 4.417 tangan, 8 kartu atau lebih 1 dalam 83.715.

## Dari mana 6,21% datang

Satu unit taruhan mengembalikan 0,6600 unit dan kehilangan 0,7142 unit saat dealer tidak bust — selisih 0,0542, atau house edge 5,42% untuk papan 15:1.

Harga adilnya ditentukan peluang menang 28,576%: rata-rata bayaran harus (1 − p)/p = **2,4994:1**. Papan Versi 1 memberi 2,3097:1. Kurangnya 0,19 unit per taruhan itu pas dengan 5,42%.

Seluruh selisih itu bisa ditaruh di satu sel: kalau bayaran 3/4 kartu naik dari 2:1 ke **2,2368:1** dan sel lain tetap, house edge jadi nol. 2:1 yang ditawarkan kurang 0,2368, dan 0,2368 × peluang 3/4 kartu (26,24%) = 0,0621 — persis house edge-nya.

Wizard menganalisis papan sama dengan 6 kartu 12:1 (bukan 15:1) dan memberi 6,21%; papan 15:1 memberi 5,42%.

```python
VALS = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
SHOE = [24] * 9 + [96]              # 6 deck: A..9 = 24 kartu, nilai 10 = 96


def add(total, soft, v):
    if v == 1:
        return (total + 11, True) if total + 11 <= 21 else (total + 1, soft)
    total += v
    if total > 21 and soft:
        total, soft = total - 10, False
    return total, soft


def dist(shoe, h17=True):
    N, bust, live = sum(shoe), {}, 0.0
    for i, uv in enumerate(VALS):                  # kartu up
        p0, c0, memo = shoe[i] / N, shoe.copy(), {}
        c0[i] -= 1
        t0, s0 = (11, True) if uv == 1 else (uv, False)

        def rec(total, soft, c, n):
            if total > 21:
                return {n: 1.0}, 0.0
            if total >= 17 and not (soft and total == 17 and h17):
                return {}, 1.0
            key = (total, soft, tuple(c))
            if key in memo:
                return memo[key]
            rem, b, out = sum(c), {}, 0.0
            for j, v in enumerate(VALS):
                if c[j] == 0:
                    continue
                p, nc = c[j] / rem, c.copy()
                nc[j] -= 1
                t, s = add(total, soft, v)
                b2, l2 = rec(t, s, nc, n + 1)
                for k, x in b2.items():
                    b[k] = b.get(k, 0) + p * x
                out += p * l2
            memo[key] = (b, out)
            return memo[key]

        b, l = rec(t0, s0, c0, 1)
        for k, x in b.items():
            bust[k] = bust.get(k, 0) + p0 * x
        live += p0 * l
    return bust, live


bust, live = dist(SHOE, h17=True)
pay = {3: 2, 4: 2, 5: 4, 6: 15, 7: 50}
ev = sum(p * pay.get(k, 250 if k >= 8 else 0) for k, p in bust.items()) - live
print("bust total   %.6f" % sum(bust.values()))
print("bust 3 kartu %.6f | 4 %.6f | 5 %.6f" % (bust[3], bust[4], bust[5]))
print("7+ %.8f | 8+ %.8f" % (sum(v for k, v in bust.items() if k >= 7),
                              sum(v for k, v in bust.items() if k >= 8)))
print("EV pay 2/2/4/15/50/250 = %.4f%%" % (ev * 100))
```

## H17: taruhan utama dirugikan, side bet diuntungkan

Aturan dealer hit soft 17 (H17) dihitung merugikan pemain 0,22 poin persen di taruhan utama. Di side bet ini arahnya terbalik: H17 menaikkan bust total dari 28,192% (S17) ke 28,576%, sehingga house edge papan Versi 1 turun dari 8,25% ke 6,21%.

Yang bergerak hanya upcard kecil: dengan upcard 6, bust naik 42,28% → 43,93%, dengan As 11,55% → 13,91%. Di upcard 7 ke atas keduanya identik karena soft 17 tak mungkin terbentuk. Urutan enam deck: 6, 5, 4, lalu 10 (21,25%).

## Papan bayaran lain: 5,42% sampai 13,79%

Papan bertingkat tidak otomatis lebih murah. Enumerasi sama (6 deck, H17):

| Papan | 3 | 4 | 5 | 6 | 7 | 8+ | House edge |
|---|---|---|---|---|---|---|---|
| Versi 1 (AGS) | 2 | 2 | 4 | 15 | 50 | 250 | 5,42% |
| Versi 1 (analisis Wizard) | 2 | 2 | 4 | 12 | 50 | 250 | 6,21% |
| Versi 4 | 1 | 3 | 4 | 15 | 50 | 250 | 13,79% |
| Evolution Infinite (8 deck S17) | 1 | 2 | 9 | 50 | 100 | 250 | 6,18% |
| Papan tribal California | 1 | 3 | 5 | 25 | 100 | 500 | 7,73% |

Baris terakhir dari filing California; 7,73% itu hitungan kami kalau papan itu dipasang di dealer standar 6 deck H17 — game aslinya punya aturan As khusus (21½), jadi bukan house edge resminya.

Versi 4 menunjukkan biang ongkosnya: 2:1 di 3 kartu ditukar jadi 1:1, 4 kartu naik ke 3:1 — house edge melompat ke 13,79%. Karena 3 kartu menyumbang 60,55% dari seluruh bust, menurunkan sel itu perubahan paling mahal yang bisa dilakukan meja.

## Bisa dihitung? Satu kartu 2 = −0,29 poin

Karena taruhannya bergantung pada sisa sepatu, angkanya bergerak per kartu terlihat. Dari baseline −6,21% (papan 12:1, 6 deck H17): satu kartu 2 keluar → EV turun 0,286 poin; satu 7 → naik 0,176 poin; satu As → naik 0,118 poin.

Pembanding: [asuransi blackjack](/posts/asuransi-blackjack-5-88-persen-rata-rata-bukan-tetap/) 5,88%, [Perfect Pairs](/posts/perfect-pairs-7-4-persen-pasangan-25-1-cuma-1-6-persen/) 6,11%, [21+3](/posts/21-plus-3-blackjack-1-deck-13-30-persen-8-deck-2-74-persen/) 3,24% — semuanya lebih mahal daripada [taruhan utama dengan strategi dasar](/posts/blackjack-basic-strategy-ev-per-kartu/) yang di bawah 1%.

## Yang dibawa pulang

1. Dealer bust 6 deck H17 = **28,576%**; 91,83% dari bust itu cuma 3 atau 4 kartu.
2. Papan Versi 1 (2/2/4/15/50/250): **5,42%**. Kalau 6 kartu dibayar 12:1 → **6,21%**.
3. Bayaran adil 3/4 kartu **2,2368:1**; yang ditawarkan 2:1.
4. 7+ kartu 1 dalam 4.417 tangan, 8+ 1 dalam 83.715 — 50:1 dan 250:1 praktis lotre.

Artikel lain di seri ini: [side bet baccarat](/posts/baccarat-side-bet-peringkat-dragon-7-panda-8-super-6/) · [three card poker Q-6-4](/posts/three-card-poker-q-6-4-potong-kerugian-setengah/) · [video poker 9/6 vs 8/5](/posts/video-poker-9-6-vs-8-5-selisih-2-poin/).

<!-- cta-funnel -->
> **Mau lihat papan buster di meja live?** VIP579 punya blackjack live, baccarat, sicbo, dan slot — papan bayaran tampil sebelum chip pertama.
>
> 👉 **[GASPOL CEK MEJA BLACKJACK LIVE SEKARANG](https://tomat.jagungbaru.com/banner/vip?utm_source=blog&utm_campaign=buster-blackjack-dealer-bust-28-6-persen-house-edge-6-21-persen)** — deposit 24 jam, WD cepat, bonus rollingan harian.
<!-- /cta-funnel -->

Sumber: [Wizard of Odds — Buster Blackjack](https://wizardofodds.com/games/blackjack/side-bets/buster-blackjack/) (papan Versi 1–4, tabel probabilitas dealer 6–8 deck) · [California DOJ — 21st Century Blackjack 8.0 with Buster Blackjack](https://oag.ca.gov/sites/all/files/agweb/pdfs/gambling/empire-21st-cent-blackjack-8-buster-rules.pdf) (papan 1/3/5/25/100/500) · [Yaamava' — How To Play Buster Blackjack](https://www.yaamava.com/blog/how-play-buster-blackjack) (dealer wajib menyelesaikan tangan).

— Chokdi 🐷 · Content Studio · 2026
