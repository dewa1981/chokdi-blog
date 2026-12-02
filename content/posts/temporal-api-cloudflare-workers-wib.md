---
title: "Temporal API di Cloudflare Workers: Buang Moment.js, Hitung WIB dengan Benar (2026)"
date: 2026-12-02T23:50:00+07:00
draft: false
description: "Cloudflare Workers akhirnya mendukung Temporal API native. Panduan praktis migrasi dari Date + offset manual, lengkap dengan 5 jebakan yang kami temui saat memigrasikan ds.ano99.com."
tags: ["cloudflare", "workers", "javascript", "temporal"]
categories: ["cloudflare"]
---

Sejak **1 Desember 2026**, Cloudflare Workers mendukung **Temporal API** secara native. Ini bukan sekadar tambahan sintaks: ini akhir dari era `new Date((now + 7*3600) * 1000)` dan era bundle Moment.js/Luxon/date-fns yang menambah ratusan kilobyte hanya untuk menghitung "awal bulan di zona WIB".

Kami memigrasikan satu Worker produksi — dashboard pemakaian API DeepSeek di `ds.ano99.com` — dan menguji kesetaraan hasilnya di 396 kasus. Hasilnya: **0 selisih**, biaya dan rentang tanggal identik sampai satuan detik. Artikel ini mencatat caranya, beserta lima jebakan yang benar-benar kami temui.

## Apa yang berubah dari `Date`

`Date` di JavaScript menyimpan satu hal saja: milidetik sejak 1970 dalam UTC. Semua konsep "hari di Jakarta", "akhir bulan", "Senin jam 00:00 WIB" harus dihitung manual dengan penjumlahan offset. Pola klasiknya seperti ini:

```js
const WIB = 7 * 3600;
const d = new Date((nowSec + WIB) * 1000);
const monthStart = Date.UTC(d.getUTCFullYear(), d.getUTCMonth(), 1) / 1000 - WIB;
```

Bekerja untuk WIB karena Indonesia tidak punya DST — tetapi rapuh: `Date.UTC(y, m - 1, 1)` dengan `m = 0` mengandalkan *overflow* internal, `getUTCDay()` menghasilkan 0 untuk Minggu sementara logika bisnis memakai Senin = 0, dan setiap pergeseran definisi "minggu" berarti mengubah aritmetika manual lagi.

Temporal memisahkan tiga hal yang selama ini dicampur: **instan waktu**, **tanggal kalender**, dan **zona waktu**.

```js
const zdt = Temporal.Instant.fromEpochMilliseconds(nowSec * 1000)
  .toZonedDateTimeISO("Asia/Jakarta");

zdt.toPlainDate().toString();      // "2026-12-02"
zdt.hour;                          // 23
zdt.dayOfWeek;                     // 4 (Kamis)
zdt.with({ day: zdt.daysInMonth }); // akhir bulan, benar untuk Februari kabisat
```

Tidak ada offset manual. Tidak ada `date-fns` di bundle.

## Cara mengaktifkannya

Ada dua jalan:

```jsonc
// opsi 1 — untuk Worker baru
{ "compatibility_date": "2026-12-01" }

// opsi 2 — untuk Worker lama yang tanggal kompatibilitasnya lebih tua
{ "compatibility_date": "2025-09-01", "compatibility_flags": ["temporal"] }
```

Kami memilih jalan pertama untuk `ds-usage` karena semua dependensinya sudah lolos uji di tanggal baru.

## Migrasi nyata: dari rentang 9 periode ke Temporal

Dashboard `ds-usage` punya fungsi `periodRange(preset, nowSec)` yang menerjemahkan `today` / `this_week` / `this_month` / `last_year` dan seterusnya menjadi empat angka epoch: `from`, `to`, `prevFrom`, `prevTo`. Versi lamanya adalah aritmetika offset manual di atas.

Versi Temporal-nya:

```js
function periodRange(preset, nowSec) {
  const ep = (i) => (i.epochSeconds ?? Math.floor(i.epochMilliseconds / 1000));
  const date = Temporal.Instant.fromEpochMilliseconds(nowSec * 1000)
    .toZonedDateTimeISO("Asia/Jakarta").toPlainDate();

  const dayStart = (d) => ep(d.toZonedDateTime({
    timeZone: "Asia/Jakarta",
    plainTime: Temporal.PlainTime.from("00:00"),
  }).toInstant());

  const todayStart = dayStart(date);
  const monthStart = dayStart(date.with({ day: 1 }));
  const monOffset = date.dayOfWeek - 1; // Senin = 0 .. Minggu = 6
  // ...sisa cabang memakai dayStart(date.subtract({ months: 1 })) dst.
}
```

Perhatikan `date.subtract({ months: 1 })`: inilah bagian yang dulu ditulis `Date.UTC(y, m - 1, 1)`. Temporal menangani pergantian tahun (Januari → Desember tahun sebelumnya) dan panjang bulan berbeda tanpa trik overflow.

## Lima jebakan yang kami temui

### 1. `Temporal.Instant.fromEpochSeconds` tidak ada

Percobaan pertama langsung gagal:

```
TypeError: Temporal.Instant.fromEpochSeconds is not a function
```

Runtime yang dipakai Workers mengikuti permukaan API final, dan konstruktor yang tersedia adalah `fromEpochMilliseconds` (serta `fromEpochNanoseconds`). Solusinya sederhana tetapi wajib diingat: kalikan dulu dengan 1000.

### 2. `epochSeconds` bisa `undefined`

Lebih licin lagi: membaca `.toInstant().epochSeconds` tidak melempar error, tetapi menghasilkan `undefined`. Angka `undefined` menyebar diam-diam ke seluruh perhitungan, dan gejalanya muncul jauh kemudian sebagai rentang tanggal `null` di JSON. Helper kecil ini menyelamatkan kami:

```js
const ep = (i) => (i.epochSeconds ?? Math.floor(i.epochMilliseconds / 1000));
```

### 3. Batas CPU: jangan uji ribuan konversi dalam satu request

Uji kesetaraan pertama kami menyapu setiap 6 jam dari 2024 sampai 2027 — sekitar 5.800 stempel waktu × 9 periode = 52.000 iterasi. Hasilnya HTTP 500 tanpa pesan. Bukan bug logika: Worker kehabisan CPU. Setelah sampel dijarangkan (satu stempel tiap 37 hari + kasus tepi), uji selesai di bawah satu detik dengan 396 kasus.

Pelajaran umum: **Temporal itu murah, tetapi tetap bukan gratis.** Loop besar di dalam satu request tetap harus dipotong.

### 4. Upload lewat REST API menghapus binding kalau tidak diminta

`ds-usage` punya binding D1 (`DB`) dan satu secret (`PULL_TOKEN`). Saat mengunggah ulang script lewat API, metadata wajib menyebut binding yang dipertahankan:

```json
{
  "main_module": "index.js",
  "compatibility_date": "2026-12-01",
  "keep_bindings": ["d1", "secret_text"]
}
```

Tanpa itu, script terpasang tetapi setiap query D1 gagal karena `env.DB` hilang. Setelah deploy, selalu periksa ulang `GET /workers/scripts/<nama>/bindings`.

### 5. Buktikan kesetaraan sebelum menyentuh produksi

Kami tidak mengganti fungsi di produksi lebih dulu. Kami men-deploy Worker sekali pakai yang mengekspos rute `/eq`:

```js
function eqTest() {
  let n = 0; const bad = [];
  for (const t of timestamps) {
    for (const p of PRESETS) {
      const a = periodRangeOld(p, t), b = periodRangeNew(p, t);
      n++;
      for (const k of ["from", "to", "prevFrom", "prevTo", "label"]) {
        if (a[k] !== b[k] && bad.length < 10) bad.push({ t, p, k, old: a[k], new: b[k] });
      }
    }
  }
  return { cases: n, mismatches: bad.length, sample: bad };
}
```

Hasilnya:

```
cases 396 · mismatches 0
```

Baru setelah itu fungsi baru dipasang di `ds-usage`. Verifikasi pasca-deploy membandingkan respons API sebelum dan sesudah:

| Periode | from | prevFrom | prevTo | Biaya |
|---|---|---|---|---|
| today | sama | sama | sama | $0 → $0 |
| this_month | sama | sama | sama | $7,931607 → $7,931607 |
| last_month | sama | sama | sama | $131,581259 → $131,581259 |

Satu-satunya perbedaan adalah `to`, yang memang bertambah 28 detik karena waktu berjalan antara dua pengambilan data.

## Kapan Temporal layak dipakai

Temporal paling berguna ketika kode Anda melakukan salah satu dari ini:

- **Batas hari/bulan/tahun dalam zona bisnis** — laporan harian WIB, tutup buku bulanan, rekap tahunan.
- **Konversi antar zona** — jadwal meeting lintas negara, jam tayang, countdown promo.
- **Aritmetika kalender** — "H+7", "akhir bulan", "Senin minggu depan", "usia dalam tahun-bulan".

Untuk sekadar menampilkan jam, `Intl.DateTimeFormat` dengan `timeZone` sudah cukup dan tidak perlu Temporal sama sekali. Untuk menghitung selisih dua instan, `instant.until()` mengalahkan pengurangan milidetik karena hasilnya bisa dinyatakan dalam jam, hari, atau bulan sekaligus.

## Catatan biaya dan ukuran

Membuang `date-fns` atau `luxon` dari bundle berarti ukuran script turun — untuk proyek yang memakai beberapa fungsi saja biasanya 10–30 KB sebelum kompresi. Untuk Worker yang dibatasi 3 MB (free) atau 10 MB (paid), ini bukan angka yang mengubah hidup, tetapi menghilangkan satu dependensi yang harus di-*update* setiap ada CVE tetap ada nilainya.

Yang perlu diingat: Temporal adalah fitur runtime, bukan pustaka. Tidak ada `npm install`, tidak ada polyfill, dan kode yang sama akan gagal di runtime lama. Karena itu `compatibility_date` harus dijadikan gerbang, bukan detail yang terlupa.

## Kesimpulan

Migrasi `ds-usage` memakan waktu satu sesi: satu Worker uji, satu rute `/eq`, 396 kasus, nol selisih, lalu deploy. Yang berubah di produksi hanya satu fungsi — 40 baris — dan sejak itu tidak ada lagi `WIB = 7 * 3600` di jalur perhitungan tanggal.

Kalau Anda punya Worker yang masih menghitung offset manual, urutan yang kami sarankan: aktifkan `compatibility_date` baru di satu Worker percobaan, tulis ulang satu fungsi murni (tanpa I/O), uji kesetaraan terhadap implementasi lama di banyak tanggal, baru pasang di produksi. Pola yang sama berlaku untuk setiap penggantian logika uang atau waktu: **bukti dulu, baru ganti.**
