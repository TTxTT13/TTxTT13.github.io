# Brew Journal: versi aplikasi Android (PWA)

Isi folder:

- `index.html`: aplikasinya
- `manifest.webmanifest`: nama, warna, dan ikon aplikasi
- `sw.js`: membuat aplikasi tetap jalan tanpa internet
- `icons/`: ikon aplikasi

Aplikasi ini perlu dibuka dari alamat **https**. Kalau file `index.html` dibuka langsung dari folder di HP, aplikasinya tidak bisa diinstal. Karena itu, upload dulu ke hosting gratis.

## 1. Upload ke GitHub Pages (gratis, permanen)

1. Buat akun di github.com (atau login).
2. Klik **New repository**, beri nama misalnya `brew-journal`, pilih **Public**, lalu **Create repository**.
3. Klik tautan **uploading an existing file**, seret semua isi folder ini (termasuk folder `icons`) ke halaman itu, lalu klik **Commit changes**. Paling mudah dilakukan dari Chrome di laptop.
4. Buka **Settings → Pages**. Di bagian *Branch*, pilih `main` dan `/ (root)`, lalu **Save**.
5. Tunggu 1–2 menit. Alamat aplikasimu: `https://USERNAME.github.io/brew-journal/`

Kode aplikasinya jadi bisa dilihat publik, tapi data kopimu tidak ikut, karena data hanya tersimpan di HP.

Cara lain: Netlify Drop (app.netlify.com/drop). Cukup seret folder ini ke halamannya. Login supaya situsnya tidak hilang.

## 2. Pasang di Android

1. Buka alamat tadi di **Chrome**.
2. Ketuk tombol **Install app** di bagian atas aplikasi, atau menu ⋮ → **Install app** / **Add to Home screen**.
3. Ikon biji kopi akan muncul di layar utama. Aplikasinya terbuka layar penuh dan tetap jalan tanpa internet.

## 3. Pindahkan data dari versi Claude

1. Di versi Claude, buka tab **History**, ketuk **Backup**, lalu simpan file `.json`-nya.
2. Kirim file itu ke HP (misalnya lewat Google Drive atau WhatsApp ke diri sendiri).
3. Di aplikasi PWA, buka tab **History**, ketuk **Restore**, pilih file tadi, lalu ketuk **Merge**.

Foto kantong tidak ikut pindah karena tersimpan di Claude. Unggah ulang fotonya di PWA kalau perlu.

## Bedanya dengan versi Claude

| | Versi Claude | Versi PWA |
|---|---|---|
| Tempat data | Akun Claude, sinkron HP–laptop | Hanya di HP ini |
| Tanpa internet | Tidak bisa | Bisa |
| Ask Claude | Ada | Tidak ada |
| Scan label kantong | Ada | Tidak ada |
| Rekap mingguan | Ada (tugas terjadwal tiap Minggu) | Tidak ada |
| Teknik bawaan, skala resep, cupping, kalkulator air, kalender | Ada | Ada |
| Backup | File atau salin teks | Langsung jadi file |
| Share card | Simpan gambar | Bisa langsung dibagikan ke WhatsApp/Instagram |
| Foto kantong | Disimpan di Claude | Disimpan di HP, ikut masuk file backup |

## Menjaga data

- Data ikut terhapus kalau aplikasinya di-uninstall atau data situs di Chrome dihapus. **Buat Backup rutin**, misalnya sebulan sekali, dan simpan filenya di Google Drive.
- Kalau mau ganti HP: Backup di HP lama, lalu Restore di HP baru.

## Memperbarui aplikasi

1. Ganti `index.html` dengan versi baru di GitHub.
2. Buka `sw.js` dan naikkan angka versinya (misalnya `brew-journal-v6` menjadi `brew-journal-v7`) setiap kali update, lalu commit.
3. Buka aplikasinya dua kali. Versi baru akan aktif, dan data tetap aman.

## Mau file APK?

1. Buka **pwabuilder.com** dan masukkan alamat aplikasimu.
2. Pilih **Package for stores → Android**, lalu unduh paketnya.
3. Di dalamnya biasanya ada file APK untuk dicoba. Instal di HP (izinkan "instal dari sumber tidak dikenal").

Untuk pemakaian pribadi, cara nomor 2 (Install app dari Chrome) sudah cukup dan lebih mudah diperbarui.
