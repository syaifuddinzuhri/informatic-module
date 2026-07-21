# Modul 22 — Operasi Update: Form Edit Data di Database

**Minggu ke:** 9 (Semester 2) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Membuat form edit yang terisi otomatis dengan data yang sudah ada (pre-filled).
- Menjalankan perintah `UPDATE` dari PHP berdasarkan `id` data yang dipilih.
- Menerapkan alur "pilih data → edit → simpan perubahan" secara utuh.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| Update (dalam CRUD) | Operasi mengubah data yang sudah ada di basis data |
| Pre-filled form | Form yang kolom-kolomnya sudah terisi otomatis dengan data yang ada, siap diedit |
| Passing id lewat URL | Mengirim `id` data yang ingin diedit lewat parameter URL (`?id=3`), diakses dengan `$_GET["id"]` |

## 3. Penjelasan

Operasi **Update** butuh dua tahap yang tidak dibutuhkan operasi Create: (1) mengetahui **data mana** yang akan diubah (lewat `id`), dan (2) menampilkan data tersebut ke form supaya pengguna hanya perlu mengubah bagian yang diperlukan, bukan mengetik ulang semuanya.

Alurnya:
1. Di halaman daftar (Modul 19-20), setiap baris diberi tombol/link "Edit" yang membawa `id` baris tersebut lewat URL: `edit.php?id=3`.
2. Halaman `edit.php` mengambil `id` dari `$_GET`, mencari data itu di database (`SELECT ... WHERE id = ...`), lalu menampilkannya di form dengan nilai `value` sudah terisi.
3. Saat form disubmit, halaman proses menjalankan `UPDATE ... WHERE id = ...` (ingat peringatan Modul 17: `WHERE` wajib ada!).

```php
<!-- edit.php -->
<?php
require "koneksi.php";

$id = (int) $_GET["id"];
$hasil = mysqli_query($koneksi, "SELECT * FROM siswa WHERE id = $id");
$data = mysqli_fetch_assoc($hasil);

if (!$data) {
    die("Data tidak ditemukan.");
}
?>
<!DOCTYPE html>
<html>
<body>
  <h2>Edit Data Siswa</h2>
  <form method="POST" action="proses_edit.php">
    <input type="hidden" name="id" value="<?= $data['id'] ?>">
    Nama: <input type="text" name="nama" value="<?= htmlspecialchars($data['nama']) ?>"><br>
    Kelas: <input type="text" name="kelas" value="<?= htmlspecialchars($data['kelas']) ?>"><br>
    Nilai: <input type="number" name="nilai" value="<?= $data['nilai'] ?>"><br>
    <button type="submit">Simpan Perubahan</button>
  </form>
</body>
</html>
```

```php
<?php
// proses_edit.php
require "koneksi.php";

$id = (int) $_POST["id"];
$nama = mysqli_real_escape_string($koneksi, $_POST["nama"]);
$kelas = mysqli_real_escape_string($koneksi, $_POST["kelas"]);
$nilai = (int) $_POST["nilai"];

$sql = "UPDATE siswa SET nama='$nama', kelas='$kelas', nilai=$nilai WHERE id=$id";
mysqli_query($koneksi, $sql);

header("Location: daftar.php");
exit;
?>
```

`<input type="hidden" name="id" ...>` penting: memastikan `id` data yang sedang diedit ikut terkirim ke `proses_edit.php`, meski pengguna tidak melihat/mengubah field ini secara langsung.

## 4. Contoh

**Menambahkan link "Edit" pada tabel di halaman daftar (Modul 19-20):**
```php
<td><a href="edit.php?id=<?= $baris['id'] ?>">Edit</a></td>
```

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Tambahkan fitur edit pada aplikasi tabel `buku` yang sudah dibuat di Modul 21: link "Edit" pada tiap baris, form pre-filled, dan proses update yang berfungsi.

**Tugas rumah:**
Tambahkan validasi pada `proses_edit.php`: jika `id` yang dikirim tidak ditemukan di database (misal karena data sudah dihapus orang lain di waktu bersamaan), tampilkan pesan error alih-alih tetap menjalankan `UPDATE` yang tidak berpengaruh.

## 6. Asesmen Formatif

- [ ] Form edit menampilkan data yang benar sesuai `id` yang dipilih
- [ ] `UPDATE` menggunakan `WHERE id = ...` yang tepat, tidak mengubah baris lain
- [ ] Setelah update berhasil, pengguna diarahkan kembali ke halaman daftar dan perubahan terlihat

## 7. Tantangan (opsional)

Tambahkan konfirmasi sebelum menyimpan perubahan menggunakan JavaScript `confirm()` (Kelas X Modul 12) pada tombol submit form edit.
