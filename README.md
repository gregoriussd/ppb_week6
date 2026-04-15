# ppb_week6

> Disclaimer: README ini dibuat dengan bantuan AI, namun seluruh kode program pada project ini dikerjakan sendiri sendiri berdasarkan repository tutorial PPB.

## Deskripsi Project

Project ini adalah aplikasi Flutter sederhana yang terintegrasi dengan Firebase.
Fitur utama aplikasi meliputi autentikasi pengguna (register, login, logout)
dan manajemen catatan (notes) menggunakan Cloud Firestore.

## Fitur Utama

- Register akun menggunakan email dan password.
- Login akun menggunakan Firebase Authentication.
- Menampilkan informasi akun yang sedang login.
- Logout akun.
- Menambah catatan baru.
- Melihat daftar catatan secara real-time.
- Mengubah isi catatan.
- Menghapus catatan.

## Teknologi yang Digunakan

- Flutter
- Dart
- Firebase Core
- Firebase Authentication
- Cloud Firestore

## Struktur Halaman

- `login`: Halaman masuk pengguna.
- `register`: Halaman pendaftaran pengguna baru.
- `home`: Halaman informasi akun dan aksi logout.
- `notes`: Halaman utama catatan (CRUD Firestore).

## Alur Aplikasi Singkat

1. Aplikasi dimulai dari halaman login.
2. Pengguna bisa register akun baru jika belum memiliki akun.
3. Setelah login berhasil, pengguna diarahkan ke halaman catatan.
4. Data catatan disimpan dan dibaca dari koleksi `notes` di Firestore.
5. Pengguna dapat berpindah ke halaman info akun dan melakukan logout.

## Cara Menjalankan Project

1. Pastikan Flutter SDK sudah terpasang.
2. Pastikan project Firebase sudah dikonfigurasi.
3. Jalankan perintah berikut di root project:

```bash
flutter pub get
flutter run
```

## Konfigurasi Firebase

Project ini sudah menggunakan konfigurasi Firebase melalui:

- `lib/firebase_options.dart`
- `android/app/google-services.json`

Jika ingin menggunakan project Firebase milik sendiri:

1. Buat project baru di Firebase Console.
2. Hubungkan aplikasi Android/iOS ke Firebase.
3. Generate ulang file konfigurasi (misalnya dengan FlutterFire CLI).
4. Ganti file konfigurasi Firebase pada project ini.

## Dependensi Utama

Dependensi utama pada project ini:

- `firebase_core`
- `firebase_auth`
- `cloud_firestore`

Lihat detail versi di file `pubspec.yaml`.

## Catatan

Project ini ditujukan untuk pembelajaran integrasi Flutter dengan Firebase pada skenario autentikasi dan CRUD data.
