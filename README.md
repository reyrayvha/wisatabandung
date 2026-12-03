# Wisata Bandung

Aplikasi Flutter sederhana untuk menampilkan informasi destinasi wisata di Bandung. Halaman saat ini menampilkan detail Farm House Lembang beserta foto, jam operasional, harga tiket, deskripsi, dan galeri gambar.

## Fitur

- Informasi singkat Farm House Lembang.
- Jam buka dan harga tiket.
- Deskripsi tempat wisata.
- Galeri foto horizontal menggunakan aset lokal.

## Teknologi

- Flutter dan Dart.
- `material_ui` untuk komponen antarmuka.

## Menjalankan aplikasi

Pastikan Flutter SDK sudah terpasang dan perangkat atau emulator tersedia, lalu jalankan dari root proyek:

```bash
flutter pub get
flutter run
```

Untuk melihat perangkat yang tersedia:

```bash
flutter devices
```

## Menjalankan pengujian

```bash
flutter test
```

## Struktur utama

```text
lib/
  main.dart
  detail_screen.dart
  images/
```

Informasi tempat wisata saat ini ditulis langsung di `lib/detail_screen.dart`, sedangkan gambar disimpan di `lib/images/`.

## Lisensi

Repo ini belum menyertakan file lisensi. Hak penggunaan dan distribusi kode belum ditentukan.
