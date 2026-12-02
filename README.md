# BlueBite

Aplikasi pemesanan makanan satu restoran berbasis Flutter untuk Android. Proyek UAS Mobile Programming, Kelompok 4, Program Studi Sistem Informasi, Universitas Tarumanagara.

## Fitur

**Pembeli**
- Lihat menu, pencarian, dan filter
- Pilihan level pedas dan jumlah porsi
- Keranjang (item identik digabung, checkout dinonaktifkan jika kosong)
- Pembayaran simulasi: Tunai, QRIS, Transfer Bank
- Riwayat pesanan beserta rincian nota

**Admin**
- Login demo lewat menu Info
- Tambah, ubah, dan hapus menu serta stok
- Kelola status pesanan (Processing, Ready, Completed, Cancelled)
- Lihat daftar transaksi

## Teknologi

- Flutter 3.35.7 (Dart 3.9.2)
- Hive dan hive_flutter untuk penyimpanan lokal
- Platform target: Android

## Cara Menjalankan

1. Clone repository ini, lalu buka foldernya di Android Studio.
2. Pastikan plugin Flutter dan Dart aktif, lalu cek instalasi dengan `flutter doctor`.
3. Jalankan:
   ```bash
   flutter pub get
   flutter run
   ```
4. Untuk pengujian: `flutter analyze` dan `flutter test`.

## Akun Admin (demo lokal)

| Username | Password   |
| -------- | ---------- |
| admin    | admin123   |

## Struktur Proyek

| Path                    | Keterangan                                                      |
| ----------------------- | --------------------------------------------------------------- |
| lib/main.dart           | Inisialisasi Hive, tema, halaman pembeli, keranjang, riwayat    |
| lib/admin_page.dart     | Login, dashboard, kelola menu, stok, pesanan, dan transaksi     |
| test/bluebite_test.dart | Pengujian alur pembeli, admin, stok, dan penyimpanan            |
| PANDUAN.md              | Panduan lengkap, alur demo, dan hasil pemeriksaan               |

## Anggota Kelompok 4

1. Sanjiro 825240074
2. Mickael 825240073
3. Khenji 825240083

## Catatan

Semua pembayaran hanya simulasi. Data menu dan riwayat tersimpan lokal di perangkat.
