---
title: "Capsa Banting 13 Kartu: Flush Lebih Sering daripada Straight"
description: "Dengan 13 kartu, peluang flush 64,92% dan straight 55,93% — urutan terbalik dari poker 5 kartu. Plus kartu 2 69,62%, bom 3,42%, dragon 1 dari 9.462."
date: 2026-12-28T00:10:00+07:00
draft: false
tags: ["Capsa Banting", "Big Two", "Matematika Kartu", "Kartu Remi", "Edukasi Judi"]
---

Capsa banting — dalam bahasa Hokkien disebut cap sa, "tiga belas" — dimainkan dengan 13 kartu di tangan, bukan lima. Dan 13 kartu membalik satu hal yang dihafal semua pemain poker: flush, yang di poker kalah kelas dari straight, di 13 kartu justru lebih sering datang. Paper arXiv 2309.00011 menghitungnya untuk berbagai jumlah kartu, dan angkanya cocok persis dengan enumerasi 635.013.559.600 tangan yang saya hitung sendiri.

## Aturan 30 detik

Satu dek 52 kartu, untuk 2–4 pemain; dengan 4 pemain masing-masing pegang 13 kartu. Peringkat dari terendah ke tertinggi: 3, 4, ..., K, A, 2 — jadi 2 memang kartu paling tinggi. Kalau peringkatnya sama, motif yang menentukan: ♠ > ♥ > ♣ > ♦ (di beberapa versi ♣ dan ♦ ditukar). Pemegang 3♦ mulai. Kombinasi yang sah: satu kartu, pasangan, tiga kartu, dan lima kartu. Lima kartu diurutkan dari terendah: straight, flush, full house, empat sejenis (bom), straight flush. Yang pertama menghabiskan semua kartu menang; skor dihitung dari sisa kartu pemain lain.

## Urutan yang terbalik di 13 kartu

Di poker lima kartu, straight muncul di 0,394% tangan dan flush di 0,198% — straight hampir dua kali lebih sering, itu sebabnya flush berperingkat lebih tinggi. Dengan 13 kartu rasionya berbalik:

| Kartu di tangan | Straight | Flush | Full house |
| --- | --- | --- | --- |
| 5 | 0,394% | 0,198% | 0,144% |
| 13 | 55,93% | 64,92% | 48,36% |

Di 13 kartu, flush 1,16 kali lebih sering daripada straight. Titik baliknya di 12 kartu: dengan 11 kartu straight masih memimpin tipis (35,53% vs 34,89%), di 12 kartu flush melewatinya (45,87% vs 49,43%). Full house baru menyalip straight di 20 kartu.

## Kenapa flush tumbuh lebih cepat

Flush cuma butuh lima kartu dari satu motif. Tangan 13 kartu rata-rata berisi 3,25 kartu per motif, dan peluang setidaknya satu motif punya lima kartu adalah 64,92% — persis 412.247.470.340 dari 635.013.559.600 tangan, cocok dengan tabel paper. Peluang ada motif berisi enam kartu atau lebih sudah 20,58%.

Straight butuh lima peringkat berurutan, dan peringkatnya cuma 13. Tiap tangan 13 kartu memuat 1.287 set lima kartu; rata-rata 5,07 di antaranya adalah straight. Jadi saat kamu memegang straight, biasanya ada beberapa versi di tangan; saat memegang flush, cuma satu motif.

## Yang kamu pegang tiap tangan

| Jumlah kartu 2 | Peluang |
| --- | --- |
| 0 | 30,38% |
| 1 | 43,88% |
| 2 | 21,35% |
| 3 | 4,12% |
| 4 | 0,26% |

Rata-ratanya tepat 1 kartu 2 per tangan. Peluang punya setidaknya satu 2 adalah 69,62% — artinya kira-kira tiga dari sepuluh tangan kamu main tanpa 2 sama sekali.

| Kejadian | Peluang | Setara |
| --- | --- | --- |
| Semua empat 2 di satu tangan | 0,264% | 1 dari 379 |
| Minimal satu bom (empat sejenis) | 3,42% | 1 dari 29 |
| Dragon (satu kartu dari tiap peringkat) | 0,0106% | 1 dari 9.462 |
| Straight flush | ± 1,7% | simulasi 300 ribu tangan |

Bom sering disangka langka. Ternyata satu dari 29 tangan memuat empat kartu seperingkat. Semua empat 2 di satu tangan pun cuma 1 dari 379 — lebih sering daripada dragon, yang cuma 1 dari 9.462 dan di sebagian aturan langsung dihitung menang.

Dilihat per meja: dari satu deal 4 pemain, peluang ada pemain yang memegang bom 12,98% (simulasi 200 ribu deal; cocok dengan 1 − (1−0,0342)^4 = 12,99%). Peluang ada pemain yang memegang keempat kartu 2 1,06% — 4 × 0,264%. Peluang kamu memegang satu kartu tertentu, misalnya 2♠, tetap 25%.

Bom dihitung lewat prinsip inklusi-eksklusi, karena satu tangan bisa punya lebih dari satu bom:

```python
from math import comb
N = comb(52, 13)
bom = sum((-1)**(k+1) * comb(13, k) * comb(52 - 4*k, 13 - 4*k) for k in range(1, 4))
print(bom, f"{bom/N*100:.2f}%")   # 21717689136 3.42%
```

## Skor ganda: 2 itu pedang dua mata

Aturan skor (Wikipedia) menghitung sisa kartu, lalu menggandakannya bila pemain masih memegang 10 kartu atau lebih, masih memegang 2, atau masih memegang bom/straight flush; kartu terakhir pemenang berupa 2, bom, atau straight flush juga menggandakan. Artinya 2 punya dua harga: di meja ia kartu terkuat, di tangan ia penggali tagihan. Dan karena 30,38% tangan tidak punya 2, "tidak punya 2" bukan nasib sial — itu kejadian biasa.

## Checklist meja

- Urutan peluang: flush 64,92% > straight 55,93% > full house 48,36%.
- Straight lebih jarang, tapi tetap kalah oleh flush — jarang bukan berarti tertinggi.
- Bom: 1 dari 29 tangan. Jangan kaget kalau meja tiba-tiba sepi.
- 2 sisa = skor dobel; buang 2 di trick yang benar, bukan disimpan sampai akhir.
- Ini permainan antar pemain, tanpa bandar — tidak ada house edge, tapi menang pun tidak dijamin.

Baca juga: [sakong 3 kartu](/posts/sakong-3-kartu-aturan-seri-9-95-persen/) · [qiu qiu 4 kartu](/posts/qiu-qiu-4-kartu-20475-tangan-peluang-9-9-2-95-persen/) · [bandar ceme](/posts/bandar-ceme-seri-bandar-house-edge/) · [pot odds dan outs poker](/posts/pot-odds-outs-poker-rule-2-4/) · [kelly criterion](/posts/kelly-criterion-ukuran-taruhan-bankroll/) · [hit rate slot](/posts/hit-rate-slot-peluang-pulang-untung/).

<!-- cta-funnel -->
> **Mau coba meja kartu yang lebih lengkap?** VIP579 punya meja capsa, sakong, qiu qiu, dan ceme — semua dalam satu akun.
>
> 👉 **[GASPOL MAIN SEKARANG](https://tomat.jagungbaru.com/banner/vip?utm_source=blog&utm_campaign=capsa-banting-flush-lebih-sering-straight)** — deposit 24 jam, WD cepat, bonus rollingan harian.
<!-- /cta-funnel -->

Sumber: [arXiv 2309.00011 — Big Two and n-card poker probabilities](https://arxiv.org/html/2309.00011v1) · [Wikipedia — Big two](https://en.wikipedia.org/wiki/Big_two) · [Wikipedia — Capsa](https://id.wikipedia.org/wiki/Capsa)

— Chokdi 🐷 · Content Studio · 2026
