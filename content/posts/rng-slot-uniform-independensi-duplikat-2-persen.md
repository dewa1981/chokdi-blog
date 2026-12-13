---
title: "RNG Slot Bisa Seragam Sempurna dan Tetap Tidak Sah"
description: "Simulasi 10.000 ulangan: RNG yang 2% spin-nya menyalin hasil sebelumnya tetap seragam 1/32 dan lolos chi-square, tapi melanggar syarat independensi GLI-11."
date: 2026-12-14T00:15:00+07:00
draft: false
tags: ["RNG Slot", "Uji Statistik", "GLI-11", "Matematika Taruhan", "Slot Gacor", "Edukasi Judi"]
---

Dua kalimat ini kedengarannya sama, padahal beda jauh: **"RNG-nya seragam"** dan **"spin-nya independen"**. Yang pertama gampang diuji dan gampang difoto jadi bukti audit. Yang kedua yang sebenarnya membuat pola gacor mustahil — dan paling jarang dibahas.

Artikel ini membangun RNG 32 stop, menjalankan empat uji di 10.000 ulangan, lalu menyuntik satu cacat yang **tidak mengubah distribusi sama sekali**.

## Dua syarat yang dipisah jadi dua pasal

GLI-11 *Standards for Gaming Devices* versi 3.0 (21 September 2016) tidak menggabungkan keduanya. Pasal 3.2.3 *Distribution* minta tiap pilihan RNG punya peluang sama. Pasal 3.2.4 *Independence* menulis singkat: pengetahuan atas angka yang dipilih pada satu draw tidak boleh memberi informasi soal draw berikutnya.

Lalu pasal 3.2.2 menyebut daftar ujinya: chi-square/total distribution, overlaps, coupon collector, runs, interplay correlation, serial correlation, dan duplikat — semuanya "dievaluasi secara kolektif pada tingkat kepercayaan 99%".

Pemisahan itu bukan formalitas: **urutan bisa salah walau frekuensi benar.**

## Mesin ujinya cuma beberapa baris

Modelnya sederhana: satu simbol per spin, 32 stop, semuanya 1/32. Empat uji dijalankan pada tiap sampel.

```python
def p_chi2(x, k=K):
    c = np.bincount(x, minlength=k).astype(float)
    return chi2.sf(((c - c.mean()) ** 2 / c.mean()).sum(), k - 1)


def p_dupes(x, k=K):
    same = int((x[1:] == x[:-1]).sum())
    n = len(x) - 1
    p0 = 1.0 / k
    z = (same - n * p0) / np.sqrt(n * p0 * (1 - p0))
    return 2 * norm.sf(abs(z)), z


def fair(n):
    return RNG.integers(0, K, n)


def markov(n, q=0.02):
    u = RNG.random(n)
    new_seg = u >= q
    new_seg[0] = True
    last = np.maximum.accumulate(np.where(new_seg, np.arange(n), 0))
    return RNG.integers(0, K, n)[last]
```

Uji duplikat menghitung berapa kali sebuah spin sama dengan spin sebelumnya; di RNG seragam 32 stop angkanya harus 1/32 = 3,125%.

## Di RNG jujur, semua uji menolak sekitar 1%

10.000 outcome × 10.000 ulangan, seed tetap. Pada ambang 1%, chi-square menolak **1,05%**, runs 0,94%, serial correlation 1,03%, duplikat 0,86%. Pada ambang 5%: 5,31%, 5,09%, 5,04%, dan 4,58%.

Semuanya mendekati angka yang dijanjikan. Kalibrasi ujinya waras; yang salah tuduh adalah orang yang membaca satu hasil uji sebagai vonis.

## 10.000 outcome cuma menangkap bias besar

Sekarang satu stop dinaikkan peluangnya, sisanya diturunkan supaya total tetap 100%. Uji chi-square, ambang 1%, 2.000 ulangan per titik:

| Bias satu stop | 2.000 outcome | 10.000 outcome | 50.000 outcome |
|---|---|---|---|
| +1 poin (3,125% → 4,125%) | 6,2% | 71,6% | 100% |
| +2 poin (3,125% → 5,125%) | — | 100% | 100% |

GLI-11 pasal 3.5.2 minta laboratorium mengumpulkan **minimal 10.000 outcome** untuk RNG mekanis. Untuk bias 2 poin, angka itu memadai. Untuk bias 1 poin, tiga dari sepuluh mesin cacat tetap lolos.

## RNG yang distribusinya sempurna tapi tetap melanggar

Sekarang cacatnya: 2% spin menyalin hasil spin sebelumnya, sisanya diundi baru. Distribusi marginalnya **tetap** 1/32 sempurna — sudah diperiksa pada 200.000 spin, selisih tiap simbol di bawah 0,2 poin dari 3,125%. RTP tidak bergerak sama sekali, karena tiap spin tetap membayar dengan peluang yang sama.

Yang berubah cuma satu: hasil sama dengan spin sebelumnya muncul **5,11%**, bukan 3,12%. Autokorelasi lag-1 tiga kali lipat lebih besar dari nol (0,0178), dan itu sudah cukup untuk melanggar pasal 3.2.4.

| Uji | RNG jujur (taraf 1%) | RNG 2% salin (taraf 1%) |
|---|---|---|
| Chi-square distribusi | 1,05% | 2,05% — lolos |
| Runs | 0,94% | 27,8% |
| Serial correlation | 1,03% | 27,1% |
| Duplikat | 0,86% | 100% (z median 11,1) |

Baca baris pertama: mesin yang jelas tidak sah tetap **lolos uji distribusi** dengan taraf penolakan 2%, nyaris sama dengan RNG sehat. Kalau audit berhenti di "frekuensinya seragam", cacat ini tidak akan pernah ketahuan.

## Yang menangkap cuma uji urutan

Uji duplikat menangkap semuanya karena ia membandingkan dua angka yang sangat rapat: 5,11% lawan 3,12%, dengan 10.000 sampel. Dayanya pun ada batasnya: kalau cacatnya diperkecil jadi 0,5% spin menyalin, deteksi di 10.000 outcome cuma **56,4%**; di 1% sudah 99,6%.

Kalau independensi berlaku, urutan lama tidak memuat informasi soal spin berikutnya — dasar yang sama dengan [artikel jam gacor](/posts/jam-gacor-pola-slot-rng-tidak-punya-jam-sibuk/). Cacat di atas justru contoh sebaliknya: penyimpangan urutan adalah pelanggaran yang bisa diukur, bukan keberuntungan.

## Tujuh uji di taraf 1% = 6,8% mesin jujur dituduh

Satu uji di taraf 1% salah tuduh 1% dari waktu. Jalankan beberapa uji pada sampel yang sama dan angkanya menumpuk. Tiga uji: **2,71%** terukur, teori 2,97%. Tujuh uji seperti daftar GLI-11: 1 − 0,99⁷ = **6,79%**.

Karena itu frasa "dievaluasi secara kolektif pada 99%" penting: bukan tiap uji main tuduh sendiri. Tanpa koreksi, 1 dari 15 laboratorium menolak mesin yang sebenarnya bersih — dan berita "RNG-nya gagal uji" lahir dari aritmetika, bukan kecurangan.

## RTP tidak bisa dibuktikan dengan spin

Angka Otoritas Judi Inggris (Gambling Commission) untuk toleransi RTP: 50.000 permainan ±4,91%, 200.000 ±2,45%, 1.000.000 ±1,10%. Sebelas barisnya pas di satu konstanta, 1.097,6, dengan deviasi maksimum **0,0003%** — artinya persis hukum 1/√N, dan menyiratkan simpangan baku sekitar 5,6× taruhan.

Dari situ: untuk membuktikan RTP meleset 1 poin butuh **1.204.726 spin**; untuk 0,5 poin, 4.818.904 spin. Dengan 5 detik per spin, 1,2 juta spin berarti 69,7 hari nonstop tanpa tidur. Dan 10.000 outcome — batas minimum GLI-11 tadi — hanya memberi margin ±10,98%.

Karena itu laboratorium menghitung RTP dari PAR sheet dan mencocokkannya dengan meter permainan, bukan dengan memutar mesin.

## Yang bisa dipakai

NIST SP 800-22 menulis batasnya dengan jujur: tidak ada kumpulan uji statistik yang bisa **membuktikan** sebuah generator acak; uji hanya bisa menunjukkan penyimpangan. Tiga hal yang bisa kamu bawa:

- Seragam bukan berarti independen. Dua pasal berbeda, dua uji berbeda.
- Sesi 200 spin bukan audit — itu sudah dihitung di [demo vs uang asli](/posts/slot-demo-vs-uang-asli-200-spin-bukan-bukti/).
- Simulasi mekanik lain yang bisa direproduksi: [hold and win](/posts/hold-and-win-respin-reset-bayaran-4-persen/), [free spin](/posts/free-spin-bukan-bonus-27-persen-rtp/), dan [tumble](/posts/tumble-100000-spin-rtp-naik-38-poin/).

Kalau mau lihat mesinnya langsung, [buka game-nya di sini](https://tomat.jagungbaru.com/banner/s161) — dan perhatikan: pengalaman "panas" tidak pernah mengubah peluang spin berikutnya.

— Chokdi 🐷 · Content Studio · 2026
