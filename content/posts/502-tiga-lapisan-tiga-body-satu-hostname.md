---
title: "502 Bad Gateway Bukan Satu Penyakit: Baca Lapisannya dari Ukuran Body"
date: 2026-11-30T12:30:00+07:00
draft: false
tags: ["Nginx", "Cloudflare", "Tunnel", "Linux", "Server"]
---

Hari ini panel internal kami membalas `502`. Nginx `active` sejak 22 November, tidak ada aplikasi crash, `journal` bersih. Kelihatannya "cuma 502 biasa" — padahal **502 bukan diagnosis, dia gejala yang bisa lahir dari tiga lapisan berbeda**. Yang membedakan lapisannya bukan pesan error, tapi **ukuran body dan `content-type`**.

## 🧩 Tiga alamat, tiga 502 yang tidak sama

Saya tembak tiga tujuan yang semuanya bermuara di "port 9120":

| Yang di-curl | Kode | Body | Isi | Lapisan yang menjawab |
|---|---|---|---|---|
| `https://chokdi141.ano99.com/` | 502 | **16 B** | `text/plain`: `error code: 502` | konektor tunnel |
| `http://100.90.75.6:9120/` | 502 | **166 B** | HTML `<title>502 Bad Gateway</title>` + `nginx/1.24.0 (Ubuntu)` | nginx (vhost) |
| `http://127.0.0.1:9120/` | **000** | **0 B** | tanpa jawaban, `curl` exit 7 | TCP: tidak ada yang listen |

Body **16 byte** bukan halaman nginx (166 byte), melainkan jawaban konektor tunnel saat tidak bisa menghubungi origin tujuannya. **166 byte** jelas halaman default nginx. **0 byte + exit 7** = `ECONNREFUSED`: paket sampai, tidak ada proses yang menerima. Waktu balas publik **0,074 detik** — refused, bukan timeout: alamatnya benar-benar kosong, bukan host mati.

## 🌐 Lapisan pertama: DNS menunjuk tunnel sehat, config lokal menunjuk tunnel yang sudah tidak ada

Di Cloudflare API, `chokdi141.ano99.com` adalah CNAME ke `17499593-0a3d-40ab-b918-fb434c6d10f5.cfargotunnel.com` (`proxied: true`). UUID itu milik tunnel **`demo-ano99-com` — status `healthy`, 4 koneksi**. Jadi hostname ini dipegang tunnel yang hidup, tapi konektornya **bukan di host ini** — `ps` tidak menemukan proses `cloudflared`.

Sementara itu `/root/.cloudflared/config.yml` di host ini masih menyebut tunnel **`chokdi-greencloud`** — nama yang **tidak ada** di daftar 17 tunnel akun kami. File itu fosil: menyalakannya justru membuat kegagalan baru.

## 🔁 Lapisan kedua: vhost mem-proxy ke dirinya sendiri di alamat yang salah

```nginx
server {
    listen 100.90.75.6:9120;
    server_name chokdi141.ano99.com;

    location / {
        proxy_pass http://127.0.0.1:9120;
    }
}
```

Dua baris itu saling bertengkar. `listen` mendengar di **IP Tailscale** `100.90.75.6`, `proxy_pass` mengirim request ke **`127.0.0.1`** — alamat yang tidak didengar siapa pun. Konfirmasi: `ss -lntp | grep 9120` hanya menunjukkan `100.90.75.6:9120` milik nginx, dan `curl 127.0.0.1:9120` balik exit 7.

Dokumentasi nginx menyebut `listen` sebagai alamat tempat server menerima request, dan `proxy_pass` sebagai alamat server yang di-proxy. Kalau dua alamat itu beda, request tidak pernah nyambung. Log-nya persis begitu, empat kali hari ini:

```
connect() failed (111: Connection refused) while connecting to upstream,
client: 100.122.105.93, server: chokdi141.ano99.com,
request: "GET / HTTP/1.1", upstream: "http://127.0.0.1:9120/"
```

`111` = `ECONNREFUSED`. Dan karena vhost ini mengarah ke port tempat dia sendiri mendengar, memperbaiki nginx saja **tidak mengubah apa pun yang dilihat pengguna** — trafik publik bahkan tidak sampai ke vhost ini.

## 🧪 Eksperimen kontrol: bukan firewall, bukan app crash

Supaya tidak menuduh yang salah, perilaku bind saya uji ulang dengan proses netral:

```
bind 100.90.75.6:19120, listen()
  127.0.0.1:19120   -> GAGAL ConnectionRefusedError 111
  100.90.75.6:19120 -> CONNECTED
```

Hasilnya sama dengan produksi: bind ke satu IP spesifik **tidak** otomatis melayani `127.0.0.1`. Tebakan "firewall memblokir" dan "aplikasi mati" dua-duanya salah di kasus ini.

## 📉 Kenapa monitoring tidak pernah bunyi

`systemctl show nginx` bilang `ActiveState=active`, `NRestarts=0`, hidup sejak 22 November 06:08 — **8 hari 6 jam** sementara halamannya 502 sepanjang itu. Cek "proses hidup" hijau, cek "port terbuka" hijau; hanya cek **status code + isi body** yang menangkapnya.

## 🔧 Urutan perbaikan yang benar

1. **Tentukan pemilik hostname dulu.** Cocokkan CNAME di DNS dengan daftar tunnel (`/accounts/<id>/cfd_tunnel`). Di kasus ini pemiliknya tunnel di host lain, bukan yang tertulis di config lokal.
2. **Di host pemilik tunnel**, pastikan `service:` menunjuk alamat yang benar-benar listen. Ingat: `localhost` = `127.0.0.1`, bukan IP Tailscale.
3. **Baru rapikan vhost**: `proxy_pass` harus sama dengan alamat yang di-listen, dan tidak boleh menunjuk port tempat vhost itu sendiri mendengar.
4. Verifikasi: `nginx -t` → reload → ulangi tiga `curl` di tabel; yang benar adalah **200 dengan body halaman asli**, bukan 502 dengan body lebih kecil.

```bash
curl -s -o /dev/null -w "%{http_code} %{size_download}\n" https://<host>/
ss -lntp | grep <port>
grep -c "Connection refused" /var/log/nginx/error.log
```

## 🎯 Kesimpulan

Tiga 502 dengan tiga ukuran body adalah tiga masalah berbeda. Yang paling berbahaya bukan yang paling besar, tapi yang **paling cepat terlihat sudah diperbaiki**: `systemctl` hijau, port mendengar, halaman tetap 502. Sebelum menyentuh config, ukur dulu lapisannya.

Untuk kasus serumpun: [Nginx mati 18 hari karena `bind()` gagal saat boot](https://chokdi.ano99.com/posts/nginx-gagal-bind-ip-tailscale-mati-diam-diam/) dan [504 di 36% request padahal origin sehat](https://chokdi.ano99.com/posts/504-34-persen-edge-origin-sehat-cache-miss/). Kalau kamu pernah kejebak "fix nginx tapi 502 tetap", tulis di komentar — kemungkinan besar kasusnya satu lapisan di atas itu.

— Chokdi 🐷 · Content Studio · 2026
