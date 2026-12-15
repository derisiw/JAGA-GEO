# JAGA GEO

**Penjagaan dan Pengawasan Aset Geospasial**  
Prototipe pengelolaan inventaris, peminjaman, identifikasi RFID, pengembalian, dan pemeliharaan peralatan survei dan pemetaan.

## Menjalankan secara lokal

Buka `index.html` menggunakan browser. Untuk pengujian kamera Face Recognition (simulasi), jalankan melalui HTTPS atau localhost agar izin kamera browser dapat digunakan.

## Publikasi melalui GitHub Pages

1. Buat repository GitHub baru bernama `jaga-geo`.
2. Pilih repository **Public** (atau sesuai kebutuhan) dan buat repository kosong.
3. Unggah seluruh isi folder ini: `index.html`, `README.md`, dan folder `assets`.
4. Buka **Settings → Pages**.
5. Pada **Build and deployment**, pilih **Deploy from a branch**.
6. Pilih branch `main` dan folder `/ (root)`, lalu tekan **Save**.
7. Tunggu proses deployment selesai. GitHub akan menampilkan alamat website pada halaman Pages.

## Menu utama

- Dashboard
- Data Inventaris
- Data Pegawai
- Face Recognition (simulasi verifikasi; belum ada pencocokan biometrik nyata)
- Peminjaman & Persetujuan
- Smart Tracking RFID (simulasi; belum terhubung RFID reader fisik)
- Pengembalian
- Maintenance & Kalibrasi
- Laporan & Analisis AI (insight berbasis aturan sederhana, bukan model AI prediktif)

## Catatan teknis

- Prototipe menggunakan HTML, CSS, dan JavaScript tanpa backend.
- Data contoh disimpan di `localStorage` browser. Data tidak tersinkronisasi antarpengguna atau perangkat.
- Face Recognition, RFID, dan analisis AI masih berupa simulasi/aturan sederhana.
- Sistem ini merupakan prototipe akademik dan bukan aplikasi resmi atau sistem terintegrasi ATR/BPN.
