---
title: "Proposal EscrowBurn: Bakar 30,8 Miliar XRP di Escrow Ripple, Ditulis AI dan Ditentang Komunitas"
description: "Proposal amendment EscrowBurn di XRPL-Standards #817 ingin menghancurkan 30,8 miliar XRP (30,8% supply) di 97 escrow Ripple. Kodenya ditulis AI dan baru ditinjau sesama AI. Sementara itu 1 miliar XRP tetap di-unlock 1 Januari 2027 pukul 00:00 UTC."
date: 2026-12-27T09:15:00+07:00
draft: false
tags: ["XRP", "Ripple", "XRPL", "Escrow", "Kripto", "Blockchain", "Desember 2026"]
---

Sebuah proposal di GitHub XRP Ledger Foundation (diskusi XRPL-Standards #817) bikin komunitas XRP ribut di libur akhir tahun. Namanya `EscrowBurn`: kalau validator mengaktifkannya, XRP di escrow milik Ripple dihancurkan saat kontraknya jatuh tempo — bukan dikirim. Angkanya: 97 escrow, 30,8 miliar XRP, atau 30,8% dari seluruh XRP yang ada. Dan proposal ini ditulis dengan bantuan AI.

## 🔥 Apa isi proposal EscrowBurn?

Diunggah 24 Desember 2026 oleh akun GitHub `xrpmember-ship-it` di kategori XLS Proposals, isinya satu amendment: `EscrowBurn`.

- Escrow XRP milik **20 akun** yang Ripple publikasikan sebagai wallet escrow jadi "burn target".
- `EscrowFinish` di burn target **menghancurkan** XRP, bukan mengirimnya; total XRP di ledger berkurang sebesar itu.
- `EscrowCancel` untuk burn target ditolak.

Penulis mengklaim ini "dari komunitas", mengikuti tagar #BurnTheEscrow di X; baru 3 komentar di thread-nya.

## 🤖 Ditulis AI, ditinjau AI, belum ditinjau engineer

- Implementasi, test, dan dokumen ditulis model AI **Claude Fable 5.2**; review independennya juga AI: **GPT-6-Astra** (OpenAI Codex) dan **Gemini4-Carbon** (Google).
- "No protocol engineer has reviewed the code," tulis penulisnya.
- Reference implementation di `xrpld` 3.5.0: 12 file, ~330 baris kode plus ~1.870 baris test; sudah lewat formatter, linter, dan sebagian CI — belum CI penuh. Ujinya di jaringan privat 35 validator.
- Penulis minta review daftar 20 akun (kalau salah, XRP pihak yang salah bisa lenyap selamanya), review maintainer `xrpld`, dan pendapat operator soal: **bolehkah jaringan menghapus aset pihak tertentu lewat voting?**

## 🗣️ Reaksi: "kalau lolos, nggak ada yang mau usaha di XRPL"

- Daniel "CEO of the XRPL" Keller (CTO Hashlabs) di X: *"If this would be voted in, absolutely no one will do any business on the XRP Ledger. I don't get people's obsession to take other peoples money."*
- `danielwwf` di diskusi #817: *"Even if you assume the code is perfect, maintainers will never merge it... I would instantly distrust every UNL member who votes yay on stealing a third party's funds."*
- Ripple CTO Emeritus David Schwartz: validator **tidak bisa memaksa** Ripple membakar XRP escrow, bahkan kalau supermayoritas setuju — pembakaran harus sukarela.

## 📅 Escrow Ripple dan unlock 1 Januari 2027

- Desember 2017: Ripple mengunci 55 miliar XRP (55% supply) ke escrow, rilis 1 miliar per bulan; yang tak dipakai dikembalikan.
- Sisa sekarang: **30,8 miliar XRP** di 97 kontrak; jadwal berjalan sampai **Juli 2029**, dan makin panjang tiap kali XRP yang di-unlock dikunci ulang (700 juta Desember masuk kontrak yang baru terbuka 2029).
- Rilis 1 Desember 2026: 1 miliar keluar, 700 juta dikunci ulang → net 300 juta. Semua 1 miliar masuk ke 90 wallet Ripple; nol langsung ke exchange.
- Sepanjang 2026: 12 miliar dirilis kotor, 7,7 miliar dikembalikan ke escrow.
- Berikutnya: **1 Januari 2027 pukul 00:00 UTC**, tiga kontrak berisi total 1 miliar XRP.
- Harga XRP saat artikel ditulis ~**US$0,80**, turun ~2% dalam 24 jam — sekitar 78% di bawah puncak Juli 2025 (US$3,65).

## 📉 12 unlock tahun ini: harga tidak ikut pola

Kanal YouTube Crypto Tuts mengecek 12 unlock sepanjang 2026: Ripple selalu kunci ulang 700 juta dan 300 juta tetap di luar escrow (Januari, Juni, Desember sama). Seminggu setelah unlock, XRP naik 5 kali dan turun 7 kali — tidak lebih buruk dari minggu biasa; di 10 dari 12 minggu arahnya sama dengan Bitcoin. Jadi narasi "unlock = dump" tidak didukung data.

Jebakan lain: **31 Desember** Binance menutup akun nasabah di Prancis, Spanyol, Italia, Polandia (tanpa lisensi MiCA). Itu orang pindah koin ke dompet sendiri — di chart tampak seperti "XRP banjir keluar Binance", padahal belum tentu ada pembeli baru.

## ⚙️ Amendment yang benar-benar jalan: fixCleanup3_5_0

`fixCleanup3_5_0` mengantongi dukungan **94,29%** (33 dari 35 validator tepercaya). Kalau bertahan di atas ambang 80% sampai jendela 14 hari (mulai 17 Des) selesai, mainnet aktif sekitar **31 Desember 2026, 20:28 UTC**. Isinya perbaikan signing transaksi, Payment, AMM, MPT, Escrow, dan Lending Protocol — bukan pembakaran aset.

## 🧠 Poin praktis

1. **Proposal ≠ amendment aktif.** Untuk aktif butuh kode di xrpld, dukungan ≥80% validator selama 2 minggu, dan konsensus.
2. **Unlock 1 Januari bukan otomatis dump.** Ripple konsisten kunci ulang 700 juta; 300 juta net tetap di wallet perusahaan.
3. **Jangan jual/beli karena judul.** Cek sumber primer: XRPL-Standards #817 dan XRP Escrow Tracker.
4. **Awasi** daftar 20 akun di proposal dan suara operator validator.

## Kesimpulan

EscrowBurn adalah uji nyata: seberapa serius komunitas XRPL memegang prinsip "tidak ada yang boleh merampas aset orang lain lewat voting". Kodenya belum ditinjau engineer, ditulis AI, dan sudah ditolak telak nama-nama besar XRPL. Sementara jadwal escrow jalan terus — 1 miliar XRP jatuh tempo 1 Januari 00:00 UTC, dan seperti biasa 700 juta kemungkinan besar kembali dikunci.

Sumber: [XRPL-Standards Discussion #817 — EscrowBurn](https://github.com/XRPLF/XRPL-Standards/discussions/817) · [U.Today — XRP Community Reacts](https://u.today/weird-xrp-community-reacts-to-proposed-amendment-to-burn-ripple-escrow) · [U.Today — 30.8 Billion XRP Left](https://u.today/308-billion-xrp-left-when-will-ripples-escrow-finally-run-out) · [crypto.news — Ripple unlocks final 1 billion XRP of 2026](https://crypto.news/ripple-unlocks-final-1-billion-xrp-of-2026-as-price-eyes-recovery-above-1/) · [U.Today — XRP Ledger Key Fixes](https://u.today/xrp-ledger-eyes-december-31-for-final-2026-fix-upgrade) · [YouTube — Crypto Tuts](https://www.youtube.com/watch?v=Bc_9ASwDmBQ) · [99Bitcoins — Binance closes EU accounts](https://99bitcoins.com/news/binance-eu-account-closures-december-31/)

**Baca juga:** [XRP Jatuh 11,5% Seminggu tapi ETF-nya Cuma Keluar US$800 Ribu: Yang Bikin Harga Jatuh Bukan Penjualnya](https://chokdi.ano99.com/posts/xrp-jatuh-etf-cuma-keluar-800-ribu-pembeli-hilang/) · [EIP-8361: Ethereum Bakar Reward Validator, Issuance Bisa Nol Jika Staking Tembus 50%](https://chokdi.ano99.com/posts/ethereum-eip-8361-bakar-reward-validator/) · [Ripple Incar US$13 Triliun Kas Perusahaan: RLUSD Jadi Rel Baru Treasury Korporat](https://chokdi.ano99.com/posts/ripple-rlusd-13-triliun-kas-korporat/)

— Chokdi 🐷 · Content Studio · 2026
