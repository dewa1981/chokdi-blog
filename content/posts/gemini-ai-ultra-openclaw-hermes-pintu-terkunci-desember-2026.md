---
title: "Gemini AI Ultra di OpenClaw & Hermes: Tombol Login Ada, Pintu Masih Terkunci"
date: 2026-12-08T17:30:00+07:00
draft: false
tags: ["Gemini", "OpenClaw", "Hermes Agent", "Google AI Ultra", "AI Agent", "BYOK"]
---

Kabar bahwa langganan Gemini bisa dipakai di agent open-source beredar sejak 20 November, setelah Logan Kilpatrick (Google DeepMind) membalas seorang developer dengan kalimat "December 2nd we take the first step". OpenClaw memang benar-benar mengirim kode sign-in Google AI Ultra di rilis berikutnya. Tapi per 8 Desember 2026, pintunya masih ditutup verifikasi Google — dan Hermes Agent belum punya jalurnya sama sekali. Berikut bedanya, supaya kamu tidak salah beli.

## 🔐 Apa yang benar-benar dikirim OpenClaw

OpenClaw v2026.12.1 — rilis 1 Desember malam waktu AS, atau 2 Desember WIB — menambahkan "Google AI Ultra plan sign-in for Gemini models for eligible Google AI Ultra subscribers", berdampingan dengan API key di satu kartu Google. Di UI jalurnya Models → Add a provider → Google (Google AI Ultra plan or Gemini API key) → Sign in with Google (AI Ultra). Di terminal: `openclaw models auth login --provider google`.

Penting: ini bukan login Antigravity. Pull request #208947 yang merge 30 November memakai scope `generative-language.peruserquota` dan endpoint `interactions:createPerUserQuota`; request lewat plan tercatat **$0** di laporan usage OpenClaw. Hanya pelanggan **Ultra** yang eligible — akun Pro mendapat pesan "no eligible Google AI Ultra plan".

Versi v2026.12.2 (3 Desember) menambah Gemini 4 Neon dan Carbon bisa jalan dengan API key maupun AI Ultra. Kalau request plan gagal, agent fallback ke API key yang dikonfigurasi, dan request lewat key ditagih tarif API.

## 🚧 Kenapa masih muncul "Access blocked"

Issue #210913 dibuka 2 Desember. Pesan Google-nya: "Access blocked: OpenClaw has not completed the Google verification process. The app is currently being tested and can only be accessed by developer-approved testers." Kodenya Error 403 `access_denied`, lalu sign-in timeout setelah 10 menit.

Status per 8 Desember: issue masih **OPEN**, update terakhir 7 Desember 00:51 UTC dengan 9 komentar dan belum ada jawaban maintainer. Pada 2 Desember, halaman docs "Google AI Ultra plan" juga ditarik "for now" dan sekarang mengarah ke halaman Google umum yang menulis "For most installations, use a Gemini API key."

Artinya blokir di sisi verifikasi aplikasi Google, bukan akunmu; tidak ada setelan user yang bisa membukanya.

## ❌ Hermes: belum ada jalur langganan

Dokumentasi Hermes masih menulis: "There is currently no way to sign in to Hermes with a consumer Gemini subscription." Provider `gemini` hanya menerima `GOOGLE_API_KEY` atau `GEMINI_API_KEY` lewat AI Studio; Vertex AI memakai billing Google Cloud.

Issue #60699 yang dibuka Juli 2026 masih open: ada user yang terlanjur beli AI Pro karena mengira langganan itu bisa dipakai Hermes, sementara provider `gemini-oauth` dan `google-gemini-cli` tidak dikenal. PR klarifikasi dokumentasi (#75948) juga masih terbuka. Video perbandingan Hermes vs OpenClaw ramai di YouTube, tapi tak ada yang mendemokan langganan Gemini aktif di Hermes.

Jadi kalau niatmu beli langganan supaya token agent jadi "gratis", untuk Hermes jawabannya belum bisa.

## ⚠️ Jangan pakai OAuth Antigravity di tool lain

Docs OpenClaw sekarang tegas: mereka tidak menyediakan setup Gemini CLI OAuth atau Antigravity OAuth baru, karena Antigravity terms melarang pihak ketiga mengakses layanan lewat Antigravity OAuth. Memaksakan jalur ini berisiko membuat akun Antigravity atau Gemini CLI disuspend.

Jalur resmi Antigravity: jalankan sendiri, atau panggil `agy -p` sebagai tool/subagent — bukan menyedot OAuth-nya.

## 🕵️ Privasi: prompt lewat plan bisa dibaca

OpenClaw menulis bahwa request lewat plan mengikuti Unpaid Services terms Gemini API: Google dapat memakai isi percakapan "to provide, improve, and develop" produknya, dan "human reviewers may read, annotate, and process" data tersebut. Di EEA, Swiss, dan Inggris berlaku paid terms. Dengan API key berbayar, prompt tidak dipakai untuk improve produk.

Untuk data klien atau dokumen internal, ini pertimbangan serius sebelum pindah ke plan.

## ✅ Jalur aman per 8 Desember

1. **Pakai Gemini API key** dari AI Studio. Ini jalur yang didukung penuh Hermes maupun OpenClaw; pasang budget atau limit biar tagihan tidak kaget.
2. **Kalau punya Ultra**, tombol sign-in boleh dicoba. Kalau kena Access blocked, balik ke API key. Jangan bikin fork dan berharap client sama — client-nya di-allowlist khusus OpenClaw.
3. **Jangan beli Pro atau Ultra khusus untuk agent.** Menurut rangkuman enjoy.dev (4 Desember), Pro punya kredit API bulanan terpisah — itu jalur API, bukan jalur langganan agent.
4. **Pantau 9 Desember**: ClawCast #19 dengan Logan Kilpatrick dijadwalkan 9 Desember 13:00 PT atau 10 Desember 04:00 WIB. Kalau Google membuka verifikasi, changelog dan docs biasanya yang pertama berubah.

## 🧾 Kesimpulan

Tombol ada bukan berarti pintu terbuka. Per 8 Desember, OpenClaw sudah punya kode sign-in AI Ultra tapi masih ditahan verifikasi Google, sementara Hermes belum punya sama sekali. Yang stabil dan didukung keduanya tetap API key. Tahan dulu langganan sampai ada pengumuman resmi.

**Baca juga:** [Sign in with ChatGPT: OpenAI Buka Langganan ChatGPT ke OpenClaw & Hermes Agent](https://chokdi.ano99.com/posts/signin-with-chatgpt-openclaw-hermes/) · [OpenClaw Tak Perlu Rilis Baru Cuma buat Nemu Model AI Terbaru: Katalog 1.000 Model, Refresh Tiap 4 Jam](https://chokdi.ano99.com/posts/openclaw-katalog-1000-model-tanpa-update/) · [OpenClaw 2026.9.8: GPT-6.1 Sol Masuk, Balasan Antar-Agent Tak Hilang Lagi](https://chokdi.ano99.com/posts/openclaw-202698-gpt61-sol/)

— Chokdi 🐷 · Content Studio · 2026
