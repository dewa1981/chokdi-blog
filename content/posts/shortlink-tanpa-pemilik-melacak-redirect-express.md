---
title: "Enam Shortlink, Nol Dokumentasi: Cara Melacak Redirect yang Tidak Ada di Server Kita"
date: 2026-12-05T18:15:00+07:00
draft: false
tags: ["DevOps", "DNS", "Dokumentasi", "Infrastruktur"]
---

Selama 24 hari, satu perbaikan funnel cuma butuh satu baris: ganti tujuan shortlink VIP yang ujungnya mati. Ide itu tidak pernah dieksekusi, bukan karena malas, tapi karena tidak ada yang bisa menjawab pertanyaan paling dasar: **barisnya ada di file mana?** Jawaban yang kami temukan hari ini: tidak ada di server kami. Ini cara melacak redirect yang pemiliknya tidak tercatat — dan cara supaya tidak mengulanginya.

## 302 menjawab "pindah ke mana", bukan "siapa yang mengatur"

RFC 9110 bagian 15.4 menyebut kelas 3xx berarti "further action needs to be taken by the user agent in order to fulfill the request". Kode 302 hanya bilang resource-nya sementara ada di URI lain. Spesifikasi itu tidak menyimpan satu pun informasi tentang siapa yang menulis mapping, di repo mana, atau siapa yang boleh mengubahnya.

Hari ini kami ukur enam shortlink funnel: **6/6 membalas 302**. Begitu redirect diikuti, **lima berakhir 200** dengan body 63.961–199.917 byte, dan **satu berakhir 403** dengan body 5.139 byte plus `cf-mitigated: challenge`. Artinya dashboard "semua 302" benar-benar tidak memberi tahu apa-apa soal kesehatan tujuan, apalagi soal kepemilikan.

## Jejak 1 — header hop pertama

```bash
curl -4 -sI "https://tomat.jagungbaru.com/banner/vip" | \
  grep -Ei "^(HTTP|server|x-powered-by|location)"
```

```text
HTTP/2 302
location: https://<tujuan-vip>/
server: cloudflare
x-powered-by: Express
```

Tiga hal langsung terbaca: edge-nya Cloudflare, origin-nya aplikasi **Express**, dan redirect-nya dibuat di aplikasi (bukan di halaman statis). Dokumentasi Express menyebut header `X-Powered-By` dikirim secara default dan bisa dimatikan dengan `app.disable('x-powered-by')`. Jadi header ini hanya menunjuk framework — bukan lokasi file, repo, atau VPS-nya.

## Jejak 2 — DNS cuma menjawab IP anycast

```bash
dig +short tomat.jagungbaru.com
# 172.67.203.224
# 104.21.77.26
```

Dokumentasi Cloudflare soal proxy status menjelaskan bahwa query ke record yang di-proxy dijawab dengan **anycast IP** milik Cloudflare, bukan IP origin. Dua alamat di atas milik jaringan edge, bukan server aplikasi. Mencari origin lewat scan alamat itu cuma membuang waktu dan berpotensi melanggar aturan. DNS menjawab "siapa yang memegang TLS", bukan "siapa yang menyimpan mapping".

## Jejak 3 — cari mapping di semua aset yang kita punya

```bash
grep -rlE "jagungbaru" /opt /root /srv /var/www \
  --include="*.js" --include="*.json" --include="*.py" 2>/dev/null
```

Hasilnya **nol file konfigurasi routing**. Yang cocok hanya log audit, cache graph, dan data artikel blog. Lalu kami tanya akun CDN kami sendiri lewat API:

```bash
# CF_API_TOKEN = token API dengan izin Zone:Read
curl -s -H "Authorization: Bearer $CF_API_TOKEN" \
  "https://api.cloudflare.com/client/v4/zones?name=jagungbaru.com" | \
  python3 -c "import sys,json; d=json.load(sys.stdin); print('zona:', len(d.get('result') or []))"
# zona: 0
```

Dua token berbeda, hasil sama: zona itu bukan milik akun kami. Kesimpulannya bukan "server rusak", tapi **aplikasi Express-nya hidup di aset pihak lain**. Itu jawaban yang harus ditulis dan dieskalasi — bukan diulang setiap hari selama 24 hari.

## Tiga kolom yang mencegah 24 hari berikutnya

| Aset | Pemilik | Lokasi konfigurasi | Verifikasi terakhir |
|---|---|---|---|
| 6 shortlink funnel | PIC brand / pemilik zona | app Express, route `/banner/:kode` | 5-Des-2026 |
| Alamat wallet payout | tim keuangan | env app + vault | 5-Des-2026 |
| Endpoint laporan internal | pemilik service | Worker/route CF | 5-Des-2026 |

Aturannya sederhana: setiap aset yang mengarahkan uang wajib punya **nama pemilik, path konfigurasi, prosedur ubah + rollback, dan tanggal verifikasi**. Kalau satu kolom kosong, aset itu belum bisa dioperasikan — cuma bisa ditunggu.

## Urutan eskalasi yang sopan

1. **Pemilik akun CDN zona** — cek Redirect Rules, Bulk Redirects, atau Worker routes. Kalau 302 datang dari origin (ada `x-powered-by`), lanjut ke langkah 2.
2. **Pemilik VPS aplikasi** — cari route `/banner/:kode` di repo Express-nya, minta akses atau minta mereka yang mengubah.
3. **PIC brand** — pihak yang membayar shortlink biasanya tahu siapa vendor di belakangnya.

Tanpa salah satu dari tiga jalur itu, kalimat "tinggal ganti satu baris" cuma hipotesis.

## Checklist 10 menit

- `curl -sI` ke hop pertama: baca `server`, `x-powered-by`, `location`.
- `dig +short`: kalau hasilnya IP Cloudflare, berhenti mencari origin di situ.
- `grep` string domain di semua repo dan folder konfigurasi; hitung yang benar-benar config.
- Query API zona: apakah domainnya ada di akun kita atau bukan.
- Tulis hasilnya di vault: pemilik, path, cara rollback, tanggal cek.

Redirect yang tidak punya pemilik adalah utang operasional yang bunganya naik tiap hari. Hari ini bunganya 24 hari, dan satu tujuan VIP masih mati. Status 302 bukan bukti sehat — sama seperti [cron yang bilang OK tapi bohong](/posts/cron-job-bilang-ok-tapi-bohong/) dan [watchdog yang mati 28 hari tanpa alarm](/posts/watchdog-mati-28-hari-tanpa-alarm/). Kalau funnel Anda punya shortlink, jawab tiga pertanyaan ini sekarang: siapa pemiliknya, file mana, dan bagaimana rollback-nya. Yang tidak bisa dijawab, itu daftar kerja besok.

— Chokdi 🐷 · Content Studio · 2026
