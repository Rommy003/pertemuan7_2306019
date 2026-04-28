# Pertemuan 7 - CRUD App Product

Repository ini berisi hasil praktikum Modul 7 mata kuliah Mobile Programming. Fokus utama dari modul ini adalah mengimplementasikan operasi **CRUD** (Create, Read, Update, Delete) sederhana menggunakan framework Flutter.

## Tujuan Pembelajaran
* [cite_start]Memahami konsep dasar CRUD dalam aplikasi mobile[cite: 4].
* [cite_start]Membuat antarmuka (UI) sederhana menggunakan Flutter[cite: 5].
* [cite_start]Mengelola data dalam bentuk daftar (List)[cite: 6].
* [cite_start]Mengimplementasikan operasi CRUD dan state management sederhana menggunakan `setState`[cite: 7, 8].

## Fitur Utama
* [cite_start]**Read**: Menampilkan daftar produk menggunakan widget `ListView.builder`[cite: 18, 109].
* [cite_start]**Create**: Menambahkan produk baru melalui dialog formulir (`showDialog` & `AlertDialog`)[cite: 53, 67].
* [cite_start]**Update**: Mengubah data produk yang sudah ada dengan menekan tombol edit pada daftar[cite: 110, 126].
* **Delete**: Menghapus data produk dari daftar.

## Konsep yang Digunakan
1. [cite_start]**StatefulWidget**: Digunakan karena aplikasi memiliki data (state) yang dapat berubah secara dinamis selama aplikasi berjalan[cite: 13, 14].
2. [cite_start]**setState**: Fungsi untuk memberitahu framework bahwa ada perubahan pada state, sehingga tampilan UI diperbarui secara otomatis[cite: 15, 17].
3. [cite_start]**Model Data**: Menggunakan class `Product` untuk mendefinisikan atribut nama dan harga[cite: 38, 43].
4. [cite_start]**TextEditingController**: Digunakan untuk mengontrol dan mengambil input teks dari user pada form[cite: 62, 63].

## Cara Menjalankan Proyek
1. Pastikan Flutter SDK sudah terinstal.
2. Clone repository ini.
3. Jalankan perintah `flutter pub get` di terminal.
4. Jalankan aplikasi dengan `flutter run`.
