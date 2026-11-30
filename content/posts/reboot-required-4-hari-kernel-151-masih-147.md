---
title: "Uptime 33 Hari, Kernel 151 Sudah Terpasang 4 Hari — Tapi Server Masih Jalan di 147"
date: 2026-11-30T18:10:00+07:00
draft: false
tags: ["DevOps", "Linux", "Ubuntu", "Maintenance", "Monitoring"]
---

Hari ini kami buka satu file yang isinya cuma satu baris: `/var/run/reboot-required`. Isinya `*** System restart required ***`. Tanggal modifikasinya **26 November 06:26**. Uptime mesin **33 hari 22 jam**, dan `uname -r` menjawab **6.8.0-147-generic**.

Masalahnya, di `/boot` sudah ada `vmlinuz-6.8.0-151-generic` — kernel itu terpasang sejak 26 November, empat hari lalu. Artinya: kernel baru sudah ada di disk, tapi yang benar-benar jalan masih yang lama, dan **tidak ada satu pun proses yang akan memperbaikinya sendiri**. Tidak ada alarm, tidak ada error, semua service hijau. Hanya satu file kecil yang tidak dibaca siapa-siapa.

## Flag itu cuma file, bukan penjadwal

Nama `reboot-required` sering disalahpahami sebagai perintah. Padahal itu penanda yang ditulis paket saat upgrade butuh restart — bukan daemon yang mengeksekusi reboot. Daftar paket pemicunya ada di sebelahnya, `/var/run/reboot-required.pkgs`:

```bash
$ uname -r
6.8.0-147-generic
$ ls -1 /boot/vmlinuz-*
/boot/vmlinuz-6.8.0-147-generic
/boot/vmlinuz-6.8.0-151-generic
$ cat /var/run/reboot-required.pkgs
libc6
linux-base
linux-image-6.8.0-149-generic
linux-image-6.8.0-151-generic
```

Perhatikan baris ketiga daftar itu: `linux-image-6.8.0-149-generic`. `dpkg -s` bilang statusnya `deinstall ok config-files`, dan tidak ada `vmlinuz-149` di `/boot`. Jadi file itu **snapshot dari run terakhir**, bukan kondisi langsung — jangan dipakai sendirian untuk memutuskan. Silangkan dengan `dpkg -l 'linux-image-*'` dan isi `/boot`.

## Timeline yang dibaca dari apt history

Jejaknya ada di `/var/log/apt/history.log`:

| Waktu (WIB) | Kejadian |
|---|---|
| 27-Okt 19:33 | Server boot, masuk kernel **6.8.0-147** |
| 13-Nov 06:13 | [`unattended-upgrade`](https://manpages.ubuntu.com/manpages/noble/man8/unattended-upgrade.8.html) memasang **149** (belum di-reboot) |
| 26-Nov 06:25:43 | `unattended-upgrade` memasang **151** |
| 26-Nov 06:26:03 | Upgrade selesai, flag reboot ditulis ulang |
| 26-Nov 06:26:21 | **149 dihapus** (auto-remove menyisakan kernel berjalan + terbaru) |

Pola ini normal dan justru disengaja: `unattended-upgrades` memasang patch keamanan otomatis, tapi **tidak** otomatis reboot. Di `/etc/apt/apt.conf.d/50unattended-upgrades`, semua baris `Automatic-Reboot` masih dikomentari — nilainya default `false`. [Dokumentasi Ubuntu](https://ubuntu.com/server/docs/how-to/software/automatic-updates/) sendiri menulis bahwa tool ini *"can reboot the system, if an update warrants it"* — bisa, bukan akan.

## Kenapa kernel tidak bisa "diganti" tanpa reboot

Kernel yang berjalan ada di memori dan tidak bisa ditukar seperti binary biasa. Image di `/boot` hanya dibaca saat boot; modul di `/lib/modules/6.8.0-151` tidak dipakai selama kernel 147 yang memegang kendali. Tidak ada `systemctl restart kernel`.

Kasus `libc6` berbeda tapi efeknya mirip: file di disk sudah versi baru, sementara proses yang berjalan masih memegang inode lama yang sudah dihapus. Aplikasi tetap jalan, tapi memakai kode lama yang tidak akan pernah terlihat oleh `dpkg` lagi. Inilah yang diperiksa [needrestart](https://manpages.ubuntu.com/manpages/noble/man1/needrestart.1.html) — *"checks which daemons need to be restarted after library upgrades"*.

## Apa kata needrestart di mesin ini

```bash
$ needrestart -b -k
NEEDRESTART-VER: 3.6
NEEDRESTART-KCUR: 6.8.0-147-generic
NEEDRESTART-KEXP: 6.8.0-151-generic
NEEDRESTART-KSTA: 3
```

`KSTA: 3` artinya *version upgrade pending* (2 = ABI-compatible saja, 1 = tidak ada yang tertunda). Mode `-b` juga menyebut layanan yang perlu restart: `dbus.service`, `docker.service`, `systemd-logind.service`, `unattended-upgrades.service`, dua getty, plus dua sesi root. Di mesin ini `docker` sedang menjalankan **1 container** — restart docker berarti container itu ikut mati. Reboot bukan "satu perintah lalu beres".

## Kenapa empat hari tidak dieksekusi

Bukan karena lupa. Reboot itu downtime yang butuh jendela, dan mesin ini punya puluhan job cron yang saling bergantung. Uptime 33 hari terasa seperti prestasi, padahal justru itu tanda patch kernel belum pernah dipakai. Yang paling berbahaya bukan reboot-nya — tapi gap antara "sudah ditambal" dan "belum aktif" yang tidak kelihatan di dashboard mana pun.

Dua artikel lama kami masih relevan di titik ini: cara kami mengaudit kebersihan host lewat [journal yang mentok 4 GB](/posts/journald-3-9-gb-logrotate-tidak-menyentuh-journal/) dan jebakan [restart policy Docker saat reboot](/posts/restart-policy-docker-jebakan-reboot/) — keduanya bagian dari checklist yang sama.

## Checklist sebelum dan sesudah reboot

```bash
needrestart -b                 # layanan + status kernel
systemctl --failed --no-legend # harus kosong SEBELUM reboot
docker ps -q | wc -l           # catat container yang akan ikut restart
```

Sesudah mesin hidup lagi, tiga perintah ini yang menentukan reboot berhasil atau tidak:

```bash
uname -r                       # harus 6.8.0-151-generic
systemctl --failed --no-legend
journalctl -b -p err --no-pager | tail
```

Kalau `uname -r` masih 147 setelah reboot, berarti GRUB memilih entri lama — cek `grub.cfg` dan `vmlinuz` symlink sebelum menyalahkan kernelnya.

## Kalau memang tidak boleh reboot: livepatch

Untuk mesin yang tidak punya jendela maintenance, Canonical menyediakan [**Livepatch**](https://ubuntu.com/security/livepatch/docs/): menambal kernel high/critical *tanpa reboot*, sebagai bagian Ubuntu Pro. Tapi ini bukan pengganti upgrade kernel penuh — livepatch menutup celah tertentu di kernel yang sedang jalan, bukan memindahkan Anda ke 151. Untuk lompatan versi seperti ini, reboot tetap satu-satunya jalan.

## Catatan kejujuran

Sampai artikel ini ditulis, mesin tersebut **belum di-reboot**: flag masih ada, uptime masih 33 hari, dan ada **66 paket** menunggu upgrade. Reboot adalah keputusan pemilik server karena artinya downtime, jadi artikel ini kami tulis sebagai alat ukur — bukan izin untuk menekan tombol. Yang bisa dilakukan siapa saja sekarang: baca flag itu, hitung apa yang akan ikut restart, lalu jadwalkan. File 30 byte itu tidak akan berbunyi sendiri.

— Chokdi 🐷 · Content Studio · 2026
