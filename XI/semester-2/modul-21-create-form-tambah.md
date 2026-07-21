# Modul 21 — Operasi Create: Form Tambah Data ke Database

**Minggu ke:** 8 (Semester 2) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Membuat form HTML untuk menambah data baru ke tabel database.
- Menjalankan perintah `INSERT` dari PHP menggunakan data dari form.
- Mengarahkan pengguna kembali ke halaman daftar setelah data berhasil ditambahkan.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| Create (dalam CRUD) | Operasi menambah data baru ke basis data |
| `header("Location: ...")` | Fungsi PHP untuk mengarahkan (redirect) pengguna ke halaman lain setelah proses selesai |

## 3. Penjelasan

Modul ini menyatukan Kelas X Modul 26 (form handling PHP) dengan Modul 17 (SQL `INSERT`) — inilah operasi **Create** pertama dalam rangkaian CRUD yang akan dibangun sampai Modul 23.

Pola umum: buat form di satu halaman, proses `INSERT` di halaman lain (atau di halaman yang sama dengan pengecekan `isset($_POST[...])` seperti Kelas X Modul 26), lalu arahkan (redirect) pengguna kembali ke halaman daftar.

```php
<!-- tambah.php -->
<!DOCTYPE html>
<html>
<body>
  <h2>Tambah Siswa Baru</h2>
  <form method="POST" action="proses_tambah.php">
    Nama: <input type="text" name="nama" required><br>
    Kelas: <input type="text" name="kelas" required><br>
    Nilai: <input type="number" name="nilai" required><br>
    <button type="submit">Simpan</button>
  </form>
</body>
</html>
```

```php
<?php
// proses_tambah.php
require "koneksi.php";

$nama = mysqli_real_escape_string($koneksi, $_POST["nama"]);
$kelas = mysqli_real_escape_string($koneksi, $_POST["kelas"]);
$nilai = (int) $_POST["nilai"];

$sql = "INSERT INTO siswa (nama, kelas, nilai) VALUES ('$nama', '$kelas', $nilai)";

if (mysqli_query($koneksi, $sql)) {
    header("Location: daftar.php");
    exit;
} else {
    echo "Gagal menyimpan data: " . mysqli_error($koneksi);
}
?>
```

Perhatikan `(int) $_POST["nilai"]` — mengonversi input (yang selalu berupa string, sama seperti `prompt()` di Kelas X Modul 10) menjadi angka sebelum dipakai di query, sekaligus langkah keamanan dasar (mencegah teks aneh masuk ke kolom angka). `exit;` setelah `header()` memastikan kode di bawahnya tidak ikut dijalankan.

## 4. Contoh

**Menambahkan validasi sebelum insert (menghubungkan ke Kelas X Modul 18 & 26):**
```php
<?php
require "koneksi.php";

if (empty($_POST["nama"]) || empty($_POST["kelas"])) {
    die("Nama dan kelas wajib diisi!");
}

$nama = mysqli_real_escape_string($koneksi, $_POST["nama"]);
$kelas = mysqli_real_escape_string($koneksi, $_POST["kelas"]);
$nilai = (int) $_POST["nilai"];

if ($nilai < 0 || $nilai > 100) {
    die("Nilai harus antara 0-100!");
}

$sql = "INSERT INTO siswa (nama, kelas, nilai) VALUES ('$nama', '$kelas', $nilai)";
mysqli_query($koneksi, $sql);
header("Location: daftar.php");
exit;
?>
```

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Buat form dan proses tambah data untuk tabel `buku` (judul, penulis, tahunTerbit). Setelah berhasil, pengguna diarahkan kembali ke halaman daftar buku (Modul 19-20).

**Tugas rumah:**
Tambahkan validasi pada form tambah buku: tahun terbit tidak boleh lebih besar dari tahun sekarang (petunjuk: fungsi PHP `date("Y")` mengembalikan tahun saat ini).

## 6. Asesmen Formatif

- [ ] Data dari form berhasil tersimpan ke database dengan `INSERT`
- [ ] Pengguna diarahkan ke halaman daftar setelah data berhasil disimpan
- [ ] Validasi dasar (field kosong, tipe/rentang data) diterapkan sebelum data disimpan

## 7. Tantangan (opsional)

Tambahkan pesan sukses "Data berhasil ditambahkan!" yang muncul di halaman daftar setelah redirect (petunjuk: kirim parameter lewat URL, misal `daftar.php?sukses=1`, lalu cek `$_GET["sukses"]` di halaman daftar).
