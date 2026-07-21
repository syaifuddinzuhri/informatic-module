# Modul 26 — Keamanan Dasar: Prepared Statement & Validasi Input

**Minggu ke:** 13 (Semester 2) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menjelaskan apa itu SQL Injection dan mengapa berbahaya.
- Menggunakan *prepared statement* untuk mencegah SQL Injection.
- Menggunakan `password_hash()`/`password_verify()` untuk menyimpan password dengan aman.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| SQL Injection | Teknik menyisipkan perintah SQL berbahaya lewat input form untuk memanipulasi/mencuri data |
| Prepared statement | Cara menjalankan query SQL yang memisahkan perintah SQL dari data input, mencegah SQL Injection |
| `password_hash()` | Fungsi PHP mengubah password menjadi bentuk terenkripsi yang aman disimpan di database |
| `password_verify()` | Fungsi PHP memeriksa apakah password yang diinput cocok dengan hash yang tersimpan |

## 3. Penjelasan

Modul 21-25 sudah membangun aplikasi CRUD dan login yang berfungsi — tapi cara query yang dipakai (menggabungkan langsung `$_POST` ke dalam string SQL) punya celah keamanan serius: **SQL Injection**.

**Contoh bahaya (jangan dipraktikkan di sistem sungguhan, hanya untuk memahami risiko):** jika form login memakai query seperti:
```php
$sql = "SELECT * FROM pengguna WHERE username = '$username' AND password = '$password'";
```
Seorang penyerang bisa mengetik di kolom username: `admin' -- ` — ini bisa mengubah arti perintah SQL sehingga bagian pengecekan password "diabaikan", memungkinkan login tanpa tahu password yang benar sama sekali.

**Prepared statement** mencegah ini dengan memisahkan **struktur query** dari **data** — data tidak pernah "dicampur langsung" menjadi bagian perintah SQL:

```php
<?php
require "koneksi.php";

$username = $_POST["username"];
$password = $_POST["password"];

$stmt = mysqli_prepare($koneksi, "SELECT * FROM pengguna WHERE username = ?");
mysqli_stmt_bind_param($stmt, "s", $username); // "s" artinya tipe data string
mysqli_stmt_execute($stmt);
$hasil = mysqli_stmt_get_result($stmt);

if (mysqli_num_rows($hasil) === 1) {
    $data = mysqli_fetch_assoc($hasil);
    if (password_verify($password, $data["password"])) {
        echo "Login berhasil!";
    } else {
        echo "Password salah!";
    }
} else {
    echo "Username tidak ditemukan!";
}
?>
```

Tanda `?` di query adalah **placeholder** — akan diisi oleh `mysqli_stmt_bind_param()` dengan cara yang aman, apa pun isi input pengguna akan selalu diperlakukan sebagai **data**, tidak pernah sebagai bagian perintah SQL.

**Menyimpan password dengan hash** (saat pendaftaran/registrasi akun baru):
```php
$passwordHash = password_hash($_POST["password"], PASSWORD_DEFAULT);
// simpan $passwordHash ke database, BUKAN password asli
```

## 4. Contoh

**Prepared statement untuk INSERT (versi lebih aman dari Modul 21):**
```php
<?php
require "koneksi.php";

$stmt = mysqli_prepare($koneksi, "INSERT INTO siswa (nama, kelas, nilai) VALUES (?, ?, ?)");
mysqli_stmt_bind_param($stmt, "ssi", $_POST["nama"], $_POST["kelas"], $_POST["nilai"]);
// "s" = string, "i" = integer — urutan sesuai urutan parameter
mysqli_stmt_execute($stmt);

header("Location: daftar.php");
exit;
?>
```

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Ubah salah satu query `INSERT` yang sudah dibuat di Modul 21 (tabel `buku` atau `siswa`) menjadi versi prepared statement.

**Tugas rumah:**
Ubah sistem login dari Modul 25 agar menggunakan prepared statement DAN `password_hash()`/`password_verify()`. Buat ulang data pengguna di database dengan password yang sudah di-hash (bisa lewat halaman "registrasi" sederhana yang memanggil `password_hash()`, atau isi manual di phpMyAdmin menggunakan fungsi `MD5()`/menjalankan `password_hash()` lewat skrip PHP kecil terlebih dahulu).

## 6. Asesmen Formatif

- [ ] Dapat menjelaskan dengan kalimat sendiri apa itu SQL Injection dan mengapa berbahaya
- [ ] Query `INSERT`/`SELECT` yang melibatkan input pengguna menggunakan prepared statement
- [ ] Password tidak disimpan/dibandingkan dalam bentuk teks polos, melainkan menggunakan `password_hash()`/`password_verify()`

## 7. Tantangan (opsional)

Refactor SEMUA query pada aplikasi CRUD yang sudah dibangun (Modul 19-23) menjadi prepared statement, sebagai persiapan menuju proyek akhir tahun (Modul 27) yang idealnya sudah menerapkan praktik ini sejak awal.
