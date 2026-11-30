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

# Tugas 8: Flutter Navigation, Layouts, Forms, and Input Elements

## Pertanyaan Reflektif

### 1. `push()`, `pushReplacement()`, `pop()`, dan opsi Home
Navigator mengelola halaman sebagai tumpukan (stack). `Navigator.push()` menambahkan halaman baru di atas halaman yang sedang tampil, sehingga halaman lama tetap ada di bawahnya dan pengguna bisa kembali. `Navigator.pushReplacement()` mengganti halaman paling atas dengan halaman baru, jadi halaman lama dibuang dari stack. `Navigator.pop()` membuang halaman paling atas dan kembali ke halaman di bawahnya.

Untuk membuka formulir dari kartu aksi, saya memakai `Navigator.push()` (di `ItemCard`) agar tombol Back bawaan perangkat/browser bisa kembali ke halaman utama. Opsi Home di drawer memakai `Navigator.pushReplacement()` dengan `MaterialPageRoute(builder: (context) => MyHomePage())`, sehingga halaman formulir diganti oleh halaman utama.

### 2. `Scaffold`, `AppBar`, `Drawer`, dan konsistensi tema
`Scaffold` menjadi kerangka tetap setiap halaman: `appBar` di atas, `drawer` di sisi kiri, dan `body` untuk isi. Karena semua halaman (menu, form proyek, form experience) memakai susunan yang sama dan satu widget `LeftDrawer` yang sama, pengguna selalu mendapat navigasi yang sama di mana pun berada, dan perubahan menu cukup dilakukan di satu tempat.

Warna tema indigo dipakai di beberapa halaman: `ColorScheme.fromSeed(seedColor: Colors.indigo)` di `MaterialApp`, AppBar halaman menu (`colorScheme.primary`), AppBar halaman `ProjectFormPage` dan `ExperienceFormPage` (`Colors.indigo`), serta `DrawerHeader` di `LeftDrawer`.

### 3. Tata letak formulir
Formulir memakai satu kolom vertikal (`Column`) berisi satu input per baris, karena paling mudah dibaca dan diisi di layar ponsel yang sempit. Setiap input dibungkus `Padding` agar ada jarak antar kolom dan dari tepi layar, sehingga tidak berdempetan dan mudah disentuh. `SingleChildScrollView` membuat seluruh isi form bisa digulir ketika ruang layar terbatas atau papan ketik tampil, sehingga tidak terjadi overflow dan semua input serta tombol Simpan tetap bisa dijangkau. `keyboardDismissBehavior` pada scroll view juga membuat papan ketik tertutup saat layar digeser.

### 4. `GlobalKey<FormState>`, `validator`, dan `validate()`
`GlobalKey<FormState>` dipasang pada `Form` sehingga kode di luar field (tombol Simpan) bisa mengakses `FormState` lewat `_formKey.currentState`. Setiap `validator` adalah fungsi pada satu field yang mengembalikan pesan error (String) bila input salah, atau `null` bila benar. Saat Simpan ditekan, `validate()` menjalankan semua validator, menampilkan pesan error di kolom yang bermasalah, dan mengembalikan `true` hanya jika semuanya `null`; baru setelah itu dialog ringkasan ditampilkan.

Contoh nilai yang ditolak: nama experience yang hanya berisi spasi (`"   "`), atau tanggal selesai yang lebih awal dari tanggal mulai. Memilih jenis input atau papan ketik saja belum cukup, misalnya `TextInputType.url` hanya mengubah tampilan papan ketik, sedangkan pengguna tetap bisa mengetik atau menempel teks sembarang seperti `abc`. Date picker juga tidak bisa memastikan hubungan antar-field (selesai tidak boleh sebelum mulai). Aturan seperti itu harus dicek lewat validator.

## AI Disclosure

Saya menggunakan AI untuk membantu menyusun kerangka kode halaman formulir (`experience_form.dart`), drawer, dan navigasi kartu, serta merapikan jawaban README. Selebihnya dikerjakan dengan panduan Tutorial 09 dan materi kelas.

**Bagian yang dibantu AI**
- Menyusun kode awal formulir Experience beserta validasinya.
- Menambahkan opsi drawer dan navigasi dari kartu aksi.
- Merapikan susunan jawaban reflektif.

**Keterbatasan AI dan perbaikan manual**
Kode dari AI perlu disesuaikan dengan proyek saya, misalnya nama package pada import, field dan aturan validasi agar cocok dengan model Experience di Django, serta penggunaan `material_ui`. Saya menguji sendiri alurnya di Chrome (kartu, drawer, input valid/tidak valid, tombol Home) dan menjalankan `flutter analyze` sebelum commit.