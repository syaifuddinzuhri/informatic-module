# Modul 16 — SQL Dasar: SELECT, WHERE, ORDER BY

**Minggu ke:** 2 (Semester 2) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menjelaskan apa itu SQL dan fungsinya dalam mengelola basis data.
- Menulis perintah `SELECT` untuk mengambil data dari tabel.
- Menggunakan `WHERE` untuk menyaring data dan `ORDER BY` untuk mengurutkan hasil.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| SQL (Structured Query Language) | Bahasa standar untuk berkomunikasi dengan basis data (mengambil, menambah, mengubah, menghapus data) |
| `SELECT` | Perintah SQL untuk mengambil data dari tabel |
| `WHERE` | Klausa untuk menyaring baris berdasarkan kondisi tertentu (mirip `if`/`filter`) |
| `ORDER BY` | Klausa untuk mengurutkan hasil query (ASC = menaik, DESC = menurun) |
| Query | Istilah umum untuk "permintaan" yang dikirim ke basis data |

## 3. Penjelasan

**SQL** adalah bahasa khusus untuk "berbicara" dengan basis data — mirip bagaimana JavaScript/PHP adalah bahasa untuk logika program, SQL adalah bahasa untuk mengambil dan mengelola data.

Modul ini fokus pada `SELECT` — perintah paling sering dipakai, untuk **membaca** data:

```sql
SELECT * FROM siswa;
```
`*` berarti "semua kolom". Perintah ini setara dengan menampilkan seluruh isi array-of-objects `siswa` di JavaScript.

**Menyaring dengan `WHERE`** (setara `.filter()` di Modul 7 Semester 1):
```sql
SELECT * FROM siswa WHERE kelas = 'XI-1';

SELECT nama, nilai FROM siswa WHERE nilai >= 75;
```

**Mengurutkan dengan `ORDER BY`**:
```sql
SELECT * FROM siswa ORDER BY nilai DESC; -- dari nilai tertinggi ke terendah
SELECT * FROM siswa ORDER BY nama ASC;   -- urut abjad nama
```

**Menggabungkan keduanya:**
```sql
SELECT nama, nilai FROM siswa WHERE kelas = 'XI-1' ORDER BY nilai DESC;
```

Tabel perbandingan konsep untuk memperkuat koneksi dengan materi sebelumnya:

| SQL | Setara di JavaScript |
|---|---|
| `SELECT * FROM siswa` | menampilkan seluruh array `siswa` |
| `WHERE nilai >= 75` | `siswa.filter(s => s.nilai >= 75)` |
| `ORDER BY nilai DESC` | mengurutkan array (Modul 4-5: konsep sorting) |

## 4. Contoh

Menggunakan tabel `siswa` dari Modul 15, praktikkan langsung di tab "SQL" pada phpMyAdmin (bisa mengetik dan menjalankan query manual di sana):

```sql
-- semua siswa kelas XI-1
SELECT * FROM siswa WHERE kelas = 'XI-1';

-- 3 nilai tertinggi
SELECT nama, nilai FROM siswa ORDER BY nilai DESC LIMIT 3;

-- siswa dengan nilai di bawah 60, diurutkan dari terendah
SELECT nama, nilai FROM siswa WHERE nilai < 60 ORDER BY nilai ASC;
```
`LIMIT` membatasi jumlah baris hasil — berguna untuk kasus seperti "3 nilai tertinggi" di atas.

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Menggunakan tabel `buku` dari tugas Modul 15, tulis dan jalankan query (lewat tab SQL phpMyAdmin) untuk: (1) menampilkan semua buku yang terbit setelah tahun 2015, (2) menampilkan semua buku diurutkan berdasarkan judul secara abjad.

**Tugas rumah:**
Tulis 3 query SQL (boleh di kertas/dokumen, dijalankan juga jika memungkinkan) untuk tabel `siswa`: (1) siswa dengan nilai antara 70-90 (petunjuk: `BETWEEN`), (2) 5 siswa dengan nilai terendah, (3) siswa yang namanya diawali huruf tertentu (petunjuk: cari tahu `LIKE`).

## 6. Asesmen Formatif

- [ ] Dapat menulis `SELECT` dasar untuk mengambil data dari tabel
- [ ] `WHERE` digunakan dengan kondisi yang tepat sesuai kebutuhan
- [ ] `ORDER BY` digunakan dengan arah urutan (ASC/DESC) yang sesuai

## 7. Tantangan (opsional)

Cari tahu (eksperimen di phpMyAdmin) fungsi `COUNT(*)`, `AVG(kolom)`, dan `MAX(kolom)` — coba hitung jumlah siswa, rata-rata nilai, dan nilai tertinggi langsung lewat SQL, bandingkan dengan cara menghitungnya di JavaScript (Modul 7: `.reduce()`).
