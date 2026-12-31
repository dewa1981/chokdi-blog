---
title: "Ganjil-Genap Total Gol: Genap 50,63%, Babak Pertama 53,78%"
description: "Pasar ganjil-genap total gol bukan koin 50-50. Dari 7.835 laga genap 50,63%, babak pertama 53,78% (z 6,7). Harga adil 1,859 — margin yang menelan sisanya."
date: 2026-12-31T12:05:00+07:00
draft: false
tags: ["Sepak Bola", "Peluang", "Matematika", "Taruhan", "Sportsbook"]
---

Kalau ada pasar di papan taruhan yang tidak butuh analisis apa pun, itu ganjil-genap total gol. Tidak peduli siapa yang menang atau siapa yang cedera. Yang dihitung cuma satu: jumlah gol kedua tim ganjil atau genap.

Karena itu banyak pemain menganggapnya koin 50-50 yang dipotong margin. Setengah benar. Dari **7.835 laga** lima liga top Eropa (Premier League, La Liga, Serie A, Bundesliga, Ligue 1), musim 2022/23 sampai 2026/27, total gol genap keluar **50,63%** kali — dan di babak pertama angkanya melompat ke **53,78%**. Selisih itu bukan keberuntungan.

## Kenapa genap selalu di atas 50%: karena 0-0 itu genap

Model paling sederhana: Poisson dengan rata-rata λ. Kalau tiap gol datang acak dengan laju λ, peluang totalnya genap punya bentuk tertutup:

`P(genap) = (1 + e^(−2λ)) / 2`

Suku `e^(−2λ)` tidak pernah nol, jadi P(genap) selalu **di atas 50%**. Penyebabnya satu: **0-0 dihitung genap**. Di data kami 6,15% laga berakhir 0-0, dan semua hasil seri (25,09% laga) juga genap.

```python
import math

def p_genap(lam):
    return (1 + math.exp(-2 * lam)) / 2

for lam in (0.7, 1.0, 1.26, 1.5, 2.0, 2.5, 2.83, 3.2):
    p = p_genap(lam)
    print(f"lambda={lam:4.2f}  genap={p*100:5.2f}%  fair={1/p:.3f}  ganjil={1/(1-p):.3f}")
```

| Rata-rata gol (λ) | Genap | Harga adil genap |
| --- | --- | --- |
| 0,7 (satu tim / babak) | 62,33% | 1,604 |
| 1,0 | 56,77% | 1,762 |
| 1,26 (babak pertama) | 54,02% | 1,851 |
| 1,5 | 52,49% | 1,905 |
| 2,0 | 50,92% | 1,964 |
| 2,5 | 50,34% | 1,987 |
| 2,83 (rata-rata lima liga) | 50,17% | 1,993 |
| 3,2 | 50,08% | 1,997 |

Makin sedikit gol yang diharapkan, makin miring ke genap. Di laga penuh (λ ≈ 2,83) selisihnya cuma 0,17 poin; di babak pertama (λ ≈ 1,26) jadi empat poin penuh.

## Paritas total = paritas margin

Total gol (h+a) dan selisih gol (h−a) selalu punya paritas yang sama. Artinya "ganjil" sama dengan "menang 1, 3, atau 5 gol", dan "genap" sama dengan "seri atau menang 2, 4, 6 gol".

| Selisih gol | Laga | Porsi |
| --- | --- | --- |
| 0 (seri) | 1.966 | 25,09% |
| 1 | 2.970 | 37,91% |
| 2 | 1.648 | 21,03% |
| 3 | 779 | 9,94% |
| 4 | 314 | 4,01% |
| 5+ | 158 | 2,02% |

Semua seri (25,09%) menyumbang genap, kemenangan 1 gol (37,91%) menyumbang ganjil. Menang satu gol adalah hasil paling umum, jadi di 5.869 laga yang ada pemenangnya cuma **34,09%** yang genap.

## Margin bandar delapan kali lebih besar dari keunggulan

Harga 1,90 lawan 1,90 memberi 52,63% + 52,63% = **105,26%** — margin 5,26%. Kamu butuh menang 52,63% kali untuk impas, sedangkan genap cuma 50,63%:

`0,5063 × 1,90 − 1 = −3,80%`

Seratus taruhan Rp100.000 di genap: turnover Rp10 juta, kembali **Rp9.620.038**, rugi Rp379.962 — tanpa satu pun analisis yang salah. Di bursa HKJC margin pasar ganjil-genap rata-rata **108,1%** (odds sekitar 1,85; RTP 92,5%). Harga adil genap 1,975; baru di 2,00 sisi genap punya EV +1,26%.

## Babak pertama: 53,78%, dan itu bertahan di semua liga

Rata-rata gol babak pertama 1,2619 — 44,52% dari seluruh gol. Poisson memprediksi 54,01%, data 53,78% (4.214 dari 7.835 laga); z = 6,70, selang kepercayaan 52,68–54,89%.

| Pasar | Genap | Harga adil | EV @1,90 | EV @1,85 |
| --- | --- | --- | --- | --- |
| Babak pertama | 53,78% | 1,859 | +2,19% | −0,50% |
| Babak kedua | 51,51% | 1,941 | −2,13% | −4,70% |
| Laga penuh | 50,63% | 1,975 | −3,80% | −6,33% |

Stabil: lima musim 52,14–54,97%, lima liga 52,19–55,50%. Penyebabnya, 28,03% babak pertama berakhir 0-0. Data pembanding 2026/27 delapan liga (1.325 laga, BettingStats) cocok: babak pertama 53,8%, babak kedua 52,9%, gol kandang babak pertama 62,0%.

Kalau bandar masih memasang 1,90/1,90 untuk babak pertama, sisi genap bernilai **+2,19%** — Rp2.190 per Rp100.000. Tapi begitu dia memendekkan harga genap ke 1,85, nilainya jadi −0,50%. Cek harga yang ditawarkan sebelum girang.

## Jebakan yang harus dibaca

- **Klausul 0-0.** Aturan standar (bet365, William Hill) menghitung 0-0 sebagai genap. Kalau ada bandar yang membatalkannya, tanpa 0-0 genap cuma **47,40%** — keunggulan berbalik ke ganjil.
- **Waktu.** Pasar ini dihitung 90 menit plus injury time; perpanjangan waktu dan adu penalti tidak masuk. Gol bunuh diri tetap menambah total.
- **Laga batal** biasanya di-void, bukan dihitung menang atau kalah.
- **Analisis tim hampir tidak berguna.** Dari λ 2,5 ke 3,2, P(genap) cuma bergerak dari 50,34% ke 50,08% — 0,26 poin.

## Kesimpulan

Ganjil-genap bukan koin seimbang: genap selalu sedikit di atas 50% karena 0-0 dan semua seri dihitung genap. Di laga penuh keunggulan itu 0,63 poin — kalah delapan kali oleh margin 5,26%. Di babak pertama keunggulannya 3,78 poin, cukup untuk melewati harga 1,90, tapi cuma sampai bandar memendekkan garis. Sisanya bukan taruhan, cuma koin dengan pajak.

Baca juga: [overround dan margin 1X2](/posts/overround-margin-bandar-1x2-persen/) · [over/under 2.5 dan garis push](/posts/over-under-total-gol-garis-2-5-push/) · [HT/FT sembilan kombinasi](/posts/ht-ft-sembilan-kombinasi-margin-20-persen/) · [tebak skor: margin 20%](/posts/tebak-skor-margin-20-persen/) · [corner over 9,5 dan sebaran Poisson](/posts/corner-over-95-poisson-sebaran-nyata/) · [win to nil: 38%](/posts/win-to-nil-38-persen-harga-adil-261/) · [CLV: harga penutupan](/posts/clv-closing-line-value-harga-penutupan-odds/).

<!-- cta-funnel -->
> **Mau pasang ganjil-genap di bandar yang marginnya tipis?** STARBET99 punya pasar ganjil-genap laga penuh, babak pertama, dan per tim — hitung sendiri harga adilnya sebelum pasang, jangan ikut angka layar.
>
> 👉 **[GASPOL MAIN SEKARANG](https://tomat.jagungbaru.com/banner/sb99?utm_source=blog&utm_campaign=ganjil-genap-total-gol-genap-5063-persen)** — deposit 24 jam, WD cepat, bonus rollingan harian.
<!-- /cta-funnel -->

Sumber: [football-data.co.uk — hasil liga Eropa](https://www.football-data.co.uk/englandm.php) · [BettingStats — Odd or Even Goals Explained](https://bettingstats.org/blog/odd-even-goals-betting-explained) · [CHAAKSEUN — HKJC margin per pasar](https://chaakseun.com/en/articles/hkjc-overround-guide.html) · [bet365 — Goalscoring Markets](https://help.bet365.com/s/en/sportsrules/soccer/goalscoring-markets)

— Chokdi 🐷 · Content Studio · 2026
