# Modul 4 — Penguatan Variabel, Fungsi & Dasar Array

**Minggu ke:** 5 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Mereview dan memperdalam konsep variabel, tipe data, serta fungsi (deklarasi, parameter, `return`) yang sudah dipelajari di Kelas X.
- Menulis fungsi menggunakan sintaks arrow function (`=>`) sebagai alternatif fungsi biasa.
- Menjelaskan konsep scope (jangkauan variabel) di JavaScript.
- Menjelajahi dan mentransformasi array menggunakan `.forEach()` dan `.map()`.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| Variabel | Nama yang menyimpan sebuah nilai dan bisa dipakai/diubah dalam program |
| Fungsi | Blok kode bernama yang bisa dipanggil berulang kali, menerima parameter dan mengembalikan nilai lewat `return` |
| Arrow function | Sintaks penulisan fungsi yang lebih ringkas menggunakan `=>` |
| Scope | Area/jangkauan di mana sebuah variabel bisa diakses dalam kode |
| Callback function | Fungsi yang diberikan sebagai argumen ke fungsi/method lain |
| `.forEach(fungsi)` | Menjalankan sebuah fungsi untuk setiap elemen array |
| `.map(fungsi)` | Membuat array **baru** berisi hasil transformasi tiap elemen |

## 3. Penjelasan

Modul ini menjadi **jembatan** antara materi algoritma (Modul 1-3) dan materi pengolahan data array yang lebih dalam (Modul 5). Sebelum melangkah lebih jauh, kita review dulu dua fondasi paling penting dari Kelas X — **variabel** dan **fungsi** — sekaligus memperdalamnya dengan cara penulisan yang lebih modern.

### 3.1 Review: Variabel & Tipe Data

Variabel adalah "wadah" untuk menyimpan nilai (Kelas X Modul 8):
```javascript
let umur = 16;          // let -> nilai boleh diubah nanti
const namaSekolah = "SMA Negeri 1"; // const -> nilai tetap, tidak boleh diubah
```
Kebiasaan yang terus dipegang: gunakan `const` sebagai **pilihan pertama**, dan pakai `let` **hanya** jika nilainya memang akan berubah (misalnya counter). Tiga tipe data dasar (`number`, `string`, `boolean`, Kelas X Modul 8) tetap jadi fondasi seluruh materi berikutnya.

### 3.2 Review: Fungsi

Fungsi (Kelas X Modul 13) adalah blok kode bernama yang dipanggil ulang tanpa menulis ulang logikanya:
```javascript
function hitungLuas(panjang, lebar) {
  let luas = panjang * lebar;
  return luas;
}

console.log(hitungLuas(8, 5));  // 40
```
Tiga hal yang wajib diingat kembali: **parameter** adalah "variabel sementara" yang diisi saat fungsi dipanggil, `return` mengirim nilai keluar dari fungsi, dan fungsi baru benar-benar berjalan saat **dipanggil**. Yang baru di Kelas XI: fungsi ternyata bisa "diberikan" ke fungsi lain sebagai data (callback) — inilah yang langsung dipraktikkan di bagian 3.4.

### 3.3 Arrow Function & Scope

**Arrow function** adalah bentuk penulisan fungsi yang lebih ringkas, akan sering dipakai sebagai callback:
```javascript
// function biasa (Kelas X)
function tambah(a, b) {
  return a + b;
}

// arrow function — setara persis
const tambah2 = (a, b) => {
  return a + b;
};

// arrow function — versi lebih ringkas (1 baris, return otomatis)
const tambah3 = (a, b) => a + b;
```

**Scope** menjelaskan "wilayah hidup" sebuah variabel:
```javascript
let global = "Saya bisa diakses di mana saja";

function contohScope() {
  let lokal = "Saya hanya hidup di dalam fungsi ini";
  console.log(global); // OK
  console.log(lokal);  // OK, di dalam fungsinya sendiri
}

contohScope();
// console.log(lokal); // ERROR! lokal tidak ada di luar fungsi
```

### 3.4 Menjelajahi Array: `.forEach()` dan `.map()`

Kelas X sudah mengenal `for` untuk menjelajahi array (Modul 15). Dua method berikut menjadi cara yang lebih ringkas untuk pola yang sering dipakai, dan menerima **arrow function** sebagai callback:

```javascript
let nilai = [80, 75, 90, 65, 88];

// forEach — mirip for, jalankan aksi untuk tiap elemen, tanpa hasil baru
nilai.forEach(n => console.log(n));

// map — membuat array BARU berisi hasil transformasi
let nilaiPlus5 = nilai.map(n => n + 5);
console.log(nilaiPlus5); // [85, 80, 95, 70, 93]
```

Modul 5 akan melanjutkan dengan method array lain yang lebih fokus pada **menyaring** dan **mencari** data (`.filter()`, `.find()`, `.some()`, `.every()`) serta **meringkas** data (`.reduce()`).

## 4. Contoh

**Menggabungkan review fungsi + arrow function + `.map()`:**
```javascript
const kategoriNilai = (nilai) => {
  if (nilai >= 85) return "A";
  else if (nilai >= 70) return "B";
  else return "C";
};

let siswa = [
  { nama: "Ani", nilai: 85 },
  { nama: "Budi", nilai: 60 },
  { nama: "Citra", nilai: 92 }
];

let hasil = siswa.map(s => `${s.nama}: ${kategoriNilai(s.nilai)}`);
console.log(hasil); // ["Ani: A", "Budi: C", "Citra: A"]
```

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Tulis ulang 2 fungsi yang sudah dibuat di Kelas X (misal `tentukanKategori`, `konversiSuhu`) menjadi bentuk arrow function — perhatikan parameter dan `return` tetap bekerja sama seperti versi function biasa. Kemudian, diberikan array 8 angka, gunakan `.map()` untuk membuat array baru berisi kuadrat tiap angka.

**Tugas rumah:**
Diberikan array objek "produk" (nama, harga, stok) seperti pada Kelas X Modul 16, gunakan `.forEach()` untuk mencetak ringkasan tiap produk (`"Nama - Rp harga"`), dan `.map()` untuk membuat array baru berisi nama produk saja.

## 6. Asesmen Formatif

- [ ] Dapat menjelaskan kembali kapan memakai `let` vs `const`, dan kapan sebuah fungsi butuh parameter/`return`
- [ ] Dapat menulis arrow function dengan sintaks yang benar (termasuk versi 1 baris tanpa `return` eksplisit)
- [ ] Dapat menjelaskan perbedaan variabel global dan lokal dengan kalimat sendiri
- [ ] Dapat membedakan `.forEach()` (tanpa array baru) dan `.map()` (menghasilkan array baru)

## 7. Tantangan (opsional)

Coba tebak: apa yang terjadi jika ada variabel dengan **nama yang sama** dideklarasikan baik di scope global maupun di dalam sebuah fungsi? Variabel mana yang "dipakai" oleh kode di dalam fungsi? Selain itu, cari tahu (searching singkat): method array apa yang bisa dipakai untuk **menyaring** data berdasarkan kondisi — kita akan pelajari ini secara mendalam di Modul 5.
