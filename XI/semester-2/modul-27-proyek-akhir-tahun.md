# Modul 27 — Proyek Akhir Tahun: Aplikasi CRUD Lengkap dengan Login

**Minggu ke:** 14 (Semester 2) | **Alokasi:** 2 JP (90 menit, dapat diperpanjang 1-2 pertemuan)

---

## 1. Tujuan Pembelajaran

- Merancang dan membangun aplikasi web CRUD lengkap yang dilindungi sistem login.
- Menerapkan praktik keamanan dasar (prepared statement, password hashing) yang dipelajari di Modul 26.
- Menguji aplikasi secara menyeluruh dan menyempurnakan berdasarkan hasil pengujian.

## 2. Konsep Kunci

Modul ini adalah proyek puncak Kelas XI — menggabungkan seluruh materi Semester 2: basis data, SQL, CRUD (Create, Read, Update, Delete), OOP PHP, session/login, dan keamanan dasar. Juga dapat memanfaatkan materi Semester 1 (JavaScript modern) untuk mempercantik interaksi di sisi klien.

## 3. Penjelasan

Proyek akhir tahun ini adalah simulasi paling dekat dengan aplikasi web yang sesungguhnya: **sistem informasi sederhana** dengan login, penyimpanan data permanen di database, dan operasi CRUD yang lengkap. Alur kerja proyek:

1. **Rancang** — tentukan aplikasi/data apa yang dikelola, buat struktur tabel di database.
2. **Login** — bangun sistem login yang melindungi seluruh halaman CRUD (Modul 25-26).
3. **Read** — halaman daftar data dengan pencarian/pengurutan (Modul 19-20).
4. **Create, Update, Delete** — form tambah, edit, hapus data yang terhubung dengan database (Modul 21-23).
5. **Keamanan** — seluruh query menggunakan prepared statement, password di-hash (Modul 26).
6. **Uji** — coba seluruh alur aplikasi dari login sampai CRUD, termasuk mencoba mengakses halaman tanpa login.

## 4. Pilihan Studi Kasus

1. **Sistem Data Siswa**: kelola data siswa (nama, kelas, nilai) dengan login guru. Tambahkan fitur pencarian dan pengurutan berdasarkan nilai.
2. **Sistem Perpustakaan Mini**: kelola data buku (judul, penulis, tahun, status dipinjam/tersedia) dengan login admin perpustakaan.
3. **Sistem Inventaris Barang**: kelola data barang/aset sekolah (nama, kategori, jumlah, kondisi) dengan login petugas.
4. **Buku Tamu & Data Kunjungan**: kelola data kunjungan (nama tamu, keperluan, tanggal) dengan login resepsionis, tambahkan fitur filter berdasarkan tanggal.

Setiap pilihan **wajib** memakai: sistem login dengan session, minimal 4 operasi CRUD lengkap, prepared statement pada seluruh query, dan `password_hash()`/`password_verify()` untuk password.

## 5. Latihan/Tugas

**Tahap kerja (dikerjakan bertahap, di kelas + rumah):**
1. Ajukan pilihan studi kasus ke guru (boleh usulan sendiri, dengan persetujuan).
2. Rancang struktur tabel (minimal 2 tabel: data utama + tabel pengguna/login).
3. Bangun sistem login terlebih dahulu, uji sebelum lanjut ke fitur CRUD.
4. Bangun fitur CRUD satu per satu (Read dulu, baru Create, Update, Delete).
5. Terapkan prepared statement di seluruh query.
6. Uji menyeluruh: alur normal, input kosong/aneh, akses tanpa login, dan skenario "gagal" lainnya.
7. Siapkan bahan presentasi untuk Modul 28.

## 6. Asesmen Formatif (Rubrik Proyek Akhir Tahun)

- [ ] **Sistem login**: berfungsi dengan benar, halaman CRUD terlindungi dari akses tanpa login
- [ ] **CRUD lengkap**: keempat operasi (Create, Read, Update, Delete) berjalan dan saling terhubung
- [ ] **Keamanan**: prepared statement dipakai konsisten, password di-hash (bukan plain text)
- [ ] **Penanganan data tidak valid**: validasi input diterapkan pada form tambah/edit
- [ ] **Kerapian & organisasi kode**: struktur file jelas (koneksi terpisah, halaman terpisah sesuai fungsi)

## 7. Tantangan (opsional)

Tambahkan level akses berbeda (misal admin vs pengguna biasa) menggunakan kolom tambahan `role` pada tabel pengguna, lalu batasi fitur tertentu (misal hapus data) hanya untuk `role = 'admin'`.
