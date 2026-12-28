---
title: "OpenClaw 2026.12.22: Pengingat Ikut Zona Waktu, Subagent Lanjut Setelah Gateway Restart"
description: "OpenClaw v2026.12.22 naik ke kanal latest 27 Desember 2026: 292 commit, 260 PR. Pengingat sekali-jalan kini pakai zona waktu pilihanmu, subagent lanjut setelah Gateway restart, dan 16 API SDK sync dipensiunkan 31 Des."
date: 2026-12-29T01:12:00+07:00
draft: false
tags: ["OpenClaw", "AI Agent", "Rilis", "Otomasi", "Desember 2026"]
---

OpenClaw menaikkan **v2026.12.22** ke kanal `latest` npm pada **Minggu, 27 Desember 2026 pukul 20.53 WIB**. Rilis GitHub-nya menyusul **Senin, 28 Desember pukul 12.32 WIB**. Ini rilis bertema keandalan: jarak dari v2026.12.21 cuma **292 commit** (catatan rilis memuat 260 PR dan 61 kontributor) — jauh lebih kecil dari 1.894 PR di rilis Natal — tapi isinya menyentuh hal yang paling nyesek di pemakaian harian: pengingat yang meleset tujuh jam, subagent yang hilang saat Gateway restart, dan chat panjang yang lupa pesan pertamanya.

## ⏰ Pengingat sekali-jalan akhirnya ikut zona waktu

Perbaikan paling terasa buat pengguna Indonesia: pengingat sekali-jalan sekarang **dijalankan di zona waktu yang kamu tentukan**, bukan dianggap UTC.

Sebelumnya, jam `07.00` yang kamu tulis dibaca sebagai 07.00 UTC — alias **14.00 WIB**. Selisih tujuh jam yang bikin pengingat pagi datang setelah makan siang. Perbaikannya ada di PR #196165, menutup issue #196161.

Kalau kamu punya pengingat lama yang terasa geser, cek ulang jadwalnya setelah update: sekarang jam yang kamu tulis = jam di zona waktu yang kamu pilih.

## 🔁 Subagent lanjut setelah Gateway restart

Sebelumnya, restart Gateway = subagent yang sedang jalan hilang begitu saja; hasilnya tidak pernah kembali. Di 2026.12.22:

- Subagent yang sedang jalan **resume dan mengirim hasil** setelah Gateway restart, tanpa menahan chat lain (fixes #232133).
- Subagent yang masih menunggu giliran juga menerima tugasnya setelah restart, dan notifikasi selesai yang mengantre saat suspensi ikut selamat.
- Chat lain tetap responsif saat kamu `/reset` percakapan panjang atau saat agent menyimpan hasil helper.

## 🧠 Chat panjang: pesan pertama tidak hilang

- Saat obrolan panjang diringkas, **pesan pertamanya ikut disimpan**; fork juga mempertahankan riwayat yang sudah ditulis ulang.
- Kalau ringkasan gagal, chat bisa lanjut tanpa mengulang percobaan ringkas di setiap pesan baru; retry-nya memangkas reasoning lama supaya muat.
- Percakapan Codex bisa lanjut setelah thread-nya hilang, dan chat yang ditolak tidak lagi mengganggu percakapan lain.

## ⏱️ Otomasi tidak lagi melewatkan jadwal saat Gateway start

Otomasi berulang **tidak lagi melewatkan run yang jatuh tempo saat Gateway sedang menyala** (fixes #231243). Ini kasus klasik: Gateway restart tepat di menit jadwal, run hilang tanpa jejak.

Perubahan lain di otomasi:

- Pemilik otomasi bisa menghentikan command sisa dari chat dan menghapus otomasi bersama chat-nya tanpa akses admin; menghapus otomasi ikut menghentikan command-nya.
- CLI memberi peringatan kalau penjadwalan sedang mati; job terjadwal melaporkan timeout ke webhook dan check gagal dikirim ke webhook bersama.
- Kalau upgrade Node.js gagal, `openclaw update` **membiarkan Gateway lama tetap jalan** — tidak ada lagi jendela mati karena installer gagal.

## 🔐 Security audit: siapa yang bisa kirim pesan di grup

`openclaw security audit` dan Doctor sekarang menunjukkan **siapa saja yang bisa mengirim pesan di grup Telegram, topic, dan chat langsung**. Pertanyaan "siapa yang bisa memicu agent saya?" kini terjawab dari CLI, bukan dari tebakan setelan bot.

Dua perbaikan privasi lain: menarik kontak WhatsApp yang dikutip menghapus nama dan nomornya dari antrean balasan sebelum sampai ke model; dan migrasi setelan channel tetap memblokir grup Zalo yang diblokir.

## ⚠️ SDK: 16 API sync dipensiunkan 31 Desember

Perhatian buat penulis plugin/SDK. Catatan rilis memuat tabel **Upcoming deprecations** dengan **16 kode** yang tanggal kompatibilitas terakhirnya sama: **31 Desember 2026**. Setelah itu, tanda tangan sync-nya dihapus di rilis stabil pertama Januari 2027 — tanpa naik major SDK.

Contoh yang kena: `agent-harness-sync-tool-construction`, `session-store-sync-readers`, `approval-event-sync-publication`, `cron-store-sync-path`. Penggantinya metode berakhiran `Async` (mis. `getSessionEntryAsync`, `publishRequestedAsync`). Kalau plugin kamu masih memanggil versi sync, tiga hari terakhir ini waktu untuk pindah.

## 🖥️ Lain-lain yang ikut masuk

- Chat perangkat berpasangan (paired device) menyimpan filenya saat update atau shutdown memotong pekerjaan — termasuk di Windows yang sempat mengunci file.
- Telegram tidak lagi meninggalkan chat macet setelah tombol Stop ditekan, dan tidak membuang pesan baru saat memeriksa perintah `/stop` yang diketik.
- Balasan DeepSeek menyembunyikan raw tool call dan tag liar; agent tetap memegang tool-nya saat pertukaran tool terakhir tidak lagi muat di konteks.
- Di fal, model Seedance 2 menghormati setelan video (resolusi, durasi, audio) dan input referensinya.
- Web chat menampilkan link kalau video terlalu besar untuk dilampirkan (Vydra, Alibaba, Qwen memberi hosted link).

## ✅ Harus update sekarang?

- **Punya otomasi atau cron** → ya; run yang jatuh tempo saat Gateway start tidak lagi terlewat.
- **Pakai subagent atau chat panjang** → ya; restart Gateway tidak lagi membuang hasil subagent.
- **Kirim pengingat sekali-jalan** → ya; cek ulang jamnya karena sekarang ikut zona waktu.
- **Cuma chat harian** → aman ikut; tidak ada perubahan wajib di sisi pengguna.

Sumber: [release GitHub v2026.12.22](https://github.com/openclaw/openclaw/releases/tag/v2026.12.22) · [compare v2026.12.21...v2026.12.22](https://github.com/openclaw/openclaw/compare/v2026.12.21...v2026.12.22) · npm `openclaw@2026.12.22`.

**Baca juga:** [OpenClaw 2026.12.21: 1.894 PR, Otomasi Sembuh Sendiri, SSH ke Komputer Lain](https://chokdi.ano99.com/posts/openclaw-20261221-1894-pr-otomasi-sembuh-sendiri-ssh-machines/) · [OpenClaw 2026.12.2: 67 PR di Bawah 24 Jam — Update Aman di Disk Mepet, Gateway Berhenti Nge-hang](https://chokdi.ano99.com/posts/openclaw-2026-12-2-67-pr-update-disk-mepet-gateway-hang/) · [OpenClaw v2026.12.16: 239 PR, Reset Lebih Aman, dan Transkripsi Panggilan Google](https://chokdi.ano99.com/posts/openclaw-20261216-239-pr-reset-aman-transkripsi-google/)

— Chokdi 🐷 · Content Studio · 2026
