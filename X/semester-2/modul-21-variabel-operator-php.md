# Modul 21 — Variabel, Tipe Data, dan Operator di PHP

**Minggu ke:** 8 (Semester 2) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Mendeklarasikan variabel PHP menggunakan tanda `$`.
- Mengidentifikasi tipe data dasar PHP: `int`, `float`, `string`, `boolean`.
- Menggunakan operator aritmatika, perbandingan, dan logika di PHP, serta membandingkannya dengan JavaScript.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| `$namaVariabel` | Cara mendeklarasikan variabel di PHP — selalu diawali tanda dolar `$` |
| `int` | Tipe data bilangan bulat |
| `float` | Tipe data bilangan desimal |
| `string` | Tipe data teks |
| `boolean` | Tipe data benar/salah (`true`/`false`) |
| `.` (titik) | Operator penggabungan teks (concatenation) di PHP, berbeda dari template literal JavaScript |
| `var_dump()` | Fungsi untuk menampilkan nilai beserta tipe datanya |

## 3. Penjelasan

Variabel PHP mirip konsepnya dengan JavaScript (Modul 8) — bedanya secara sintaks **setiap variabel PHP wajib diawali tanda `$`**, dan PHP tidak memakai `let`/`const`.

```php
<?php
$nama = "Sinta";
$umur = 16;
$tinggiBadan = 158.5;
$sudahDaftarUlang = true;

echo $nama;
var_dump($umur); // menampilkan nilai + tipe: int(16)
?>
```

Karena PHP tidak punya template literal backtick seperti JavaScript, penggabungan teks menggunakan **operator titik (`.`)**:
```php
echo "Nama saya " . $nama . ", umur " . $umur . " tahun.";
```
Atau dengan **interpolasi string** (lebih ringkas, mirip template literal), asalkan pakai tanda kutip ganda `" "`:
```php
echo "Nama saya $nama, umur $umur tahun.";
```

Operator aritmatika, perbandingan, dan logika di PHP hampir sama dengan JavaScript:
```php
$a = 10;
$b = 3;
echo $a + $b;   // 13
echo $a % $b;   // 1
var_dump($a > $b);       // bool(true)
var_dump($a > 5 && $b < 5); // bool(true)
```
Perbedaan penting: PHP menggunakan `==` untuk bandingkan nilai dan `===` untuk bandingkan nilai **dan** tipe — sama seperti JavaScript, jadi kebiasaan memakai `===` tetap berlaku.

## 4. Contoh

**Konversi program Modul 9 (operator JavaScript) ke PHP:**
```php
<?php
$panjang = 8;
$lebar = 5;
$luas = $panjang * $lebar;
$keliling = 2 * ($panjang + $lebar);

echo "Luas: $luas <br>";
echo "Keliling: $keliling <br>";
?>
```

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Buat file PHP yang mendeklarasikan variabel nama, umur, kelas, tinggiBadan, sukaOlahraga (5 variabel seperti Modul 8, tapi versi PHP). Tampilkan semuanya dengan `echo` menggunakan interpolasi string, lalu tampilkan tipe data masing-masing dengan `var_dump()`.

**Tugas rumah:**
Buat file PHP yang menghitung total harga belanja: deklarasikan harga barang dan jumlah barang, hitung totalnya, tampilkan dengan format `"Total belanja: Rp <hasil>"` menggunakan operator titik (`.`).

## 6. Asesmen Formatif

- [ ] Semua variabel diawali tanda `$` dengan penamaan yang konsisten
- [ ] Dapat membedakan penggunaan operator titik (`.`) vs interpolasi string (`"$variabel"`)
- [ ] Hasil operator aritmatika/perbandingan sesuai ekspektasi, dicek dengan `echo`/`var_dump`

## 7. Tantangan (opsional)

Bandingkan langsung: tulis ulang program "kalkulator sederhana" dari Modul 14 (versi JavaScript) menjadi versi PHP dengan nilai tetap (belum pakai form/input dinamis — itu akan dipelajari di Modul 26).
