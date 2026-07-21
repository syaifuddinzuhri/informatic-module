# Modul 23 — Struktur Perulangan di PHP

**Minggu ke:** 10 (Semester 2) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menulis perulangan `for`, `while`, dan `foreach` di PHP.
- Menjelaskan kapan `foreach` lebih tepat dipakai dibanding `for`.
- Mengonversi program perulangan JavaScript (Modul 12) menjadi versi PHP.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| `for` | Sama sintaksnya dengan JavaScript: `for ($i = 1; $i <= 5; $i++)` |
| `while` | Sama konsepnya dengan JavaScript — mengecek kondisi dulu sebelum menjalankan blok |
| `foreach` | Perulangan khusus PHP untuk menjelajahi array **tanpa perlu indeks manual** |

## 3. Penjelasan

`for` dan `while` di PHP praktis identik dengan JavaScript, hanya variabel diawali `$`:
```php
<?php
for ($i = 1; $i <= 5; $i++) {
    echo $i . "<br>";
}
?>
```

PHP punya tambahan `foreach` yang sangat memudahkan saat menjelajahi array — tidak perlu menulis `$array[$i]` dan mengelola indeks secara manual:
```php
<?php
$namaSiswa = ["Ani", "Budi", "Citra"];

foreach ($namaSiswa as $nama) {
    echo $nama . "<br>";
}
?>
```
Bandingkan dengan cara `for` biasa yang lebih panjang:
```php
for ($i = 0; $i < count($namaSiswa); $i++) {
    echo $namaSiswa[$i] . "<br>";
}
```
`foreach` dipakai ketika kita **hanya butuh isi elemen**, tidak butuh nomor indeksnya. Jika butuh indeks juga, PHP menyediakan `foreach ($array as $index => $nilai)`.

## 4. Contoh

**Konversi program tabel perkalian (Modul 12) ke PHP:**
```php
<?php
$n = 7;
for ($i = 1; $i <= 10; $i++) {
    echo "$n x $i = " . ($n * $i) . "<br>";
}
?>
```

**Contoh `foreach` dengan indeks:**
```php
<?php
$buah = ["Apel", "Jeruk", "Mangga"];

foreach ($buah as $index => $namaBuah) {
    echo "Buah ke-" . ($index + 1) . ": $namaBuah <br>";
}
?>
```

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Buat array PHP berisi 5 nama kota. Tampilkan menggunakan `foreach`, lalu tampilkan ulang menggunakan `for` biasa (dengan `count()`) — bandingkan mana yang lebih ringkas ditulis.

**Tugas rumah:**
Konversi program FPB (dari tantangan Modul 12) menjadi versi PHP menggunakan `while`.

## 6. Asesmen Formatif

- [ ] Memilih `foreach` saat menjelajahi array (lebih idiomatis daripada `for` manual)
- [ ] `for`/`while` di PHP tidak mengalami infinite loop (kondisi berhenti pasti tercapai)
- [ ] Dapat menjelaskan perbedaan `foreach` biasa vs `foreach ... as $index => $nilai`

## 7. Tantangan (opsional)

Buat program PHP dengan `for` bersarang untuk mencetak pola segitiga bintang (sama seperti tantangan Modul 12, kali ini dalam PHP).
