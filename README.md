# myportofolio_mobile

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Learn Flutter](https://docs.flutter.dev/get-started/learn-flutter)
- [Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Flutter learning resources](https://docs.flutter.dev/reference/learning-resources)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.

# Tugas 7: Basic Flutter

## Pertanyaan Reflektif

### 1. Widget tree dan hubungan parent-child
Widget tree adalah susunan widget yang bersarang seperti pohon, dengan root dari `runApp()` (`MyApp`). Parent membungkus child lewat properti `child`/`children`, lalu memberi batasan ukuran dan posisi, sedangkan child menentukan ukurannya sendiri dalam batasan itu. Contoh: `Scaffold` -> `SingleChildScrollView` -> `Padding` -> `Column` -> `Row` (3 `InfoCard`) dan `GridView` (5 `ItemCard`).

### 2. Widget yang digunakan
- `MaterialApp`: root aplikasi (tema, navigasi, halaman awal).
- `Scaffold`: kerangka halaman (AppBar, body, tempat SnackBar).
- `AppBar`: bar judul di atas.
- `SingleChildScrollView`: agar halaman bisa digulir dan tidak overflow.
- `Padding`: jarak di sekeliling child.
- `Column` / `Row`: susunan vertikal / horizontal.
- `GridView.count`: kisi 3 kolom untuk kartu tombol.
- `Card`, `Container`: kartu dan kotak pengatur ukuran/padding (`InfoCard`).
- `SizedBox`: jarak tetap antar widget.
- `Text`, `Icon`: teks dan ikon.
- `Center`: menempatkan child di tengah.
- `Material`, `InkWell`: latar berwarna dan area sentuh dengan efek ripple (`ItemCard`).
- `SnackBar` (via `ScaffoldMessenger`): notifikasi saat tombol ditekan.
- Widget buatan sendiri: `MyApp`, `MyHomePage`, `InfoCard`, `ItemCard`.

### 3. Fungsi `MaterialApp`
`MaterialApp` menyiapkan fondasi aplikasi Material Design: tema global (`ThemeData`), navigasi, lokalisasi, judul, dan halaman awal (`home`). Widget Material lain (`Scaffold`, `AppBar`, `SnackBar`) bergantung padanya, jadi ia dipasang sebagai root agar tema dan navigasi tersedia untuk seluruh aplikasi.

### 4. `StatelessWidget` vs `StatefulWidget`
`StatelessWidget` tidak menyimpan state yang berubah, tampilannya hanya bergantung pada parameter. `StatefulWidget` punya objek `State` yang menyimpan data berubah, dan `setState()` membangun ulang tampilan. Pakai Stateless untuk tampilan statis (`MyHomePage`, `InfoCard`, `ItemCard`), pakai Stateful bila tampilan berubah karena interaksi (counter, isian formulir, checkbox).

### 5. `BuildContext`
`BuildContext` menyatakan posisi sebuah widget di widget tree. Lewat context, widget bisa mengambil data dari leluhurnya. Di method `build(BuildContext context)` proyek ini dipakai pada `Theme.of(context)` (warna AppBar), `MediaQuery.of(context)` (lebar `InfoCard`), dan `ScaffoldMessenger.of(context)` (SnackBar).

### 6. Hot reload vs hot restart
Hot reload memasukkan kode baru ke Dart VM yang berjalan dan membangun ulang widget tree tanpa menghapus state. Hot restart menjalankan ulang `main()` dari awal sehingga state ter-reset, tetapi lebih cepat daripada menjalankan ulang aplikasi. Hot reload tidak cukup saat mengubah nilai awal variabel global/static, `main()`, `initState()`, atau tipe widget (Stateless menjadi Stateful). Full restart diperlukan saat mengubah `pubspec.yaml`, plugin, atau kode native.

## AI Disclosure

Dalam tugas ini, saya menggunakan AI untuk membantu menyusun kode awal (`main.dart` dan `menu.dart`), menyelesaikan peringatan `flutter analyze`, dan merapikan jawaban pertanyaan reflektif. Selebihnya dikerjakan mandiri dengan panduan Tutorial 08 dan materi kelas.

**Bagian yang dibantu AI**
- Menyusun kerangka kode halaman menu (`InfoCard`, `ItemCard`, model `ItemHomepage`).
- Menjelaskan dan memperbaiki peringatan deprecated pada `flutter analyze`.
- Merapikan susunan jawaban README.

**Keterbatasan AI dan perbaikan manual**
Kode dari AI tidak langsung sesuai kondisi proyek saya, sehingga perlu penyesuaian manual: mengganti identitas (NPM, nama, kelas), memilih warna tombol yang kontras, menyesuaikan nama package pada import, dan mengganti `package:flutter/material.dart` dengan `package:material_ui/material_ui.dart` karena versi Flutter saya menandainya deprecated. Saya juga memeriksa sendiri hasilnya lewat `flutter run` dan `flutter analyze`.