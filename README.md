# Kuis/Tugas Pertemuan 4 - Struktur Kontrol Percabangan

## 👤 Identitas Mahasiswa
- Nama  : Hasriani
- NIM   : IK2411040
- Kelas : (S1.Informatika)
- Mata Kuliah : Pemrograman Basis Data

---

## 📌 Deskripsi Tugas
Tugas ini bertujuan untuk mengimplementasikan struktur kontrol percabangan dalam SQL menggunakan IF-THEN-ELSE dan CASE.

Dalam tugas ini terdapat beberapa latihan dan satu kuis yang berkaitan dengan logika percabangan, seperti pengecekan status stok, pengelompokan data, perhitungan diskon, dan penentuan predikat mahasiswa.

---

## 🗂️ Struktur Repository
Repository ini terdiri dari:

- **kode_sql/**
  - Berisi file `kuis_pertemuan4.sql` yang memuat seluruh kode SQL.
- **laporan/**
  - Berisi file laporan analisis dalam format PDF.
- **README.md**
  - Berisi penjelasan tugas dan cara menjalankan program.

---

## ⚙️ Cara Menjalankan Program
1. Jalankan XAMPP dan aktifkan MySQL.
2. Buka phpMyAdmin.
3. Import atau jalankan file SQL:
4. # Kuis/Tugas Pertemuan 4 - Struktur Kontrol Percabangan

## 👤 Identitas Mahasiswa
- Nama  : Hasriani
- NIM   : IK2411040
- Kelas : (S1 Informatika)
- Mata Kuliah : Pemrograman Basis Data

---

## 📌 Deskripsi Tugas
Tugas ini bertujuan untuk mengimplementasikan struktur kontrol percabangan dalam SQL menggunakan IF-THEN-ELSE dan CASE.

Dalam tugas ini terdapat beberapa latihan dan satu kuis yang berkaitan dengan logika percabangan, seperti pengecekan status stok, pengelompokan data, perhitungan diskon, dan penentuan predikat mahasiswa.

---

## 🗂️ Struktur Repository
Repository ini terdiri dari:

- **kode_sql/**
  - Berisi file `kuis_pertemuan4.sql` yang memuat seluruh kode SQL.
- **laporan/**
  - Berisi file laporan analisis dalam format PDF.
- **README.md**
  - Berisi penjelasan tugas dan cara menjalankan program.

---

## ⚙️ Cara Menjalankan Program
1. Jalankan XAMPP dan aktifkan MySQL.
2. Buka phpMyAdmin.
3. Import atau jalankan file SQL:
4. Jalankan setiap perintah SQL.
5. Lihat hasil output pada masing-masing pengujian.

---

## 🧠 Penjelasan Program

### 🔹 Latihan 1 - Procedure cek_status_stok
Procedure ini digunakan untuk menentukan status stok berdasarkan jumlah stok:
- 0 → Habis
- 1–5 → Hampir Habis
- 6–20 → Tersedia
- >20 → Stok Aman

---

### 🔹 Latihan 2 - CASE pada Tabel Produk
Menggunakan perintah CASE untuk mengelompokkan status stok pada tabel produk berdasarkan jumlah stok.

---

### 🔹 Latihan 3 - Procedure hitung_diskon
Procedure ini digunakan untuk menghitung diskon berdasarkan total belanja:
- ≥ 1.000.000 → 15%
- ≥ 500.000 → 10%
- ≥ 250.000 → 5%
- < 250.000 → 0%

---

### 🔹 Kuis - Procedure cek_predikat_mahasiswa
Procedure ini digunakan untuk menentukan:
- Predikat nilai mahasiswa (Sangat Memuaskan, Memuaskan, dll)
- Status kelulusan (Lulus / Tidak Lulus)

---

## 📊 Hasil Output
Hasil dari setiap pengujian procedure dan query dapat dilihat pada file laporan PDF yang terdapat di folder laporan.

---

## 📎 Kesimpulan
Percabangan dalam SQL sangat penting untuk pengolahan data berdasarkan kondisi tertentu. Dengan menggunakan IF-THEN-ELSE dan CASE, program dapat menghasilkan output yang lebih dinamis dan sesuai kebutuhan.

---

## ⚠️ Catatan
- Pastikan database berjalan di MySQL/XAMPP.
- Semua query dapat dijalankan tanpa error.
