# Modul 18 — Koneksi PHP ke MySQL (mysqli/PDO)

**Minggu ke:** 4 (Semester 2) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menjelaskan mengapa PHP membutuhkan koneksi khusus untuk berkomunikasi dengan MySQL.
- Membuat koneksi PHP ke basis data MySQL menggunakan `mysqli`.
- Menjalankan query SQL dari dalam kode PHP dan menangani kemungkinan koneksi gagal.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| `mysqli` | Ekstensi PHP untuk berkomunikasi dengan basis data MySQL |
| Koneksi (connection) | Jalur komunikasi yang harus dibuka PHP sebelum bisa mengirim query ke basis data |
| Host, username, password, database name | Empat informasi dasar yang dibutuhkan untuk membuka koneksi ke MySQL |
| `mysqli_query()` | Fungsi untuk mengirim perintah SQL (Modul 16-17) dari PHP ke basis data |

## 3. Penjelasan

Modul 15-17 sudah mempraktikkan SQL langsung lewat phpMyAdmin. Sekarang saatnya menjalankan SQL **dari dalam kode PHP** — inilah fondasi aplikasi CRUD yang akan dibangun di Modul 19-23.

```php
<?php
$host = "localhost";
$username = "root";     // default XAMPP/Laragon
$password = "";          // default XAMPP/Laragon kosong
$database = "sekolah_db";

$koneksi = mysqli_connect($host, $username, $password, $database);

if (!$koneksi) {
    die("Koneksi gagal: " . mysqli_connect_error());
}

echo "Koneksi berhasil!";
?>
```

`die()` menghentikan eksekusi program sekaligus menampilkan pesan — dipakai di sini karena tanpa koneksi berhasil, tidak ada gunanya melanjutkan kode berikutnya (mirip konsep `isset()` pada Kelas X Modul 26 yang mencegah error lanjutan).

Setelah koneksi berhasil, kirim query dengan `mysqli_query()`:
```php
<?php
$hasil = mysqli_query($koneksi, "SELECT * FROM siswa");

if ($hasil) {
    echo "Query berhasil, jumlah baris: " . mysqli_num_rows($hasil);
} else {
    echo "Query gagal: " . mysqli_error($koneksi);
}
?>
```

## 4. Contoh

**File `koneksi.php` — file terpisah yang akan dipakai ulang di banyak modul berikutnya (pola umum dalam proyek PHP nyata):**
```php
<?php
$koneksi = mysqli_connect("localhost", "root", "", "sekolah_db");

if (!$koneksi) {
    die("Koneksi gagal: " . mysqli_connect_error());
}
?>
```

**File lain memanggilnya dengan `require`:**
```php
<?php
require "koneksi.php";

$hasil = mysqli_query($koneksi, "SELECT COUNT(*) AS total FROM siswa");
$baris = mysqli_fetch_assoc($hasil);
echo "Total siswa: " . $baris["total"];
?>
```
`require` menyisipkan isi file lain ke file saat ini — menghindari menulis ulang kode koneksi di setiap file (menghubungkan ke prinsip fungsi/reusability Kelas X Modul 13 dan 25, kali ini dalam skala file).

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Buat file `koneksi.php` yang terhubung ke database `latihan_db` (dari tugas Modul 15). Buat file `tes.php` yang me-require `koneksi.php`, menjalankan `SELECT COUNT(*) FROM buku`, dan menampilkan hasilnya.

**Tugas rumah:**
Modifikasi `tes.php` agar menampilkan pesan yang jelas jika query gagal (misal salah nama tabel) — sengaja buat kesalahan nama tabel untuk menguji apakah pesan error yang ditampilkan cukup membantu untuk debugging.

## 6. Asesmen Formatif

- [ ] Koneksi ke MySQL berhasil dibuat dan diverifikasi (tidak `die` dengan pesan gagal)
- [ ] Query dijalankan dari PHP dan hasilnya bisa diproses lebih lanjut
- [ ] File koneksi dipisah dan dipakai ulang dengan `require`, tidak ditulis berulang di setiap file

## 7. Tantangan (opsional)

Cari tahu (baca dokumentasi singkat) tentang **PDO** sebagai alternatif `mysqli` untuk koneksi database di PHP. Apa kelebihan PDO yang sering disebutkan dibanding `mysqli`?
