# Modul 24 — Array di PHP

**Minggu ke:** 11 (Semester 2) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Membuat dan mengakses indexed array di PHP.
- Membuat dan mengakses associative array (array dengan key bernama, mirip objek JavaScript).
- Menggunakan fungsi array bawaan PHP yang umum: `count()`, `array_push()`, `sort()`.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| Indexed array | Array dengan indeks angka otomatis (0, 1, 2, ...), sama seperti array JavaScript |
| Associative array | Array dengan key bernama sendiri (`"nama" => "Budi"`), mirip konsep objek di JavaScript |
| `count()` | Fungsi menghitung jumlah elemen array (setara `.length` di JavaScript) |
| `array_push()` | Menambah elemen ke akhir array (setara `.push()`) |
| `sort()` | Mengurutkan elemen array |

## 3. Penjelasan

PHP hanya punya **satu jenis array**, tapi bisa dipakai dengan dua cara berbeda:

**Indexed array** (setara array JavaScript, Modul 15):
```php
<?php
$namaSiswa = ["Ani", "Budi", "Citra"];
echo $namaSiswa[0]; // "Ani"
echo count($namaSiswa); // 3
array_push($namaSiswa, "Dewi");
?>
```

**Associative array** (setara objek JavaScript, Modul 16) — memakai key bernama, bukan angka:
```php
<?php
$siswa = [
    "nama" => "Rani",
    "umur" => 16,
    "kelas" => "X-1"
];

echo $siswa["nama"]; // "Rani"
echo $siswa["kelas"]; // "X-1"
$siswa["nilai"] = 88; // menambah key baru
?>
```

Menjelajahi associative array dengan `foreach`:
```php
foreach ($siswa as $key => $value) {
    echo "$key: $value <br>";
}
```

Array bisa juga berisi associative array lain (mirip array of objects di JavaScript, Modul 16):
```php
<?php
$daftarSiswa = [
    ["nama" => "Ani", "nilai" => 85],
    ["nama" => "Budi", "nilai" => 70],
    ["nama" => "Citra", "nilai" => 92]
];

foreach ($daftarSiswa as $s) {
    echo $s["nama"] . ": " . $s["nilai"] . "<br>";
}
?>
```

## 4. Contoh

**Konversi program rata-rata nilai (Modul 15) ke PHP:**
```php
<?php
$nilai = [80, 75, 90, 65, 88];
$total = 0;

foreach ($nilai as $n) {
    $total += $n;
}

$rataRata = $total / count($nilai);
echo "Rata-rata nilai: $rataRata";
?>
```

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Buat associative array untuk data 1 buku (judul, penulis, tahunTerbit) — versi PHP dari tugas Modul 16. Tampilkan semua propertinya dengan `foreach`.

**Tugas rumah:**
Buat array berisi beberapa associative array "produk toko" (nama, harga, stok) — versi PHP dari tugas Modul 16. Hitung total nilai seluruh stok menggunakan `foreach`.

## 6. Asesmen Formatif

- [ ] Dapat membedakan kapan memakai indexed array vs associative array sesuai kebutuhan data
- [ ] `foreach ... as $key => $value` digunakan dengan benar untuk associative array
- [ ] Fungsi bawaan (`count`, `array_push`) digunakan sesuai kebutuhan, bukan menghitung manual

## 7. Tantangan (opsional)

Gunakan fungsi `sort()` untuk mengurutkan array nilai dari kecil ke besar, lalu `rsort()` untuk urutan besar ke kecil. Amati dan jelaskan perbedaannya.
