# Modul 9 — Operator di JavaScript & Konversi Algoritma ke Kode

**Minggu ke:** 11 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menggunakan operator aritmatika, perbandingan, dan logika di JavaScript.
- Mengonversi pseudocode yang sudah dibuat di Semester 1 awal (Modul 3-5) menjadi kode JavaScript.
- Menjelaskan urutan pengerjaan operator (operator precedence) dasar.

## 2. Konsep Kunci

| Kategori | Operator | Arti |
|---|---|---|
| Aritmatika | `+ - * / %` | tambah, kurang, kali, bagi, sisa bagi (modulus) |
| Perbandingan | `== === != !== > < >= <=` | membandingkan dua nilai, hasil `true`/`false` |
| Logika | `&& \|\| !` | DAN, ATAU, NOT — menggabungkan/membalik kondisi boolean |
| Penugasan | `= += -= *= /=` | memberi/mengubah nilai variabel |

## 3. Penjelasan

Operator adalah simbol yang "mengubah" atau "membandingkan" nilai. Ini adalah versi kode dari operator yang sudah dipakai di pseudocode (`+`, `MOD`, `SAMA DENGAN`, `DAN`, dst pada Modul 3-5).

Poin penting: `=` (satu sama dengan) berarti **memberi nilai**, sedangkan `===` (tiga sama dengan) berarti **membandingkan apakah sama**. Ini sumber kesalahan paling umum bagi pemula — tekankan perbedaannya dengan contoh langsung.

```javascript
let a = 5;      // memberi nilai 5 ke a
console.log(a === 5); // membandingkan, hasil: true
```

Gunakan `===` (strict equality) bukan `==` sebagai kebiasaan baik, karena `===` membandingkan nilai **dan** tipe data sekaligus, menghindari hasil membingungkan seperti `"5" == 5` yang bernilai `true`.

## 4. Contoh

**Konversi pseudocode Modul 3 (hitung luas & keliling) ke JavaScript:**

Pseudocode:
```
BACA panjang
BACA lebar
luas <- panjang * lebar
keliling <- 2 * (panjang + lebar)
```

JavaScript:
```javascript
let panjang = 8;
let lebar = 5;
let luas = panjang * lebar;
let keliling = 2 * (panjang + lebar);

console.log("Luas:", luas);
console.log("Keliling:", keliling);
```

**Contoh operator perbandingan & logika:**
```javascript
let nilai = 80;
let hadir = true;

console.log(nilai >= 75);              // true
console.log(nilai >= 75 && hadir);     // true (kedua syarat terpenuhi)
console.log(nilai < 60 || !hadir);     // false
```

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Konversi pseudocode Tugas Rumah Modul 3 (konversi Celsius ke Fahrenheit) menjadi kode JavaScript yang benar-benar bisa dijalankan dan menampilkan hasilnya.

**Tugas rumah:**
Buat program JavaScript yang mendeklarasikan dua variabel angka, lalu tampilkan hasil dari operator `+ - * / %` di antara keduanya masing-masing dengan `console.log` yang diberi label jelas (misal `"Hasil bagi: ..."`).

## 6. Asesmen Formatif

- [ ] Dapat membedakan `=` (penugasan) dan `===` (perbandingan) tanpa tertukar
- [ ] Hasil operator aritmatika dan logika sesuai ekspektasi (dicek dengan `console.log`)
- [ ] Berhasil mengonversi pseudocode Modul 3-5 menjadi kode JavaScript yang berjalan tanpa error

## 7. Tantangan (opsional)

Tanpa menjalankan kode dulu, tebak hasil dari `10 % 3` dan `2 + 3 * 4`. Baru setelah itu jalankan di Console untuk mengecek jawaban — diskusikan mengapa perkalian dikerjakan lebih dulu dari penjumlahan.
