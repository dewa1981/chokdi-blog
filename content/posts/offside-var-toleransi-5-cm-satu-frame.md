---
title: "Offside VAR: Toleransi 5 Cm, Pemain Lari 8,33 Cm per Frame"
date: 2027-01-01T00:12:00+07:00
description: "Premier League 2024-25: 34 gol dianulir offside, 1 dari 12 laga. Toleransi garis 5 cm lebih tipis dari 8,33 cm gerakan pemain per frame kamera 100 fps."
draft: false
tags: ["Sepak Bola", "VAR", "Matematika Taruhan"]
---

Gol sudah masuk, stadion sudah meledak, lalu layar besar menampilkan garis putih tipis dan skor kembali 0-0. Sepanjang Premier League 2024-25 ada **34 gol** dianulir karena offside — 72,3% dari 47 gol yang dicoret VAR, atau 3,05% dari 1.115 gol semusim.

Pertanyaannya bukan "wasitnya benar atau salah". Pertanyaannya: seberapa akurat alat yang menempelkan garis itu? Di sini dua angka yang jarang ditaruh bersebelahan langsung bertabrakan: **toleransi garis 5 cm**, dan pemain yang sprint bisa berpindah **8,33 cm dalam satu frame** kamera 100 fps.

## Apa yang sebenarnya diukur garis offside

IFAB Law 11 mendefinisikan posisi offside kalau *any part of the head, body or feet* ada di setengah lapangan lawan dan lebih dekat ke garis gawang daripada bola **dan** pemain kedua terjauh. Catatannya:

| Aturan | Isi |
|---|---|
| Yang dihitung | kepala, badan, kaki |
| Tidak dihitung | tangan dan lengan — batas atasnya garis bawah ketiak |
| Posisi sejajar | tidak offside (level = onside) |
| Pelanggaran | baru kalau ikut aktif bermain |
| Bebas | tendangan gawang, throw-in, corner |

Jadi offside adalah **pengukuran posisi pada satu instan** — instan ketika bola dimainkan atau disentuh rekan.

## Angka: 34 gol hilang, 1 dari 12 laga

| Musim | Overturn VAR | Gol dianulir | Di antaranya offside | Gol disahkan setelah offside salah |
|---|---|---|---|---|
| 2022-23 | 116 | 55 | 35 | 14 |
| 2024-25 | 108 | 47 | 34 | 12 |

Sumber: tracker VAR ESPN. Dua hal menonjol. Pertama, **porsi offside makin besar**: 63,6% (2022-23) menjadi 72,3% (2024-25) dari semua gol yang dicoret. Kedua, tambahkan gol yang disahkan setelah salah offside: 2024-25 ada 34 + 10 + 2 = **46 perubahan gol** karena garis offside. Tersebar di 380 laga menjadi **0,121 per laga**, artinya 11,4% laga punya minimal satu momen offside yang mengubah skor.

Kalau cuma gol yang dianulir: 0,0895 per laga, atau **8,56% laga** — kira-kira **1 dari 12**.

## 5 cm vs 8,33 cm per frame

Premier League memakai "thicker lines": garis lebih tebal yang memberi toleransi sekitar **5 cm** sejak 2021-22. Sky Sports mencatat PGMOL menyebut perubahan itu "mengembalikan 20 gol ke permainan".

Sejak Matchweek 32 musim 2024-25 Premier League memakai SAOT versi sendiri: sampai 30 kamera (iPhone) di sekeliling stadion, beberapa **100 frame per detik**, 10.000 titik *mesh* per pemain. Versi FIFA/UEFA lebih hemat: 12–29 kamera, 29 titik per pemain, **50 fps**, dan di Piala Dunia ditambah sensor bola 500 Hz.

Frame rate menentukan seberapa kasar garis waktu dipecah. Satu frame di 100 fps = **10 ms**. Berapa jauh pemain berpindah dalam 10 ms?

| Kecepatan | 50 fps | 100 fps |
|---|---|---|
| 20 km/jam | 11,11 cm | 5,56 cm |
| 25 km/jam | 13,89 cm | 6,94 cm |
| 30 km/jam | 16,67 cm | **8,33 cm** |
| 35 km/jam | 19,44 cm | 9,72 cm |

Pemain yang sprint 30 km/jam berpindah 8,33 cm antara dua frame di 100 fps — **1,67 kali** toleransi 5 cm. Balik menghitung: 5 cm di kecepatan itu setara **6 ms**, atau **0,60 frame**. Toleransi garis lebih tipis daripada satu langkah waktu kamera.

## Yang menentukan: frame "kick point"

Aturan memakai *the first point of contact* — sentuhan pertama. Di Premier League tidak ada chip di bola, jadi sistem *mengusulkan* frame kick point dan VAR yang mengonfirmasinya. Di situlah error terbesar bukan di kalibrasi garis, tapi di **pilihan frame**.

Meleset satu frame di 100 fps berarti garis bergeser 8,33 cm pada pemain yang sprint 30 km/jam. Spesifikasi SAOT di literatur: akurasi spasial **di bawah 3 cm**, latensi **di bawah 0,5 detik**. Spesifikasi 3 cm itu justru lebih kecil daripada perpindahan satu frame — ketelitian alat dilampaui kasarnya pemilihan waktu.

Sejak Club World Cup 2025 FIFA memakai ambang "clearly offside" untuk sinyal otomatis ke asisten: **selisih lebih dari 10 cm**.

## Efeknya ke pasar over/under

Ini bagian yang bisa dihitung. Premier League 2024-25: 1.115 gol dibagi 380 laga = **2,93** gol per laga. Kalau 34 gol offside itu tidak dianulir, angkanya jadi **3,0237**.

| λ | P(over 2,5) |
|---|---|
| 2,93 | 56,09% |
| 3,0237 | 58,21% |

Selisihnya **2,11 poin persentase**. Realisasi musim itu 57% over 2,5 — dekat dengan tebakan Poisson di 56,09%. Artinya pasar bergerak di angka gol yang lolos garis, bukan angka peluang yang diciptakan. Musim 2025-26 turun ke 1.045 gol (2,75 per laga): P(over 2,5) 51,85%, dan kalau 34 gol offside dikembalikan naik ke 54,05%.

## Empat hal yang bisa dipakai

- **Jangan campur xG dengan garis.** xG mengukur peluang yang diciptakan; skor akhir mengukur peluang yang lolos sensor. Selisihnya bisa 3% semusim.
- **Tim garis tinggi** menghasilkan lebih banyak keputusan offside — dua-duanya: gol sendiri dianulir dan gol lawan disahkan.
- **Over/under peka ke 2 poin persentase**, bukan ke feeling wasit. Kalau memakai λ musim lalu, tambahkan 0,09 gol untuk versi "tanpa offside".
- **Ambang 10 cm FIFA dan toleransi 5 cm Liga Inggris bukan angka yang sama.** Jangan dikutip sebagai satu aturan.

<!-- cta-funnel -->
> Boleh hitung λ sendiri, tapi garisnya tetap digambar orang lain. Kalau mau lihat pasar over/under yang benar-benar jalan, [buka di sini](https://tomat.jagungbaru.com/banner/sb99?utm_source=blog&utm_campaign=offside-var-toleransi-5-cm-satu-frame).
<!-- /cta-funnel -->

Baca juga: [over/under total gol: garis 2,5 dan push](/posts/over-under-total-gol-garis-2-5-push/), [handicap Asia: voor dan menang setengah](/posts/handicap-asia-voor-menang-setengah/), [format odds desimal, Malay, Indo, HK](/posts/format-odds-desimal-malay-indo-hk/), [ganjil-genap total gol](/posts/ganjil-genap-total-gol-genap-5063-persen/), [gol setelah menit 90](/posts/gol-setelah-menit-90-harga-adil/), [tenis: peluang set ke peluang match](/posts/tenis-peluang-set-ke-peluang-match/).

Sumber: IFAB Law 11 · ESPN VAR tracker 2022-23 & 2024-25 · Sky Sports & Yahoo (thicker lines 5 cm) · Premier League & ESPN (SAOT 30 kamera, 100 fps) · Wikipedia SAOT & Nature Sci Rep (FIFA 12–29 kamera, 50 fps, sensor bola 500 Hz, <3 cm/<0,5 s, ambang 10 cm) · OddAlerts (1.115 gol) · English Football Vault (1.045 gol).
