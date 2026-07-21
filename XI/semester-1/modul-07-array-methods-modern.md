# Modul 7 — Array Methods Modern: map, filter, reduce, forEach

**Minggu ke:** 9 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menggunakan `.forEach()` sebagai alternatif `for` untuk menjelajahi array.
- Menggunakan `.map()` untuk membuat array baru hasil transformasi.
- Menggunakan `.filter()` untuk menyaring array dan `.reduce()` untuk meringkas array menjadi satu nilai.

## 2. Konsep Kunci

| Method | Fungsi |
|---|---|
| `.forEach(fungsi)` | Menjalankan sebuah fungsi untuk setiap elemen array (mirip `for`, tanpa mengembalikan array baru) |
| `.map(fungsi)` | Membuat array **baru** berisi hasil transformasi tiap elemen |
| `.filter(fungsi)` | Membuat array **baru** berisi elemen yang lolos suatu kondisi |
| `.reduce(fungsi, nilaiAwal)` | Meringkas seluruh elemen array menjadi satu nilai (misal total, rata-rata) |
| Callback function | Fungsi yang diberikan sebagai argumen ke fungsi/method lain |

## 3. Penjelasan

Kelas X sudah mengenal `for` untuk menjelajahi array (Modul 15). JavaScript modern menyediakan method yang lebih ringkas dan ekspresif untuk pola-pola yang sering dipakai. Method-method ini menerima **fungsi** sebagai argumen (disebut *callback function*) — konsep baru yang penting: fungsi bisa "diberikan" ke fungsi lain sebagai data.

```javascript
let nilai = [80, 75, 90, 65, 88];

// forEach — mirip for, jalankan aksi untuk tiap elemen
nilai.forEach(function (n) {
  console.log(n);
});

// map — array baru berisi hasil transformasi
let nilaiPlus5 = nilai.map(function (n) {
  return n + 5;
});
console.log(nilaiPlus5); // [85, 80, 95, 70, 93]

// filter — array baru berisi elemen yang lolos kondisi
let nilaiLulus = nilai.filter(function (n) {
  return n >= 75;
});
console.log(nilaiLulus); // [80, 75, 90, 88]

// reduce — meringkas jadi satu nilai (di sini: total)
let total = nilai.reduce(function (akumulator, n) {
  return akumulator + n;
}, 0);
console.log(total); // 398
```

Perbandingan dengan cara lama (Kelas X, `for`):
```javascript
// cara lama
let hasil = [];
for (let i = 0; i < nilai.length; i++) {
  if (nilai[i] >= 75) {
    hasil.push(nilai[i]);
  }
}

// cara modern — lebih ringkas, maksud kode lebih jelas
let hasilBaru = nilai.filter(function (n) { return n >= 75; });
```

## 4. Contoh

**Menggabungkan `.filter()` dan `.map()` — pola umum "ambil-lalu-ubah":**
```javascript
let siswa = [
  { nama: "Ani", nilai: 85 },
  { nama: "Budi", nilai: 60 },
  { nama: "Citra", nilai: 92 }
];

let namaSiswaLulus = siswa
  .filter(function (s) { return s.nilai >= 75; })
  .map(function (s) { return s.nama; });

console.log(namaSiswaLulus); // ["Ani", "Citra"]
```

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Diberikan array 8 angka, gunakan `.map()` untuk membuat array baru berisi kuadrat tiap angka, lalu gunakan `.filter()` untuk mengambil angka genap saja dari array asli.

**Tugas rumah:**
Diberikan array objek "produk" (nama, harga, stok) seperti pada Kelas X Modul 16, gunakan `.reduce()` untuk menghitung total nilai seluruh stok (harga × stok, dijumlahkan semua produk) — bandingkan hasilnya dengan cara `for` yang sudah dibuat di Kelas X.

## 6. Asesmen Formatif

- [ ] Dapat memilih method yang tepat sesuai kebutuhan (`map` untuk transformasi, `filter` untuk penyaringan, `reduce` untuk peringkasan)
- [ ] Callback function ditulis dengan `return` yang sesuai konteks (map/filter wajib return, forEach tidak perlu)
- [ ] Dapat menjelaskan bahwa `map`/`filter` menghasilkan array baru, tidak mengubah array asli

## 7. Tantangan (opsional)

Tulis ulang salah satu latihan Kelas X (misal mencari nilai tertinggi dari array, Modul 15) menggunakan `.reduce()` alih-alih `for`.
