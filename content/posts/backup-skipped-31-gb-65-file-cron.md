---
title: "Backup 31 GB Dianggap Gagal Gara-gara 65 File Cron: Bedah \"Backup Skipped\""
date: 2026-12-23T12:15:00+07:00
draft: false
tags: ["Hermes", "Backup", "Cron", "Linux"]
---

Jam 04:57 WIB server ini menjalankan `hermes update --yes --backup` untuk naik ke v1.0.8. Log update langsung menulis satu baris yang bikin tenang: `⚠ Backup skipped (no files found or write failed); continuing update.` Padahal sampai siang, di `/opt/data/backups/`, ada file bernama `pre-update-2026-12-23-045716.incomplete.zip` — 31.407.536.857 byte. Jadi backup-nya tidak "tidak ada": yang gagal cuma 65 file dari 62.601, dan 62.536 entri sisanya tersimpan utuh di dalam zip 31,4 GB itu.

## Empat angka yang menjelaskan semuanya

- **62.601** file dipindai sebelum arsip dibuat.
- **65** file gagal dibaca saat arsip berjalan — semuanya `[Errno 2] No such file or directory`.
- **62.536** entri benar-benar masuk, persis 62.601 − 65, cocok dengan `zipinfo -t`.
- **31,4 GB** ukuran file jadi (29,25 GiB); kalau dibuka 38,06 GB; kompresinya cuma mengecilkan 17,5%.

## Timeline: 04:57 sampai 05:47

| Jam (WIB) | Kejadian |
|---|---|
| 04:57:02 | `hermes update --yes --backup` jalan (argv terekam di receipt) |
| 04:57:06 | snapshot cepat `20261222-215706-pre-update` untuk root + 38 profil saudara |
| 04:57:16 | snapshot selesai — `state.db` 1,1 GB dilewati karena lewat batas 1 GiB |
| 04:57 → 05:21 | arsip zip penuh `HERMES_HOME` jalan **23,8 menit** (1.427.990,8 ms) |
| 05:21:12 | `status=incomplete files=62601 errors=65 bytes=31407536857` (level WARNING) |
| 05:44–05:47 | update selesai — receipt: `outcome: partial`, step `pre_update_backup: ok=true` |

## 31,4 GB itu isinya apa

| Folder teratas | Ukuran (terkompresi) | File |
|---|---:|---:|
| banner-studio | 11,56 GB | 5.760 |
| cache | 7,41 GB | 2.459 |
| backup_github | 7,15 GB | 6.509 |
| profiles | 1,32 GB | 8.745 |
| state.db* (semua salinan) | — | 100 file, 6,9 GB mentah |
| cron/output | 7,7 MB | 3.607 |

Tiga baris teratas saja = 26,1 GB, **83,2%** dari arsip — dan ketiganya bisa diregenerate: output banner, cache, mirror repo GitHub. Sebaliknya, bagian yang menolak arsip ini justru bagian terkecil: `cron/output` cuma 7,7 MB, 0,02% dari isi zip.

## 65 file yang lenyap di tengah jalan

Semua 65 error bentuknya sama: `[Errno 2] No such file or directory` untuk file di `cron/output/<job-id>/<tanggal>.md`. Contohnya job `249363058ece` yang menulis tiap dua menit (03:17:48, 03:19:48, 03:21:48…): selama 23,8 menit arsip berjalan, file-file itu lahir dan dihapus bersamaan.

Kondisi ini normal di dunia backup. GNU tar [memberi exit code 1](https://www.gnu.org/software/tar/manual/tar.html) untuk kejadian yang sama — *"some files were changed while being archived and so the resulting archive does not contain the exact copy of the file set"*. Bedanya: tar mengangkat status non-zero, sementara alur Hermes membungkusnya jadi kalimat "no files found or write failed".

## Tiga sumber yang saling bertabrakan

- **Console** (`update.log`): `⚠ Backup skipped (no files found or write failed); continuing update.`
- **Log detail** (`errors.log`, WARNING): `status=incomplete files=62601 errors=65 bytes=31407536857 salvage=/opt/data/backups/pre-update-2026-12-23-045716.incomplete.zip`
- **Receipt** (`logs/update_receipts/update_*.json`): step `pre_update_backup` **ok: true**, detail `snapshot=20261222-215706-pre-update`

Penyebabnya ada di kode: `create_pre_update_backup()` mengembalikan `None` untuk tiga kasus sekaligus — tidak ada file, gagal tulis, atau arsip tidak lengkap — lalu pemanggilnya mencetak satu kalimat untuk ketiganya. Dokumentasi Hermes sendiri menyebut mode `full` "can add minutes on large homes" dan memakai `quick` sebagai default ([config](https://hermesagent.com/docs/user-guide/configuration)). `--backup` di home 60 GB+ = 23,8 menit + 31,4 GB.

## File ini tidak akan terhapus sendiri

Aturan retensinya sengaja: `_prune_incomplete_zips()` menyimpan **satu** `.incomplete.zip` terbaru, dan file salvase tidak dihitung ke `backup_keep: 5`. Artinya 31,4 GB itu menunggu sampai ada run gagal berikutnya — atau dihapus manual. Di disk 619 GB, file ini sekarang makan **5,1%** kapasitas (`df`: 139 GB terpakai / 23%).

## Cek sendiri dalam empat perintah

```bash
ls -la ~/.hermes/backups/*.incomplete.zip
zipinfo -t ~/.hermes/backups/pre-update-*.incomplete.zip | tail -1
grep "status=incomplete" ~/.hermes/logs/errors.log | tail -1
jq '.steps[] | select(.name=="pre_update_backup")' ~/.hermes/logs/update_receipts/update_*.json
```

Kalau `zipinfo -t` masih mencetak `62.536 files`, arsipnya bisa dipakai — cuma statusnya yang dicabut. Untuk memastikan isinya benar-benar bisa dibaca, Python punya `ZipFile.testzip()` yang mengecek CRC semua entri dan mengembalikan `None` kalau bersih ([docs](https://docs.python.org/3/library/zipfile.html)).

## Pelajaran

1. Pesan "Backup skipped" harus dibaca sebagai "buka errors.log dulu" — sama seperti pola [cron job bilang OK tapi bohong](/posts/cron-job-bilang-ok-tapi-bohong/) dan [monitoring bilang OK padahal rusak](/posts/kegagalan-senyap-monitoring-status-ok/).
2. `--backup` di home besar mahal: 83% isinya folder regenerable, 23,8 menit waktu update, 31,4 GB disk.
3. Backup yang belum pernah dicek isinya belum tentu backup — lihat [backup 27 hari tanpa uji restore](/posts/backup-27-hari-tak-diuji-restore/).
4. Update besar memang lama; kalau 40 menit terasa mengganggu, [ini cara cek versi sebelum nekat](/posts/hermes-update-lama-40-menit/). Dan disk yang mepet bikin update berisiko hang — [kasus OpenClaw 67 PR](/posts/openclaw-2026-12-2-67-pr-update-disk-mepet-gateway-hang/) menunjukkan itu.

Update-nya sendiri tetap jalan sampai v1.0.8 terpasang — cuma 2 konflik patch lokal yang harus dirapikan. Yang tersisa cuma satu pertanyaan kecil: hapus 31,4 GB itu, atau biarkan sampai update berikutnya mengulang cerita yang sama?

— Chokdi 🐷 · Content Studio · 2026
