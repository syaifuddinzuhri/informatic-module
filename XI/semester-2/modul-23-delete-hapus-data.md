# Modul 23 — Operasi Delete: Menghapus Data dari Database

**Minggu ke:** 10 (Semester 2) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menjalankan perintah `DELETE` dari PHP berdasarkan `id` data yang dipilih.
- Menambahkan konfirmasi sebelum data benar-benar dihapus.
- Melengkapi aplikasi CRUD dengan keempat operasi (Create, Read, Update, Delete) bekerja bersama-sama.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| Delete (dalam CRUD) | Operasi menghapus data dari basis data |
| Konfirmasi sebelum hapus | Praktik baik meminta persetujuan pengguna sebelum data dihapus permanen, karena operasi ini sulit dibatalkan |

## 3. Penjelasan

**Delete** adalah operasi paling "berisiko" dalam CRUD — begitu data dihapus dari database, umumnya **tidak bisa dikembalikan** (berbeda dengan Update yang masih bisa diedit ulang). Karena itu, aplikasi yang baik selalu meminta konfirmasi sebelum benar-benar menghapus data.

```php
<!-- di halaman daftar.php, tombol hapus pada tiap baris -->
<td>
  <a href="hapus.php?id=<?= $baris['id'] ?>"
     onclick="return confirm('Yakin ingin menghapus data ini?')">
    Hapus
  </a>
</td>
```
`onclick="return confirm(...)"` memakai kembali `confirm()` JavaScript (Kelas X Modul 12) — jika pengguna klik "Batal", link tidak akan dijalankan sama sekali (browser membatalkan navigasi karena `confirm()` mengembalikan `false`).

```php
<?php
// hapus.php
require "koneksi.php";

$id = (int) $_GET["id"];
mysqli_query($koneksi, "DELETE FROM siswa WHERE id = $id");

header("Location: daftar.php");
exit;
?>
```

Dengan modul ini, keempat operasi CRUD sudah lengkap:

| Operasi | File | SQL yang dipakai |
|---|---|---|
| Create | `tambah.php` + `proses_tambah.php` | `INSERT` |
| Read | `daftar.php` | `SELECT` |
| Update | `edit.php` + `proses_edit.php` | `UPDATE` |
| Delete | `hapus.php` | `DELETE` |

## 4. Contoh

**Menampilkan pesan sukses setelah hapus (menghubungkan ke tantangan Modul 21):**
```php
<?php
// hapus.php
require "koneksi.php";
$id = (int) $_GET["id"];
mysqli_query($koneksi, "DELETE FROM siswa WHERE id = $id");
header("Location: daftar.php?pesan=terhapus");
exit;
?>
```
```php
<!-- di daftar.php -->
<?php if (isset($_GET["pesan"]) && $_GET["pesan"] === "terhapus"): ?>
  <p style="color: green;">Data berhasil dihapus.</p>
<?php endif; ?>
```

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Tambahkan fitur hapus (dengan konfirmasi `confirm()`) pada aplikasi tabel `buku`. Pastikan setelah dihapus, data benar-benar hilang dari tampilan daftar.

**Tugas rumah:**
Lengkapi seluruh aplikasi CRUD `buku` (Create, Read, Update, Delete) menjadi satu kesatuan yang utuh dan saling terhubung lewat navigasi (tombol/link) yang jelas. Uji seluruh alur dari menambah, mengedit, sampai menghapus data.

## 6. Asesmen Formatif

- [ ] Data berhasil terhapus sesuai `id` yang dipilih, tidak memengaruhi data lain
- [ ] Konfirmasi muncul sebelum penghapusan benar-benar terjadi
- [ ] Keempat operasi CRUD (Create, Read, Update, Delete) terhubung dan berfungsi sebagai satu aplikasi utuh

## 7. Tantangan (opsional)

Alih-alih menghapus data secara permanen, tambahkan kolom `status` (misal `'aktif'`/`'terhapus'`) dan ubah tombol "Hapus" menjadi `UPDATE status='terhapus'` (soft delete). Modifikasi query `SELECT` di halaman daftar agar hanya menampilkan data berstatus `'aktif'`. Diskusikan: kapan pendekatan ini lebih baik daripada `DELETE` permanen?
