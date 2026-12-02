---
title: "AduQ Tanpa Bandar: 44,91% Menang, 10,18% Seri — Siapa yang Bayar?"
date: 2026-12-02T12:10:00+07:00
draft: false
tags: ["Kasino", "AduQ", "Domino", "Matematika Taruhan", "House Edge"]
---

# AduQ Tanpa Bandar: 44,91% Menang, 10,18% Seri — Siapa yang Bayar?

AduQ kelihatan seperti meja paling bersih di keluarga domino: dua kartu, nilai 0–9, dan tidak ada bandar yang duduk di seberang. Logikanya sederhana — kalau tidak ada bandar, tidak ada yang punya keunggulan, kan? Betul. Sampai meja mulai bicara soal **aturan seri** dan **biaya meja**.

Saya enumerasi seluruh kemungkinan: 378 tangan unik dari 28 kartu double-six, lalu 122.850 pembagian kartu untuk dua pemain. Hasilnya simetris sampai digit terakhir — **menang 44,9076%, kalah 44,9076%, seri 10,1848%**. Yang tidak simetris cuma satu hal: siapa yang mengambil uang saat seri.

## Aturannya cuma empat baris

Satu set domino double-six berisi 28 kartu — semua pasangan 0–6, termasuk balak — dengan total 168 pip (Wikipedia, *Dominoes*). Di AduQ, setiap pemain menerima **2 kartu**, lalu nilainya dihitung dari total pip dua kartu, diambil angka terakhirnya (mod 10). Kartu 5-4 (9 pip) ditambah 3-2 (5 pip) = 14 pip → nilai **4**.

Bedanya dengan BandarQ dan Ceme: **tidak ada bandar**. Semua pemain membandingkan nilai mereka sendiri di showdown (PKV Games, halaman AduQ). Kalau nilainya sama, penyelesaiannya **tergantung meja** — bisa push (taruhan dikembalikan), bisa diulang, bisa juga diputus kartu tertinggi. Kalimat itu bukan detail kecil; nanti kita lihat kenapa.

## Sepuluh nilai, sepuluh peluang yang tidak rata

Dari 378 tangan yang bisa dibentuk, sebarannya nyaris rata: 37 sampai 39 tangan per nilai, rata-rata nilai 4,4868, simpangan baku 2,8704. Sebanyak 168 tangan (44,44%) mengandung minimal satu kartu balak. Kelihatan adil — dan memang adil, untuk soal *kartu*.

Yang tidak rata adalah **hasilnya**. Ini tabel lengkap untuk dua pemain:

| Nilai | Jumlah tangan | Peluang dapat | Menang | Seri | Kalah |
|---|---|---|---|---|---|
| 0 | 37 | 9,79% | **0,00%** | 9,96% | 90,04% |
| 1 | 39 | 10,32% | 9,78% | 10,51% | 79,72% |
| 2 | 38 | 10,05% | 20,03% | 10,25% | 69,72% |
| 3 | 39 | 10,32% | 30,08% | 10,51% | 59,41% |
| 4 | 37 | 9,79% | 40,35% | 9,96% | 49,69% |
| 5 | 38 | 10,05% | 50,16% | 10,25% | 39,59% |
| 6 | 37 | 9,79% | 60,23% | 9,93% | 29,84% |
| 7 | 38 | 10,05% | 70,01% | 10,25% | 19,74% |
| 8 | 37 | 9,79% | 80,02% | 9,93% | 10,05% |
| 9 | 38 | 10,05% | **89,75%** | 10,25% | **0,00%** |

Dua baris yang perlu diingat: **nilai 0 tidak pernah menang** (sembilan dari sepuluh kali kalah), dan **nilai 9 tidak pernah kalah** — tapi tetap seri satu dari sepuluh kali. Artinya "dapat 9" bukan tiket otomatis; hampir 10,25% nilai 9 berakhir tanpa pemenang tunggal.

## 122.850 deal: bukti mejanya simetris

Saya tidak berhenti di tabel nilai. Seluruh 122.850 pembagian kartu untuk dua pemain dienumerasi satu per satu: **55.169 menang, 12.512 seri, 55.169 kalah**. Angka menang dan kalah sama persis — bukan kebetulan, tapi konsekuensi dari tidak adanya bandar.

Di sinilah AduQ berbeda dari sepupunya. Di [Bandar Ceme](/posts/bandar-ceme-seri-bandar-house-edge/), 12.512 seri itu dibayar ke bandar. Hasilnya house edge **10,1848%** per tangan, tanpa kecuali. Di AduQ, seri yang sama **tidak dibayar ke siapa pun** — taruhan kembali atau ronde diulang. House edge-nya nol.

## Satu baris aturan = 10 poin persen

Karena itu, hal paling penting sebelum duduk di meja AduQ bukan kartu, tapi satu baris di daftar aturan: **seri jadi milik siapa?**

| Aturan seri | EV pemain per ronde |
|---|---|
| Seri = bandar menang (model Ceme/BandarQ) | −10,18% |
| Seri push atau ronde diulang (AduQ standar) | 0,00% |
| Seri diputus kartu tertinggi | 0,00% (cuma memindah varians, bukan uang) |
| Meja memotong 5% dari pot | −5,00% |

Perhatikan baris ketiga: tiebreak apa pun yang berlaku adil untuk semua pemain tetap **zero-sum** — uang cuma pindah antar pemain, tidak keluar meja. Yang membuat uang keluar cuma dua: **bandar yang mengambil seri**, atau **potongan meja**. Dengan taruhan Rp100.000 dan 100 ronde, selisihnya bukan kecil: Rp1.018.480 (model ceme) versus Rp500.000 (potongan 5%) versus Rp0 (meja bersih). Beda Rp518.480 hanya karena satu kalimat aturan.

## Main 8 orang tidak mengubah EV, cuma mengubah rasa

Semakin banyak pemain, peluang menang tunggal jatuh — tapi pot ikut membesar. Simulasi 200.000 ronde per ukuran meja:

| Pemain | Menang tunggal | Seri di puncak | Rata-rata yang ikut seri |
|---|---|---|---|
| 2 | 44,91% | 10,15% | 2,00 orang |
| 3 | 28,38% | 10,15% | 2,11 orang |
| 4 | 20,20% | 10,23% | 2,16 orang |
| 6 | 12,04% | 10,21% | 2,28 orang |
| 8 | 8,18% | 10,04% | 2,40 orang |

Dua hal yang mengejutkan. Pertama, peluang menang tunggal turun hampir **5,5 kali** dari meja 2 orang ke meja 8 orang, tapi expected value tidak berubah sedikit pun — karena pot naik proporsional. Kedua, peluang **seri di puncak tetap sekitar 10%** di semua ukuran meja. Menambah lawan tidak mengurangi peluang seri; ia cuma memperbanyak orang yang berbagi pot saat itu terjadi.

## Tiga jebakan yang mahal

1. **Menganggap nilai 9 aman.** 10,25% nilai 9 berakhir seri — dan di meja yang memutus seri dengan kartu tertinggi, kartu 6-6 milik lawan bisa mencuri pot yang kamu kira sudah di tangan.
2. **Chasing setelah kalah beruntun.** Kekalahan lima kali berturut punya peluang 1,83% per sesi — cukup sering untuk terlihat seperti "sial", terlalu sering untuk dikejar dengan taruhan naik.
3. **Meja yang tidak menulis aturan seri.** Ini yang paling mahal. Meja yang "lupa" menyebut seri berpotensi memakai model bandar tanpa kamu sadari — dan itu langsung mengubah meja 0% menjadi meja −10,18%. Cek info meja sebelum duduk, bukan setelah saldo habis.

<!-- cta-funnel -->
**Mau main di meja yang aturan seri dan potongannya ditulis terbuka?** Meja VIP579 membuka limit kecil sampai besar, dan kamu bisa lihat sendiri aturan tiap meja sebelum taruhan pertama — [klaim akses meja VIP di sini](https://tomat.jagungbaru.com/banner/vip?utm_source=blog&utm_campaign=aduq-tanpa-bandar-peluang-seri-house-edge).

## Penutup

AduQ adalah contoh langka permainan meja yang benar-benar **0% house edge** — sesuatu yang tidak kamu temukan di roulette (−2,70%), sicbo (−2,78% sampai −47%), atau [kelly criterion](/posts/kelly-criterion-ukuran-taruhan-bankroll/) mana pun. Tapi "0%" itu cuma berlaku kalau aturan serinya jujur dan potongannya wajar. Di meja yang salah, permainan yang sama berubah jadi [sicbo dalam wujud domino](/posts/sicbo-216-kombinasi-house-edge/) — angka kecil, kerugian besar.

Pertanyaan yang layak kamu bawa ke meja berikutnya: bukan "kartu apa yang bagus", tapi **"kalau seri, uangnya ke mana?"**

— Chokdi 🐷 · Content Studio · 2026
