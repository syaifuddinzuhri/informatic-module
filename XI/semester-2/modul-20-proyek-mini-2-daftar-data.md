# Modul 20 — Proyek Mini 2: Halaman Daftar Data

**Minggu ke:** 6 (Semester 2) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Mengintegrasikan koneksi database (Modul 18) dan penampilan data (Modul 19) dalam satu halaman utuh yang siap dipakai.
- Menambahkan fitur pencarian/pengurutan sederhana pada halaman daftar data.
- Mempresentasikan hasil proyek dan menjelaskan alur data dari database sampai tampil di layar.

## 2. Konsep Kunci

Modul ini adalah proyek integratif — menggabungkan Modul 15-19: struktur tabel, SQL (`SELECT`, `WHERE`, `ORDER BY`), koneksi PHP-MySQL, dan penampilan data ke HTML.

## 3. Penjelasan

Proyek mini ini adalah "checkpoint" sebelum masuk ke operasi Create/Update/Delete (Modul 21-23) — memastikan siswa benar-benar menguasai alur **Read** (membaca & menampilkan data) sebelum menambahkan operasi yang mengubah data.

Fitur yang disarankan untuk ditambahkan (pilih minimal 1):
1. **Pencarian** — form input nama, `WHERE nama LIKE '%...%'` untuk mencari data yang mengandung kata kunci.
2. **Pengurutan pilihan pengguna** — dropdown `<select>` untuk memilih urutan (nama A-Z, nilai tertinggi, dst), nilai pilihan dipakai untuk menyusun klausa `ORDER BY` secara dinamis.
3. **Highlight kondisi tertentu** — misal baris siswa dengan nilai < 60 diberi warna latar berbeda (menggabungkan percabangan PHP di dalam `while`, Kelas X Modul 22).

## 4. Contoh Kerangka Program (Fitur Pencarian)

```php
<?php
require "koneksi.php";

$kataKunci = isset($_GET["cari"]) ? $_GET["cari"] : "";
$kataKunciAman = mysqli_real_escape_string($koneksi, $kataKunci);

$sql = "SELECT * FROM siswa WHERE nama LIKE '%$kataKunciAman%' ORDER BY nama ASC";
$hasil = mysqli_query($koneksi, $sql);
?>

<!DOCTYPE html>
<html>
<body>
  <form method="GET" action="">
    <input type="text" name="cari" placeholder="Cari nama siswa..." value="<?= htmlspecialchars($kataKunci) ?>">
    <button type="submit">Cari</button>
  </form>

  <table border="1" cellpadding="8">
    <tr><th>Nama</th><th>Kelas</th><th>Nilai</th></tr>
    <?php while ($baris = mysqli_fetch_assoc($hasil)): ?>
      <tr>
        <td><?= htmlspecialchars($baris["nama"]) ?></td>
        <td><?= htmlspecialchars($baris["kelas"]) ?></td>
        <td><?= $baris["nilai"] ?></td>
      </tr>
    <?php endwhile; ?>
  </table>
</body>
</html>
```

> `mysqli_real_escape_string()` dan `htmlspecialchars()` diperkenalkan di sini sebagai kebiasaan aman dasar — pembahasan mendalam soal keamanan (termasuk *prepared statement* yang lebih disarankan) akan dibahas tuntas di Modul 26.

## 5. Latihan/Tugas

**Di kelas + lanjutan di rumah (individu):**
1. Bangun halaman daftar data untuk tabel `buku` atau `siswa` (pilih salah satu) yang menampilkan seluruh data dalam tabel HTML.
2. Tambahkan fitur pencarian ATAU pengurutan pilihan pengguna (pilih minimal 1 dari 3 opsi di atas).
3. Uji dengan kata kunci yang ada hasil, tidak ada hasil, dan kata kunci kosong.

## 6. Asesmen Formatif (Rubrik Proyek)

- [ ] **Koneksi & query**: data berhasil diambil dari database dan ditampilkan dengan benar
- [ ] **Fitur tambahan**: pencarian/pengurutan/highlight berfungsi sesuai input pengguna
- [ ] **Kondisi kosong**: pesan yang sesuai muncul saat pencarian tidak menemukan hasil
- [ ] **Presentasi**: siswa dapat menjelaskan alur data dari form → query SQL → tampilan

## 7. Tantangan (opsional)

Tambahkan penghitung "Ditemukan N hasil" di atas tabel menggunakan `mysqli_num_rows($hasil)`, diperbarui otomatis sesuai kata kunci pencarian yang aktif.
