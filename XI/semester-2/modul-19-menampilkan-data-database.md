# Modul 19 — Menampilkan Data Database ke Halaman Web (Read)

**Minggu ke:** 5 (Semester 2) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Mengambil banyak baris data dari MySQL menggunakan PHP.
- Menjelajahi hasil query dengan perulangan dan menampilkannya sebagai tabel HTML.
- Menggabungkan konsep percabangan/perulangan PHP (Kelas X) dengan data dari basis data.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| `mysqli_fetch_assoc()` | Mengambil satu baris hasil query sebagai associative array (Kelas X Modul 24) |
| Result set | Kumpulan baris yang dikembalikan oleh sebuah query `SELECT` |
| `while` pada hasil query | Pola umum menjelajahi seluruh baris hasil query satu per satu |

## 3. Penjelasan

Modul 18 sudah bisa menjalankan query dan menghitung jumlah baris. Modul ini melangkah lebih jauh: **menampilkan seluruh isi tabel** sebagai halaman web yang rapi — inilah operasi **Read** dalam CRUD.

`mysqli_query()` mengembalikan **result set** — kumpulan baris yang perlu "diambil satu per satu" dengan `mysqli_fetch_assoc()`, yang mengembalikan **associative array** (persis konsep Kelas X Modul 24) untuk setiap baris:

```php
<?php
require "koneksi.php";

$hasil = mysqli_query($koneksi, "SELECT * FROM siswa ORDER BY nama ASC");
?>

<!DOCTYPE html>
<html>
<body>
  <h2>Daftar Siswa</h2>
  <table border="1" cellpadding="8">
    <tr>
      <th>Nama</th>
      <th>Kelas</th>
      <th>Nilai</th>
    </tr>
    <?php while ($baris = mysqli_fetch_assoc($hasil)): ?>
      <tr>
        <td><?= $baris["nama"] ?></td>
        <td><?= $baris["kelas"] ?></td>
        <td><?= $baris["nilai"] ?></td>
      </tr>
    <?php endwhile; ?>
  </table>
</body>
</html>
```

Perhatikan sintaks alternatif `while (...): ... endwhile;` — gaya penulisan PHP yang lebih rapi saat kode PHP bercampur dengan HTML (lebih mudah dibaca dibanding banyak kurung kurawal bersarang). `<?= $baris["nama"] ?>` adalah singkatan dari `<?php echo $baris["nama"]; ?>`.

Alur data lengkapnya: **MySQL (tabel) → PHP (`mysqli_query` + `mysqli_fetch_assoc`) → HTML (tabel di halaman)** — persis pola yang sama dengan Modul 12 (Fetch API: API → JavaScript → HTML), hanya sumber datanya kini basis data sendiri, bukan API luar.

## 4. Contoh

**Menambahkan kondisi jika tabel kosong (menghubungkan ke percabangan Kelas X Modul 11):**
```php
<?php
require "koneksi.php";
$hasil = mysqli_query($koneksi, "SELECT * FROM siswa");

if (mysqli_num_rows($hasil) === 0) {
    echo "<p>Belum ada data siswa.</p>";
} else {
    echo "<table border='1' cellpadding='8'><tr><th>Nama</th><th>Kelas</th></tr>";
    while ($baris = mysqli_fetch_assoc($hasil)) {
        echo "<tr><td>{$baris['nama']}</td><td>{$baris['kelas']}</td></tr>";
    }
    echo "</table>";
}
?>
```

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Buat halaman PHP yang menampilkan seluruh data tabel `buku` (dari Modul 15-17) sebagai tabel HTML, diurutkan berdasarkan tahun terbit terbaru.

**Tugas rumah:**
Tambahkan filter sederhana lewat form (menghubungkan ke Kelas X Modul 26): input tahun minimal, tampilkan hanya buku dengan tahun terbit ≥ tahun yang diinput (query `WHERE tahunTerbit >= ...` menggunakan nilai dari `$_GET`/`$_POST`).

## 6. Asesmen Formatif

- [ ] Seluruh baris hasil query berhasil ditampilkan menggunakan perulangan `while` + `mysqli_fetch_assoc()`
- [ ] Kondisi "data kosong" ditangani dengan pesan yang sesuai, tidak menampilkan tabel kosong tanpa keterangan
- [ ] Data ditampilkan dalam struktur HTML yang rapi (tabel), bukan teks mentah

## 7. Tantangan (opsional)

Tambahkan penomoran baris otomatis (1, 2, 3, ...) pada tabel HTML menggunakan variabel counter yang bertambah di setiap iterasi `while` (menghubungkan ke Kelas X Modul 23: perulangan PHP).
