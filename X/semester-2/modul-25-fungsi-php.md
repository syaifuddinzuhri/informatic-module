# Modul 25 — Fungsi di PHP

**Minggu ke:** 12 (Semester 2) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Mendeklarasikan fungsi PHP dengan parameter dan `return`.
- Memanggil fungsi PHP yang sudah dibuat dari bagian lain program.
- Membandingkan sintaks fungsi PHP dengan JavaScript (Modul 13).

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| `function` | Kata kunci mendeklarasikan fungsi, sama seperti JavaScript |
| Parameter | Sama konsepnya dengan JavaScript — nilai yang dimasukkan saat fungsi dipanggil |
| `return` | Mengembalikan nilai dari fungsi, sama seperti JavaScript |
| Default parameter | Nilai bawaan parameter jika tidak diisi saat pemanggilan fungsi |

## 3. Penjelasan

Fungsi PHP secara konsep **sama persis** dengan fungsi JavaScript (Modul 13) — perbedaan hanya di sintaks kecil (variabel pakai `$`, tidak perlu `let`/`const` di dalam fungsi).

```php
<?php
function hitungLuas($panjang, $lebar) {
    $luas = $panjang * $lebar;
    return $luas;
}

echo hitungLuas(8, 5);  // 40
echo hitungLuas(10, 3); // 30
?>
```

PHP mendukung **default parameter** — fitur yang memudahkan bila parameter sering punya nilai umum:
```php
<?php
function sapa($nama, $sapaan = "Halo") {
    return "$sapaan, $nama!";
}

echo sapa("Budi");          // "Halo, Budi!"
echo sapa("Ani", "Selamat pagi"); // "Selamat pagi, Ani!"
?>
```

## 4. Contoh

**Konversi fungsi kategori nilai (Modul 13) ke PHP:**
```php
<?php
function tentukanKategori($nilai) {
    if ($nilai >= 85) {
        return "A";
    } elseif ($nilai >= 70) {
        return "B";
    } elseif ($nilai >= 55) {
        return "C";
    } else {
        return "D";
    }
}

echo tentukanKategori(90); // A
echo tentukanKategori(60); // C
?>
```

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Konversi fungsi `konversiSuhu(celsius)` (tugas Modul 13) menjadi versi PHP. Panggil fungsi ini minimal 3 kali dengan nilai berbeda, tampilkan hasilnya dengan `echo`.

**Tugas rumah:**
Buat fungsi PHP `cekGenapGanjil($angka)` yang mengembalikan teks `"Genap"` atau `"Ganjil"`. Gunakan fungsi ini di dalam `for` untuk mengecek bilangan 1 sampai 10.

## 6. Asesmen Formatif

- [ ] Fungsi dideklarasikan dengan parameter dan `return` yang tepat
- [ ] Fungsi dipanggil lebih dari sekali dengan nilai berbeda untuk membuktikan reusability
- [ ] Siswa dapat menjelaskan bahwa fungsi PHP dan JavaScript sama secara konsep, berbeda di sintaks kecil

## 7. Tantangan (opsional)

Buat fungsi PHP `hitungFaktorial($n)` (versi PHP dari tantangan Modul 13) menggunakan perulangan `for` di dalam fungsi.
