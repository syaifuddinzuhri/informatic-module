# Modul 8 — Fungsi Lanjutan: Arrow Function & Scope

**Minggu ke:** 10 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menulis fungsi menggunakan sintaks arrow function (`=>`).
- Menjelaskan konsep scope (jangkauan variabel) di JavaScript.
- Menyederhanakan penggunaan `.map()`/`.filter()`/`.reduce()` (Modul 7) menggunakan arrow function.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| Arrow function | Sintaks penulisan fungsi yang lebih ringkas menggunakan `=>` |
| Scope | Area/jangkauan di mana sebuah variabel bisa diakses dalam kode |
| Global scope | Variabel yang bisa diakses dari mana saja dalam program |
| Local scope | Variabel yang hanya bisa diakses di dalam blok/fungsi tempat ia dideklarasikan |

## 3. Penjelasan

**Arrow function** adalah cara lebih ringkas menulis fungsi, sangat sering dipakai sebagai callback (Modul 7):

```javascript
// function biasa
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

Menerapkan arrow function pada method array (Modul 7) membuat kode jauh lebih ringkas:
```javascript
let nilai = [80, 75, 90, 65];

// versi function biasa
let hasilA = nilai.filter(function (n) { return n >= 75; });

// versi arrow function
let hasilB = nilai.filter(n => n >= 75);
```

**Scope** menjelaskan "wilayah hidup" sebuah variabel:
```javascript
let global = "Saya bisa diakses di mana saja";

function contohScope() {
  let lokal = "Saya hanya hidup di dalam fungsi ini";
  console.log(global); // OK, bisa akses variabel global
  console.log(lokal);  // OK, di dalam fungsinya sendiri
}

contohScope();
console.log(global); // OK
// console.log(lokal); // ERROR! lokal tidak ada di luar fungsi
```
Konsep scope penting dipahami agar siswa tidak bingung saat suatu variabel "tidak dikenali" (`is not defined`) — biasanya karena mencoba mengakses variabel lokal dari luar jangkauannya.

## 4. Contoh

**Menyederhanakan proyek Modul 7 dengan arrow function:**
```javascript
let siswa = [
  { nama: "Ani", nilai: 85 },
  { nama: "Budi", nilai: 60 },
  { nama: "Citra", nilai: 92 }
];

let namaSiswaLulus = siswa
  .filter(s => s.nilai >= 75)
  .map(s => s.nama);

console.log(namaSiswaLulus); // ["Ani", "Citra"]
```

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Tulis ulang 3 fungsi yang sudah dibuat di Kelas X (misal `tentukanKategori`, `konversiSuhu`, `cekGenapGanjil`) menjadi bentuk arrow function.

**Tugas rumah:**
Buat program kecil yang menunjukkan kesalahan scope dengan sengaja (mendeklarasikan variabel di dalam fungsi lalu mencoba mengaksesnya di luar), tangkap error-nya, lalu jelaskan dengan komentar mengapa error itu terjadi dan bagaimana cara memperbaikinya.

## 6. Asesmen Formatif

- [ ] Dapat menulis arrow function dengan sintaks yang benar (termasuk versi 1 baris tanpa `return` eksplisit)
- [ ] Dapat menjelaskan perbedaan variabel global dan lokal dengan kalimat sendiri
- [ ] Menggunakan arrow function secara tepat sebagai callback pada `map`/`filter`/`reduce`

## 7. Tantangan (opsional)

Cari tahu (eksperimen singkat): apa yang terjadi jika ada variabel dengan **nama yang sama** dideklarasikan baik di scope global maupun di dalam sebuah fungsi? Variabel mana yang "dipakai" oleh kode di dalam fungsi?
