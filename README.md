# Latihan Soal UAS – PGSD Semester 5 (Versi Contoh)

Website simulasi latihan soal pilihan ganda untuk persiapan UAS, lengkap dengan pembahasan per nomor. Bisa dibuka dari HP maupun komputer, dan bisa dipasang seperti aplikasi (PWA) sehingga tetap jalan saat offline.

> **Ini versi contoh.** Hanya berisi **20 Soal Lama** per mata kuliah. **Soal Baru** tampil dengan tanda 🔒 dan tidak bisa dibuka di versi ini.

## Mata kuliah

| Kode | Mata kuliah |
|---|---|
| FSIK4102 | Komunikasi Personal Bermedia |
| FSIK4107 | Psikologi Komunikasi |
| SPGK4411 | Pembelajaran Tematik Terintegrasi di SD |
| SPGK4410 | Strategi Pembelajaran Kontemporer di SD |
| SPGK4202 | Konsep Dasar IPA di SD |
| SPGK4103 | Geometri & Pengukuran Dasar di SD |

## Fitur

- **Mode latihan:** pembahasan langsung muncul setelah menjawab.
- **Mode ujian:** ada timer (30–120 menit) dan nilai ditampilkan di akhir.
- Filter per modul, jumlah soal, dan urutan (acak atau per modul).
- **Koleksi saya:** ulangi soal yang pernah salah, soal yang ditandai ragu, dan soal bercatatan.
- Progres tersimpan otomatis di browser, dengan fitur cadangan dan pemulihan progres.
- Pilihan tema (otomatis, terang, gelap, kertas), ukuran teks, dan warna aksen.
- Bisa dipasang ke layar utama dan dipakai offline.

## Cara membuka soal

1. Buka website, lalu pilih mata kuliah.
2. Masukkan **kata sandi mata kuliah** tersebut. Setiap mata kuliah punya sandi sendiri.
3. Centang **"Ingat di perangkat ini"** supaya tidak perlu mengetik sandi lagi di perangkat yang sama.

Sandi dibagikan secara terpisah oleh pengelola, dan tidak ditulis di sini. Huruf besar/kecil, spasi, dan tanda strip pada sandi tidak berpengaruh.

## Memasang sebagai aplikasi

- **Android (Chrome):** menu ⋮ → *Tambahkan ke layar utama* / *Instal aplikasi*.
- **iPhone (Safari):** tombol Bagikan → *Tambah ke Layar Utama*.

## Deploy ke GitHub Pages

1. Upload semua file di folder ini ke repo GitHub.
2. Buka **Settings → Pages**, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`.
3. Tunggu beberapa menit, lalu buka URL yang ditampilkan.

Struktur file:

```
index.html              Aplikasi (soal dalam bentuk terenkripsi)
sw.js                   Service worker untuk mode offline
manifest.webmanifest    Pengaturan PWA
icon-192.png            Ikon aplikasi
icon-512.png            Ikon aplikasi
apple-touch-icon.png    Ikon untuk iPhone
```

Setelah memperbarui `index.html`, naikkan nama cache di `sw.js` (misalnya `kuis-uas-contoh-v2`) agar perangkat yang sudah pernah membuka situs mengambil versi terbaru.

## Keamanan singkat

GitHub Pages adalah hosting statis, jadi tidak ada login server. Sebagai gantinya, soal tiap mata kuliah **dienkripsi** (AES-256-GCM, kunci diturunkan dari sandi dengan PBKDF2, 600.000 iterasi) dan hanya didekripsi di browser setelah sandi benar. Soal Baru dan soal Lama di luar 20 nomor contoh **tidak ada** di dalam file ini sama sekali.

Catatan:

- Sandi pendek lebih mudah ditebak. Untuk versi lengkap, gunakan sandi yang lebih panjang dan acak.
- Jangan commit versi lengkap yang tidak terenkripsi ke repo ini. Riwayat commit Git tetap bisa dibaca, bahkan setelah file dihapus.
- Progres belajar disimpan di `localStorage` browser masing-masing perangkat, tidak dikirim ke server mana pun.

## Catatan

Ini sarana belajar mandiri dan **bukan situs resmi Universitas Terbuka**. Beberapa soal bertanda peringatan karena soal asli ambigu atau kuncinya perlu dicek ulang. Cocokkan dengan kunci dari dosen atau modul resmi.
