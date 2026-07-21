# Modul 25 — Session & Login Sederhana

**Minggu ke:** 12 (Semester 2) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menjelaskan konsep session dan mengapa web membutuhkannya untuk "mengingat" pengguna.
- Membuat form login sederhana yang memeriksa username & password ke database.
- Membatasi akses halaman tertentu hanya untuk pengguna yang sudah login.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| Session | Cara server "mengingat" informasi pengguna (misal: sudah login atau belum) selama pengguna berinteraksi dengan web |
| `session_start()` | Fungsi PHP yang wajib dipanggil di awal setiap halaman yang menggunakan session |
| `$_SESSION` | Array super-global PHP untuk menyimpan data session (mirip `$_POST`/`$_GET`, tapi bertahan antar halaman) |
| Logout | Proses mengakhiri session, menghapus data "sudah login" pengguna |

## 3. Penjelasan

Web pada dasarnya "pelupa" — setiap kali pengguna membuka halaman baru, server tidak otomatis tahu "siapa" yang sedang mengakses (berbeda dengan aplikasi desktop yang tetap terbuka). **Session** menyelesaikan ini: setelah pengguna login, server menyimpan informasi "pengguna ini sudah login" yang bisa dicek di halaman-halaman berikutnya.

```php
<?php
// login.php
session_start();
require "koneksi.php";

if ($_SERVER["REQUEST_METHOD"] === "POST") {
    $username = mysqli_real_escape_string($koneksi, $_POST["username"]);
    $password = $_POST["password"];

    $sql = "SELECT * FROM pengguna WHERE username = '$username' AND password = '$password'";
    $hasil = mysqli_query($koneksi, $sql);

    if (mysqli_num_rows($hasil) === 1) {
        $data = mysqli_fetch_assoc($hasil);
        $_SESSION["login"] = true;
        $_SESSION["username"] = $data["username"];
        header("Location: dashboard.php");
        exit;
    } else {
        $pesanError = "Username atau password salah!";
    }
}
?>
<!DOCTYPE html>
<html>
<body>
  <h2>Login</h2>
  <?php if (isset($pesanError)): ?>
    <p style="color:red;"><?= $pesanError ?></p>
  <?php endif; ?>
  <form method="POST" action="">
    Username: <input type="text" name="username"><br>
    Password: <input type="password" name="password"><br>
    <button type="submit">Masuk</button>
  </form>
</body>
</html>
```

**Melindungi halaman agar hanya bisa diakses setelah login:**
```php
<?php
// dashboard.php
session_start();

if (!isset($_SESSION["login"]) || $_SESSION["login"] !== true) {
    header("Location: login.php");
    exit;
}
?>
<h2>Selamat datang, <?= $_SESSION["username"] ?>!</h2>
<a href="logout.php">Logout</a>
```

**Logout — menghapus session:**
```php
<?php
// logout.php
session_start();
session_destroy();
header("Location: login.php");
exit;
?>
```

> Catatan penting: menyimpan password polos (plain text) seperti contoh di atas **hanya untuk tujuan pembelajaran dasar**. Praktik keamanan yang lebih baik (hashing password, prepared statement) dibahas di Modul 26.

## 4. Contoh

Pola "cek session di awal file" pada `dashboard.php` di atas adalah pola yang akan dipakai berulang di **setiap** halaman yang butuh proteksi login pada proyek akhir tahun (Modul 27) — biasanya disimpan sebagai file terpisah `cek_login.php` dan di-`require` di setiap halaman terproteksi, mengikuti prinsip reusability (Kelas X Modul 13/25, dan Modul 18 semester ini).

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Buat tabel `pengguna` (kolom: id, username, password) di database, isi 2 data contoh lewat phpMyAdmin. Buat `login.php` seperti contoh, uji dengan username/password benar dan salah.

**Tugas rumah:**
Buat `dashboard.php` yang hanya bisa diakses setelah login, serta `logout.php`. Uji alur lengkap: login → masuk dashboard → logout → coba akses dashboard lagi tanpa login (harus otomatis diarahkan ke halaman login).

## 6. Asesmen Formatif

- [ ] `session_start()` dipanggil di setiap halaman yang memakai session
- [ ] Login gagal menampilkan pesan error yang jelas, login berhasil mengarahkan ke dashboard
- [ ] Halaman terproteksi mengarahkan ke login jika diakses tanpa session yang valid

## 7. Tantangan (opsional)

Cari tahu (baca dokumentasi singkat) fungsi `password_hash()` dan `password_verify()` di PHP — bagaimana keduanya membuat penyimpanan password lebih aman dibanding plain text?
