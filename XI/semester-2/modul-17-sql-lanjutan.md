# Modul 17 — SQL Lanjutan: INSERT, UPDATE, DELETE

**Minggu ke:** 3 (Semester 2) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menulis perintah `INSERT` untuk menambah data baru ke tabel.
- Menulis perintah `UPDATE` untuk mengubah data yang sudah ada.
- Menulis perintah `DELETE` untuk menghapus data, serta memahami pentingnya klausa `WHERE` pada `UPDATE`/`DELETE`.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| `INSERT INTO` | Perintah SQL menambah baris (data) baru ke tabel |
| `UPDATE` | Perintah SQL mengubah nilai kolom pada baris tertentu |
| `DELETE` | Perintah SQL menghapus baris dari tabel |
| CRUD | Singkatan Create, Read, Update, Delete — empat operasi dasar pada data |

## 3. Penjelasan

Modul 16 fokus **membaca** data (`SELECT` = Read). Modul ini melengkapi tiga operasi CRUD lainnya: **Create** (`INSERT`), **Update** (`UPDATE`), **Delete** (`DELETE`).

**INSERT — menambah data baru:**
```sql
INSERT INTO siswa (nama, kelas, nilai) VALUES ('Dewi', 'XI-2', 88);
```
Kolom `id` tidak perlu disebutkan karena sudah diatur AUTO_INCREMENT (Modul 15) — akan terisi otomatis.

**UPDATE — mengubah data:**
```sql
UPDATE siswa SET nilai = 95 WHERE id = 3;
```

**DELETE — menghapus data:**
```sql
DELETE FROM siswa WHERE id = 5;
```

> **Peringatan penting (wajib ditekankan ke siswa):** `UPDATE` dan `DELETE` **tanpa** `WHERE` akan mengubah/menghapus **SELURUH baris dalam tabel**, bukan hanya satu baris! Ini kesalahan fatal yang sering terjadi pada pemula.
> ```sql
> UPDATE siswa SET nilai = 0; -- BAHAYA: mengubah SEMUA baris jadi nilai 0!
> DELETE FROM siswa;          -- BAHAYA: menghapus SEMUA data di tabel!
> ```
> Selalu pastikan `WHERE` sudah tepat sebelum menjalankan `UPDATE`/`DELETE`, dan sebaiknya coba dulu dengan `SELECT` menggunakan `WHERE` yang sama untuk memastikan baris yang akan terdampak sudah benar.

## 4. Contoh

**Alur latihan aman: SELECT dulu sebelum UPDATE/DELETE.**
```sql
-- 1. Cek dulu baris mana yang akan diubah
SELECT * FROM siswa WHERE nama = 'Budi';

-- 2. Setelah yakin baris yang dimaksud benar, baru UPDATE
UPDATE siswa SET kelas = 'XI-2' WHERE nama = 'Budi';

-- 3. Verifikasi hasil perubahan
SELECT * FROM siswa WHERE nama = 'Budi';
```

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit, praktik langsung di phpMyAdmin tab SQL):**
Pada tabel `buku` (dari Modul 15-16): (1) tambahkan 2 buku baru dengan `INSERT`, (2) ubah tahun terbit salah satu buku dengan `UPDATE` (pastikan pakai `WHERE id = ...`), (3) hapus salah satu buku dengan `DELETE` (pastikan pakai `WHERE id = ...`).

**Tugas rumah:**
Tulis skenario lengkap (5 query SQL berurutan) untuk tabel `siswa`: tambah 2 siswa baru, ubah nilai salah satu siswa, hapus satu siswa, lalu `SELECT` semua data untuk menunjukkan hasil akhirnya. Sertakan komentar `-- ` di tiap query menjelaskan tujuannya.

## 6. Asesmen Formatif

- [ ] `INSERT` menambahkan data dengan kolom dan nilai yang sesuai tipe datanya
- [ ] `UPDATE`/`DELETE` SELALU disertai `WHERE` yang tepat (kecuali memang sengaja dan disadari risikonya)
- [ ] Siswa dapat menjelaskan risiko menjalankan `UPDATE`/`DELETE` tanpa `WHERE`

## 7. Tantangan (opsional)

Cari tahu perintah `TRUNCATE TABLE` — apa bedanya dengan `DELETE FROM tabel` (tanpa `WHERE`)? Diskusikan kapan masing-masing dipakai dalam dunia nyata.
