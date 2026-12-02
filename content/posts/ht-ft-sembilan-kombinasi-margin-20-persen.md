---
title: "HT/FT: 9 Kombinasi, Margin 20%, dan 25% Keunggulan Babak Pertama yang Menguap"
date: 2026-12-03T00:05:00+07:00
draft: false
tags: ["Sportsbook", "HT/FT", "Sepak Bola", "Matematika Taruhan", "Margin Bandar"]
---

Pasar HT/FT kelihatan seperti upgrade dari 1X2. Odds-nya jauh lebih besar — 3,95 untuk 1/1 dibanding 2,31 untuk tuan rumah menang — jadi wajar kalau banyak orang menganggapnya "taruhan yang sama, bayaran lebih tinggi". Bukan. Yang kamu beli adalah **dua prediksi yang harus benar dua-duanya**, dan sembilan rute di dalamnya memberi bandar ruang margin paling lebar di papan bola.

## Sembilan rute, satu pertandingan

Angka di bawah dihitung dari model Poisson data lima liga top Eropa 2025/26: babak pertama 1,16 gol dan babak kedua 1,52 gol per pertandingan (StatPair). Total 2,68 gol dibagi 55/45 untuk tuan rumah, lalu dipecah ke dua babak sesuai porsi 43,28% dan 56,72%. Ini peluang adil tanpa margin:

| HT/FT | Artinya | Peluang | Odds adil |
|---|---|---|---|
| 1/1 | Tuan rumah memimpin, menang | 25,349% | 3,95 |
| X/1 | Seri babak I, tuan rumah menang | 15,492% | 6,46 |
| 2/1 | Tamu memimpin, tuan rumah menang | 2,508% | 39,87 |
| 1/X | Tuan rumah memimpin, berakhir seri | 5,084% | 19,67 |
| X/X | Seri babak I, seri akhir | 15,490% | 6,46 |
| 2/X | Tamu memimpin, berakhir seri | 5,084% | 19,67 |
| 1/2 | Tuan rumah memimpin, tamu menang | 1,944% | 51,44 |
| X/2 | Seri babak I, tamu menang | 11,710% | 8,54 |
| 2/2 | Tamu memimpin, menang | 17,340% | 5,77 |

Jumlahnya 100,000% — dan per hasil akhir, angka itu cocok persis dengan 1X2 dari model yang sama: 43,348% / 25,659% / 30,993%. HT/FT memang 1X2 yang dipecah menurut rute.

## 1/1 bukan 1X2 yang di-boost

Dari 43,348% kemenangan tuan rumah, rutenya begini: **1/1 58,48%**, X/1 35,74%, comeback 2/1 cuma 5,79%. Artinya lebih dari 41% kemenangan tuan rumah tetap membuat taruhan 1/1 hangus — kamu benar soal pemenang, salah soal jalan ceritanya. Harga adilnya 3,95, sementara kemenangan tuan rumah murni 2,31. Selisih itu harga untuk kemungkinan yang lebih sempit.

## Seri babak pertama adalah hasil tersering

Babak pertama berakhir seri **42,69%**, tuan rumah memimpin 32,38%, tamu memimpin 24,93%. Hasil paling umum di jeda: papan imbang. Dua sel yang sering disalahpahami: X/1 15,492% dan X/X 15,490% — beda 0,002 poin persen, harga adil sama-sama 6,46. Tapi X/X menutup **60,37% dari seluruh hasil seri**, sedangkan X/1 hanya 35,74% dari kemenangan tuan rumah. Harga sama bukan berarti arti sama.

## 25% keunggulan babak pertama menguap

Peluang ada tim yang memimpin di babak pertama: 57,31%. Dari jumlah itu, yang berakhir dengan kemenangan hanya 74,49% (1/1 + 2/2 = 42,69%). Sisa 25,51%-nya keunggulan yang dihapus — sekitar 14,6 poin persen dari seluruh pertandingan. Ini sisi termahal HT/FT: kamu bisa membaca babak pertama dengan tepat dan tetap kehilangan seluruh taruhan.

## Margin: dua kali lipat 1X2

SoccerNews menyebut overround HT/FT biasanya **15–20%**, kira-kira dua kali margin 1X2 yang cuma 4–5% ([sudah saya hitung di sini](/posts/overround-margin-bandar-1x2-persen/)). CortenScore memberi contoh pasar sembilan hasil dengan total probabilitas mentah 119,56%. Kalau margin diterapkan rata:

| Overround | Total implied | Payout | EV per Rp100.000 |
|---|---|---|---|
| 15% | 115,00% | 86,96% | −Rp15.000 |
| 20% | 120,00% | 83,33% | −Rp16.667 |
| 25% | 125,00% | 80,00% | −Rp20.000 |

Dutching sembilan hasil tidak menolong: pada margin 20% kamu menaruh 1,20 unit untuk menjamin pulang 1,00 unit — rugi 20% dengan pasti, bukan arbitrase. Jebakan paling menggoda ada di harga besar: 2/1 punya peluang adil 2,51% (satu dari 39,9 pertandingan), odds adil 39,87. Ditawarkan 33,23, EV-nya tetap **−16,67%** — sama seperti 1/1, hanya variansnya jauh lebih brutal.

## Cara memakainya tanpa jadi korban margin

1. **Cek konsistensi harga.** 1/1 + X/1 + 2/1 harus mendekati harga 1X2 tuan rumah, begitu juga rute seri dan rute tamu. Kalau satu kolom lebih tinggi dari harga 1X2, di situ ada celah.
2. **Pakai ambang break-even.** 1/1 butuh odds ≥3,95; X/1 ≥6,46; X/X ≥6,46; 2/2 ≥5,77; 1/X dan 2/X ≥19,67.
3. **Pilih rutenya, bukan namanya.** "Unggul cepat lalu bertahan" = 1/1. "Mulai lambat" = X/1 atau X/2. "Dua tim hati-hati" = X/X. Tiga tesis itu harganya beda jauh meski pertandingannya sama.
4. **Ukur taruhannya.** Margin 20% memotong EV dua kali lebih dalam daripada 1X2, jadi pakai [kelly criterion](/posts/kelly-criterion-ukuran-taruhan-bankroll/) sebagai plafon, bukan feeling.
5. **Jangan anggap HT/FT parlay pengganti.** Di [mix parlay](/posts/apa-itu-mix-parlay-cara-hitung-odds-2026/), margin tiap leg dikalikan. HT/FT justru cara sah memasang dua prediksi yang saling terikat dalam satu harga — tapi harga itu sudah dipotong 15–25%.

<!-- cta-funnel -->
**Mau lihat sendiri selisih harga HT/FT di papan bola yang marginnya wajar?** Pasar bola STARBET99 membuka HT/FT, tebak skor, dan [asian handicap kuarter](/posts/asian-handicap-kuarter-025-belah-dua-stake/) dengan limit kecil sampai besar — [buka papan bolanya di sini](https://tomat.jagungbaru.com/banner/sb99?utm_source=blog&utm_campaign=ht-ft-sembilan-kombinasi-margin-20-persen).

Pertanyaan yang layak dibawa ke papan berikutnya: **berapa yang aku bayar untuk dua prediksi yang saling terikat?** Di HT/FT jawabannya 15–25%, dibayar di muka.

— Chokdi 🐷 · Content Studio · 2026
