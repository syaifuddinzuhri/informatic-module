# Modul 15 — Pengantar Basis Data: Tabel, Baris, Kolom, phpMyAdmin

**Minggu ke:** 1 (Semester 2) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menjelaskan konsep basis data (database) dan mengapa aplikasi web membutuhkannya.
- Menjelaskan struktur tabel: baris (row), kolom (column), dan primary key.
- Membuat basis data dan tabel sederhana menggunakan phpMyAdmin.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| Basis data (database) | Kumpulan data terstruktur yang disimpan secara permanen dan bisa diakses ulang kapan saja |
| Tabel | Struktur penyimpanan data berbentuk baris dan kolom, mirip spreadsheet |
| Kolom (field) | Kategori data dalam tabel, misal `nama`, `umur` (setara "properti" pada objek) |
| Baris (record) | Satu data lengkap dalam tabel, misal data satu siswa (setara satu objek) |
| Primary key | Kolom unik yang menjadi identitas setiap baris, tidak boleh sama antar baris (biasanya `id`) |
| MySQL | Sistem manajemen basis data yang digunakan bersama PHP (termasuk dalam XAMPP/Laragon) |
| phpMyAdmin | Aplikasi web untuk mengelola basis data MySQL secara visual, tanpa menulis perintah SQL manual |

## 3. Penjelasan

Sepanjang Kelas X dan Semester 1 Kelas XI, semua data yang diproses (array, objek) **hilang begitu halaman ditutup/direfresh** — hanya "hidup" selama program berjalan. Untuk aplikasi web sungguhan (misalnya sistem pendaftaran, buku tamu), data harus **tersimpan permanen** — inilah fungsi basis data.

Struktur tabel basis data sangat mirip dengan array-of-objects yang sudah dipelajari (Kelas X Modul 16, Kelas XI Modul 9):

| Array of Objects (JavaScript) | Tabel Basis Data |
|---|---|
| Array | Tabel |
| Satu objek dalam array | Satu baris (record) |
| Nama properti objek | Nama kolom (field) |

```javascript
// ini di JavaScript...
let siswa = [
  { id: 1, nama: "Ani", kelas: "XI-1" },
  { id: 2, nama: "Budi", kelas: "XI-1" }
];
```
...secara konsep sama dengan tabel `siswa` berisi 2 baris dan 3 kolom (`id`, `nama`, `kelas`) di basis data — bedanya, tabel ini **tersimpan permanen** di server, bisa diakses ulang kapan saja oleh PHP.

**phpMyAdmin** (sudah tersedia di XAMPP/Laragon, diakses lewat `http://localhost/phpmyadmin`) memudahkan membuat dan mengelola basis data tanpa harus menulis perintah SQL secara manual dulu di modul ini — cukup klik-klik membuat database dan tabel lewat antarmuka visual.

## 4. Contoh

**Langkah membuat basis data dan tabel lewat phpMyAdmin:**
1. Buka `http://localhost/phpmyadmin`.
2. Klik "New" / "Baru", buat database bernama `sekolah_db`.
3. Di dalam database tersebut, buat tabel bernama `siswa` dengan kolom:
   - `id` — tipe INT, centang **Primary Key**, centang **AUTO_INCREMENT** (bertambah otomatis tiap data baru)
   - `nama` — tipe VARCHAR(100)
   - `kelas` — tipe VARCHAR(20)
   - `nilai` — tipe INT
4. Klik tab "Insert"/"Sisipkan" untuk menambah beberapa baris data contoh secara manual lewat form phpMyAdmin.
5. Klik tab "Browse"/"Jelajahi" untuk melihat isi tabel dalam bentuk baris-kolom.

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Buat database `latihan_db` dan tabel `buku` dengan kolom: `id` (primary key, auto increment), `judul` (VARCHAR), `penulis` (VARCHAR), `tahunTerbit` (INT). Tambahkan 5 baris data contoh lewat phpMyAdmin.

**Tugas rumah:**
Rancang (di kertas/dokumen, belum perlu dibuat di phpMyAdmin) struktur tabel untuk sistem "peminjaman buku perpustakaan" — tentukan kolom apa saja yang dibutuhkan dan tipe datanya, sertakan alasan singkat kenapa kolom itu diperlukan.

## 6. Asesmen Formatif

- [ ] Basis data dan tabel berhasil dibuat lewat phpMyAdmin dengan kolom dan tipe data yang sesuai
- [ ] Memahami konsep primary key dan mengapa setiap tabel membutuhkannya
- [ ] Dapat menjelaskan kesamaan konsep tabel basis data dengan array-of-objects JavaScript

## 7. Tantangan (opsional)

Cari tahu perbedaan tipe data `VARCHAR`, `TEXT`, `INT`, dan `DATE` di MySQL — kapan masing-masing tipe data sebaiknya dipakai?
