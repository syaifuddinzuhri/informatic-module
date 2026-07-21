# Modul 24 — Pengantar OOP di PHP: Class & Object

**Minggu ke:** 11 (Semester 2) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Mendeklarasikan class PHP dengan property dan method.
- Membuat object dari class menggunakan `new`, serta menggunakan `__construct()`.
- Membandingkan sintaks OOP PHP dengan OOP JavaScript (Modul 13).

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| `class` | Sama konsepnya dengan JavaScript (Modul 13) — cetakan untuk membuat object |
| `__construct()` | Setara `constructor` di JavaScript — method yang otomatis jalan saat object dibuat |
| `$this` | Setara `this` di JavaScript — merujuk ke object yang sedang dipakai |
| `public` | Kata kunci menandai property/method bisa diakses dari luar class (dipakai secara umum di modul ini) |

## 3. Penjelasan

OOP di PHP secara konsep **identik** dengan OOP JavaScript (Modul 13) — sama seperti percabangan dan perulangan yang sudah dibandingkan di Kelas X, sekarang giliran class yang dibandingkan sintaksnya:

```php
<?php
class Siswa {
    public $nama;
    public $kelas;
    public $nilai;

    public function __construct($nama, $kelas, $nilai) {
        $this->nama = $nama;
        $this->kelas = $kelas;
        $this->nilai = $nilai;
    }

    public function hitungRataRata() {
        $total = array_sum($this->nilai);
        return $total / count($this->nilai);
    }

    public function info() {
        return "{$this->nama} ({$this->kelas}) - rata-rata: " . $this->hitungRataRata();
    }
}

$siswa1 = new Siswa("Ani", "XI-1", [85, 90, 78]);
$siswa2 = new Siswa("Budi", "XI-1", [70, 65, 80]);

echo $siswa1->info() . "<br>";
echo $siswa2->info() . "<br>";
?>
```

Perbedaan sintaks kecil dibanding JavaScript: PHP memakai `->` (bukan `.`) untuk mengakses property/method, dan `__construct()` (bukan `constructor`), serta wajib menuliskan `public` di depan property/method.

Manfaat OOP terasa jelas saat digabungkan dengan basis data (Modul 15-23): setiap baris data dari `mysqli_fetch_assoc()` (yang berbentuk associative array) bisa diubah menjadi object yang punya method sendiri, membuat kode lebih terorganisir.

## 4. Contoh

**Menggabungkan class dengan data dari database (Modul 19):**
```php
<?php
require "koneksi.php";

class Siswa {
    public $nama;
    public $nilai;

    public function __construct($nama, $nilai) {
        $this->nama = $nama;
        $this->nilai = $nilai;
    }

    public function kategori() {
        if ($this->nilai >= 85) return "A";
        elseif ($this->nilai >= 70) return "B";
        else return "C";
    }
}

$hasil = mysqli_query($koneksi, "SELECT * FROM siswa");
while ($baris = mysqli_fetch_assoc($hasil)) {
    $siswa = new Siswa($baris["nama"], $baris["nilai"]);
    echo $siswa->nama . " - Kategori " . $siswa->kategori() . "<br>";
}
?>
```

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Buat class `Buku` dengan property judul, penulis, tahunTerbit, dan method `umurBuku()` yang menghitung selisih tahun sekarang (`date("Y")`) dengan tahun terbit. Buat minimal 3 object dan tampilkan info masing-masing.

**Tugas rumah:**
Buat class `ProdukToko` (versi PHP dari latihan Modul 13 Semester 1) dengan property nama, harga, stok, dan method `statusStok()` yang mengembalikan "Habis"/"Hampir Habis"/"Tersedia". Gabungkan dengan data dari tabel database (jika sudah punya tabel produk) atau buat 3 object manual.

## 6. Asesmen Formatif

- [ ] Class dideklarasikan dengan `__construct()` yang mengisi property dengan benar
- [ ] Method diakses dengan `->`, bukan `.` (tidak tertukar dengan sintaks JavaScript)
- [ ] Dapat menjelaskan bahwa OOP PHP dan JavaScript sama secara konsep, berbeda di sintaks kecil

## 7. Tantangan (opsional)

Buat method baru `simpanKeDatabase()` di dalam class `Siswa` yang menjalankan `INSERT` (Modul 21) menggunakan property object itu sendiri — langkah awal menuju pola OOP yang lebih rapi untuk proyek akhir tahun.
