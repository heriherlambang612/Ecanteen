## E-Canteen — Flutter + Firebase Cloud Firestore

## Fitur Utama

- Menampilkan daftar menu dari Firestore (menus)
- Real-time update menggunakan StreamBuilder
- Pemesanan makanan yang otomatis tersimpan di Firestore (orders)
- Format harga Rupiah otomatis
- Tampilan simple & responsive

## Teknologi yang Digunakan

- Flutter (Dart)
- Firebase Cloud Firestore
- Firebase Core
- Intl (format Rupiah)

## Instalasi & Setup

1. Clone atau Buat Project

- Jika membuat project baru:
- flutter create ecanteen
- cd ecanteen

2. Install Dependency

- flutter pub add firebase_core cloud_firestore intl

3. Login Firebase CLI

- firebase login

4. Konfigurasi Firebase (Direkomendasikan)

- flutterfire configure
- Pilih project Firebase bernama ecanteen
- Setelah selesai, file firebase_options.dart akan dibuat otomatis.

## Setup Firebase Console

1. Buat Project Firebase

- Masuk ke https://console.firebase.google.com
- Buat project bernama ecanteen

2. Tambah Aplikasi Android

- Isi Android package name:
- com.example.ecanteen
- Download google-services.json
- Letakkan pada folder:
- android/app/google-services.json

3. Firestore Setup

- Buat database:
- Mode: Test Mode
- Lokasi: asia-southeast2 (Singapore)

4. Seed Data (menus)

- Buat collection:
- menus
- Tambah minimal 3 menu:

## Troubleshooting

1. Error: PERMISSION DENIED

- Ubah Firestore Rules menjadi:
- allow read, write: if true;

2. Data tidak muncul

- Pastikan collection bernama menus, bukan menu
- Cek ejaan field: name, price, isAvailable

3. Aplikasi tidak terhubung ke Firebase

- Pastikan google-services.json berada di android/app
- Pastikan package name cocok: com.example.ecanteen
