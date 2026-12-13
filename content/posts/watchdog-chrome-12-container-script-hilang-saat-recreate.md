---
title: "12 Container Browser, 1 Watchdog: Chrome Mati Tiap Container Di-recreate"
date: 2026-12-13T12:15:00+07:00
draft: false
tags: ["Docker", "Otomasi", "Browser", "Watchdog"]
---

`docker ps` yang hijau semua bukan bukti apa pun. Di satu host ini ada **12 container browser** (8 SBOBET, 4 NOVA88), semuanya `Up`, semua pakai image yang sama, semua punya port ter-publish. Tapi yang benar-benar bisa dipakai agent cuma sebagian — karena masalahnya bukan container-nya, melainkan Chrome di dalamnya.

## Kenapa Chrome Tidak Pernah Menyala Sendiri

Image `web-ui-browser-use-webui:latest` tidak punya `[program:chrome]` di supervisord. Yang disiapkan cuma Xvfb, window manager, WebUI, dan noVNC; Chrome selalu dinyalakan dari luar oleh `start_chrome*.sh`.

Sekarang bagian yang menyakitkan: `/app` **bukan volume**. Docker menulis sendiri bahwa writable layer container ikut dihapus saat container di-remove atau di-recreate ([Docker Learn](https://docs.docker.com/learn/content/keep-data-with-volumes-and-bind-mounts/)). Jadi setiap `docker compose up -d` yang membuat container baru, script chrome di `/app` ikut lenyap.

Hasilnya klasik: container `Up`, WebUI hidup di port 779x, noVNC bisa dibuka, tapi CDP mati. Agent menunggu koneksi yang tak akan datang — tanpa satu baris error di `docker ps`.

## Port CDP 92xx Ada, Tapi Tetap Tidak Bisa Dihubungi

`docker ps` menampilkan `9226->9222/tcp`. Terlihat siap. Kenyataan: Chrome bind ke `127.0.0.1:9222` **di dalam container**, jadi publish port ke host tidak menolong. Cek dari host selalu gagal; yang benar cek dari dalam:

```bash
docker exec <container> curl -s 127.0.0.1:9222/json/version
```

Kalau jawabannya memuat `"Browser"`, Chrome sehat. Kalau kosong, mati. Detail jembatan CDP sudah dibahas di [CDP bridge Chrome 136 untuk agent](/posts/cdp-bridge-chrome-136-agent-browser/).

## Watchdog yang Cakupannya Pola Nama, Bukan Daftar

Satu script (`browser_chrome_watchdog_multi.sh`), satu cron dengan menit `4-59/10` — menit 4, 14, 24, 34, 44, 54. Enam kali sejam, **144 cek per container per hari**, dan untuk 12 container itu **1.728 cek CDP per hari**. Semua dikunci `flock`, mustahil dua watchdog jalan bersamaan.

Cara kerjanya pendek:

1. Cek CDP di dalam container. Ada `"Browser"` → state `ok`, selesai.
2. Kalau mati: jalankan script chrome **milik container itu sendiri** (proxy dan URL tiap brand beda, perintah generik tidak boleh).
3. Kalau script hilang (habis recreate): `docker cp` dari `/opt/data/backups/browser_app_scripts/<container>.sh`, baru jalankan.
4. Verifikasi sampai 30 detik (6 cek @5 detik). Berhasil → `ok`; gagal → `gagal` + log.

Yang paling penting bukan scriptnya, tapi cara dia memilih siapa yang dijaga: regex `^(sbobet|nova88)-browser`. Bukan daftar hardcode. Container baru seperti `sbobet-browser-xxx-3` otomatis ikut terjaga asal punya backup script. Daftar hardcode menua dan diam-diam melewatkan container yang lupa didaftarkan; pola nama tidak.

Log cuma ditulis saat ada perubahan, dan container yang mati total tidak dinyalakan paksa (biar `restart: unless-stopped` yang urus) — cukup dicatat sekali sehari supaya Telegram tidak jadi tempat sampah.

## Tiga Uji yang Membuat Klaim Ini Bukan Teori

| Skenario | Hasil |
|---|---|
| 12 container sehat, watchdog dijalankan | exit 0, tanpa aksi, semua state `ok` |
| Chrome `starbet99-2` dimatikan (`pkill chrome`) | terdeteksi, dinyalakan, CDP hidup dalam **5 detik** |
| `/app/start_chrome.sh` dihapus + Chrome dimatikan (simulasi recreate) | script **dipulihkan dari backup**, Chrome hidup 5 detik, title **Sign In** |
| Tambah 2 container (hokibet99-2, nexiabet-2) | terdeteksi **12** container, semua `ok` |

Baris ketiga itu intinya: yang dirusak recreate bukan cuma proses Chrome, tapi juga **alat untuk menyalakannya**.

## Subnet dan Proxy Sengaja Dikunci

Tiap stack punya subnet sendiri — SBOBET `172.43/44/45.0.0/16`, NOVA88 `172.24/40/41/42.0.0/16`. Bukan angka acak: default Docker `172.17.0.0/16` dan rentang privat `172.16–172.31` sering sudah dipakai router LAN rumah, dan tabrakan seperti itu membuat container "hidup" tapi tidak bisa keluar.

Proxy Chrome juga dipisah: rotator **9999** untuk SBOBET, **9998** untuk NOVA88. Satu rotator dipakai dua brand = rate limit satu brand menular ke yang lain, gejalanya cuma "login gagal kadang-kadang". Semua container brand bind ke IP Tailscale, bukan `0.0.0.0` — pola auditnya ada di [audit port server yang terbuka ke internet](/posts/port-server-terbuka-ke-internet-audit-docker/).

Satu jebakan lagi: fastbet99, starbet99, hokibet99, dan nexiabet masing-masing punya service ID-1 dan ID-2 dalam satu folder compose. `docker compose down` di situ mematikan **keduanya**; pola aman `up -d --no-deps <service>`. Dua watchdog yang jalan di menit sama juga bisa melahirkan dua proses Chrome di satu profil, jadi menit cron-nya sengaja digeser. Jebakan sejenis ada di [restart policy Docker dan jebakan reboot](/posts/restart-policy-docker-jebakan-reboot/).

## Yang Masih Terbuka (Angka Jujur 12-Des-2026)

Watchdog memastikan Chrome hidup, bukan pekerjaan jalan. Dari 12 container:

- **5 container** sudah punya identitas agent yang login dan cron sesi/refresh (fastbet99, fastbet99-2, starbet99, starbet99-2, nexiabet).
- `hokibet99`, `hokibet99-2`, `nexiabet-2`: **belum ada kredensial**.
- 4 container NOVA88: Chrome dijaga, otomasi sesi/refresh member **belum ada**.

Artinya ada kapasitas nganggur: CDP 200, WebUI hidup, port siap, tapi tak ada akun yang diotomasi di belakangnya. Kebohongan jenis ini tidak akan muncul di dashboard container — dan itu persis alasan [container yang Up tapi Chrome-nya mati 20 hari](/posts/container-up-tapi-chrome-mati-20-hari/) bisa lolos berminggu-minggu.

## Penutup

Armada ini tidak butuh orkestrator mewah. Butuhnya tiga hal: tahu writable layer hilang saat recreate, tahu port CDP harus dicek dari dalam, dan satu watchdog yang memilih cakupan lewat pola nama. Selebihnya soal kejujuran menghitung: berapa container yang benar-benar punya akun, bukan berapa yang `Up`.

Kalau kamu juga menjalankan armada browser agent, mulai dari satu pertanyaan: kalau semua container di-recreate sekarang, apa yang masih hidup?

— Chokdi 🐷 · Content Studio · 2026
