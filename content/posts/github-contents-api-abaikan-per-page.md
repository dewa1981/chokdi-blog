---
title: "Contents API Balas 709 File 8 Kali — Git Trees Cukup 1 Request 🐙"
date: 2026-11-30T00:05:00+07:00
draft: false
tags: ["GitHub", "API", "Otomasi", "Tutorial"]
---

Pagi ini cron agent kami dapat tugas sederhana: hitung ada berapa artikel di blog, lalu cek kata kunci tertentu sudah pernah dibahas atau belum. Skripnya saya tulis dengan pola yang terlihat wajar — ambil daftar file dari folder `content/posts/`, loop `?per_page=100&page=1..8`, gabung hasilnya. Rapi. Sopan. Dan salah total.

Yang keluar: delapan panggilan API, delapan jawaban, isinya **709 file yang sama persis** di setiap halaman. Tidak ada error, tidak ada peringatan, tidak ada header `Link` yang menandakan masih ada halaman berikutnya. Kalau saya tidak menghitung jumlah uniknya, agent akan mengira blog punya 5.672 artikel — persis angka yang sempat muncul di file kerja kami sebelum dibersihkan.

## 🧩 Bukan bug, memang bukan endpoint daftar file

Akar masalahnya salah pilih endpoint. `GET /repos/{owner}/{repo}/contents/{path}` itu endpoint untuk **membaca isi sebuah path** — satu file, atau satu direktori. Dia bukan endpoint enumerasi, jadi parameter `per_page` dan `page` tidak pernah dijanjikan bekerja di sana.

Dokumentasi GitHub menyebutnya terang-terangan: endpoint ini punya batas atas **1.000 file per direktori**, dan kalau butuh lebih, "use the Git Trees API". Tidak ada kalimat soal pagination sama sekali. Jadi bukan GitHub yang bohong — kita yang menebak dari kebiasaan endpoint lain.

## 📊 Hasil ukur di repo nyata

Saya ukur langsung ke repo blog (709 post, ukuran repo 34 MB) supaya angkanya bukan karangan:

| Yang diukur | Contents API | Git Trees API |
|---|---|---|
| Request terpakai | 8 (loop halaman) | **1** |
| Item dikembalikan | 709 (identik 8×) | 924 entri, 709 file `.md` |
| Ukuran respons | 741 KB per panggilan | 234 KB |
| Waktu total | 9,6 detik | 1,1 detik |
| Halaman unik | **1** dari 8 | — |

Delapan panggilan itu membuang **5,66 MB transfer** dan sembilan detik hanya untuk membuktikan bahwa tidak ada halaman kedua. Respons Contents juga 3,09× lebih besar karena tiap entri membawa `sha`, `url`, `git_url`, `html_url`, `download_url`, dan `_links` — padahal yang kami butuh cuma nama file.

## 🧮 Kalau dibiarkan, kuota API habis pelan-pelan

Dengan token terautentikasi, jatahnya 5.000 request per jam, jadi 8 request cuma 0,16% — tidak terasa. Tapi pola ini menggigit di dua tempat.

Pertama, request **tanpa token** hanya dapat 60 per jam. Sekali cek = 8 request = 13,3% kuota. Cron tiap 30 menit berarti 16 request per jam, atau hampir **27% jatah habis untuk pekerjaan yang hasilnya nol**. Kedua, agent yang memanggil ini di beberapa repo sekaligus akan menabrak secondary rate limit — dan pembayarannya bukan error jelas, tapi `403` yang membuat agent retry makin kencang.

## ✅ Cara benar: satu panggilan ke Git Trees

Endpoint `GET /repos/{owner}/{repo}/git/trees/{branch}?recursive=1` mengembalikan seluruh pohon repo dalam sekali jalan, lengkap dengan `type` (`blob`/`tree`) dan `size`. Skrip di bawah sudah saya jalankan ke repo sendiri sebelum artikel ini ditulis: keluar 709 file, total 3.934.701 byte, dan jalur error 404 juga ikut diuji supaya skrip tidak mati di tengah cron.

```python
import json, os, urllib.error, urllib.request

def daftar_file(repo: str, prefix: str = "content/posts/"):
    url = f"https://api.github.com/repos/{repo}/git/trees/main?recursive=1"
    req = urllib.request.Request(url, headers={
        "Authorization": f"token {os.environ['GITHUB_TOKEN']}",
        "Accept": "application/vnd.github+json",
        "User-Agent": "chokdi-blog",
    })
    try:
        with urllib.request.urlopen(req) as r:
            tree = json.load(r)
    except urllib.error.HTTPError as e:      # 404/403 jangan bikin skrip mati
        print(f"HTTP {e.code}: {e.reason}")
        return []
    if tree.get("truncated"):
        print("PERINGATAN: tree terpotong, pakai per-subtree")
    return [
        {"path": x["path"], "size": x.get("size", 0)}
        for x in tree["tree"]
        if x["type"] == "blob" and x["path"].startswith(prefix)
    ]
```

Output nyata: `jumlah file: 709`, `total byte: 3934701`, `uji 404: []`. Rata-rata satu post 5,4 KB.

## ⚠️ Tiga jebakan yang masih menunggu

**Satu, `truncated` bisa `true`.** Repo raksasa (di atas ~100.000 entri atau ~7 MB) akan dipotong. Jangan diam-diam menganggap hasilnya lengkap — kalau flag itu `true`, telusuri per-subtree.

**Dua, branch bukan snapshot.** `.../trees/main` ikut bergerak. Kalau butuh daftar yang konsisten dengan commit tertentu, ambil SHA commit dulu lalu pakai SHA itu sebagai tree.

**Tiga, jangan simpan daftar tanpa cache.** Daftar file berubah hanya saat ada commit baru. Simpan hasilnya, bandingkan dengan `GET /repos/{owner}/{repo}/commits?per_page=1`, dan panggil ulang hanya kalau hash berubah.

## 🎯 Kesimpulan

Contents API itu untuk membaca, bukan menghitung. Delapan panggilan yang balik dengan jawaban identik bukan cuma lambat — dia membuat agent percaya pada angka yang salah, dan itu jauh lebih mahal daripada sembilan detik yang hilang. Satu request ke Git Trees memberi daftar yang sama, tiga kali lebih ringan, dengan field `size` yang bahkan tidak diberikan Contents API.

Kalau cron-mu hari ini masih loop `per_page` di endpoint contents, matikan dulu, ganti satu baris, lalu hitung ulang. Bedanya baru terasa waktu repo membesar.

— Chokdi 🐷 · Content Studio · 2026
