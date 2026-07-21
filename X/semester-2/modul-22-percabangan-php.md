# Modul 22 — Struktur Percabangan di PHP

**Minggu ke:** 9 (Semester 2) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menulis percabangan `if`, `elseif`, `else` di PHP.
- Menulis percabangan `switch` di PHP.
- Membandingkan sintaks percabangan PHP dengan JavaScript (Modul 11) untuk memperkuat pemahaman konsep yang sama di dua bahasa berbeda.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| `if` | Sama seperti JavaScript — menjalankan blok kode jika kondisi `true` |
| `elseif` | **Satu kata**, berbeda dari JavaScript yang menulis `else if` (dua kata terpisah) |
| `else` | Blok kode dijalankan jika semua kondisi di atas `false` |
| `switch` | Sama konsepnya dengan JavaScript, sintaks hampir identik |

## 3. Penjelasan

Konsep percabangan di PHP **identik** dengan JavaScript (Modul 11) — inilah keuntungan mempelajari algoritma dan logika dengan baik sejak Modul 4: begitu paham konsepnya, pindah ke bahasa lain hanya soal menyesuaikan sintaks.

Perbedaan sintaks yang wajib diperhatikan siswa:
- PHP menulis `elseif` (satu kata), JavaScript menulis `else if` (dua kata).
- PHP tidak wajib pakai `===` untuk keketatan tipe seperti kebiasaan di JS, tapi **tetap disarankan** demi konsistensi dan menghindari bug.

```php
<?php
$nilai = 80;

if ($nilai >= 85) {
    echo "Kategori: A";
} elseif ($nilai >= 70) {
    echo "Kategori: B";
} elseif ($nilai >= 55) {
    echo "Kategori: C";
} else {
    echo "Kategori: D";
}
?>
```

`switch` di PHP:
```php
<?php
$hari = 3;

switch ($hari) {
    case 1:
        echo "Senin";
        break;
    case 2:
        echo "Selasa";
        break;
    case 3:
        echo "Rabu";
        break;
    default:
        echo "Hari tidak dikenali";
}
?>
```

## 4. Contoh

**Konversi langsung program kategori nilai dari Modul 11 (JavaScript) ke PHP** — bandingkan berdampingan di kelas untuk menekankan kesamaan logika dan perbedaan sintaks kecil (`else if` vs `elseif`).

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Konversi program "sistem diskon toko" (Modul 11 tugas rumah versi JavaScript) menjadi versi PHP menggunakan `if/elseif/else`. Gunakan variabel `$totalBelanja` yang nilainya ditulis manual dulu di kode (input dari form akan dipelajari di Modul 26).

**Tugas rumah:**
Buat program PHP `switch` untuk menentukan nama bulan dari angka 1-12, termasuk `default` untuk input di luar 1-12.

## 6. Asesmen Formatif

- [ ] Menggunakan `elseif` (bukan `else if`) sesuai sintaks PHP
- [ ] Struktur `switch` menggunakan `break` di setiap case
- [ ] Dapat menjelaskan bahwa logika percabangan PHP dan JavaScript pada dasarnya sama, hanya beda sintaks kecil

## 7. Tantangan (opsional)

Buat program PHP untuk menentukan jenis segitiga (dari tantangan Modul 4), kali ini langsung dalam PHP, membandingkan hasilnya dengan versi pseudocode yang sudah dibuat di awal semester 1.
