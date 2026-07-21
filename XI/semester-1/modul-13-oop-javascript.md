# Modul 13 — Pengantar OOP di JavaScript: Class & Object

**Minggu ke:** 15 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menjelaskan konsep dasar pemrograman berorientasi objek (OOP): class, object, property, method.
- Mendeklarasikan class JavaScript dengan constructor dan method.
- Membuat beberapa object (instance) dari satu class yang sama.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| Class | "Cetakan"/blueprint untuk membuat objek dengan struktur dan perilaku yang sama |
| Object/Instance | Objek nyata yang dibuat berdasarkan sebuah class |
| Constructor | Method khusus yang dijalankan otomatis saat objek baru dibuat, biasa dipakai mengisi nilai awal properti |
| Property | Data yang dimiliki objek (setara "atribut") |
| Method | Fungsi yang dimiliki objek (perilaku/aksi yang bisa dilakukan objek) |

## 3. Penjelasan

Kelas X sudah mengenal objek (Modul 16) yang dibuat langsung dengan `{ }`. Tapi bagaimana jika kita perlu membuat **banyak objek dengan struktur yang sama**, misalnya data 30 siswa yang semuanya punya properti nama, kelas, nilai, dan method `hitungRataRata()`? Menulis ulang struktur yang sama 30 kali sangat tidak efisien — di sinilah **class** berguna sebagai "cetakan".

```javascript
class Siswa {
  constructor(nama, kelas, nilai) {
    this.nama = nama;
    this.kelas = kelas;
    this.nilai = nilai; // array nilai
  }

  hitungRataRata() {
    let total = this.nilai.reduce((a, b) => a + b, 0);
    return total / this.nilai.length;
  }

  info() {
    return `${this.nama} (${this.kelas}) - rata-rata: ${this.hitungRataRata()}`;
  }
}

let siswa1 = new Siswa("Ani", "XI-1", [85, 90, 78]);
let siswa2 = new Siswa("Budi", "XI-1", [70, 65, 80]);

console.log(siswa1.info());
console.log(siswa2.info());
console.log(siswa1.hitungRataRata());
```

Poin penting untuk siswa:
- `class Siswa { ... }` mendefinisikan **cetakan**, belum membuat objek apa pun.
- `constructor(...)` dijalankan otomatis setiap kali `new Siswa(...)` dipanggil — mirip fungsi yang "mengisi data awal".
- `this` merujuk ke objek yang sedang dibuat/dipakai (sudah disinggung sekilas di Kelas X Modul 16, sekarang dipakai lebih konsisten).
- Setiap `new Siswa(...)` menghasilkan objek **independen** — `siswa1` dan `siswa2` punya data masing-masing, meski dibuat dari class yang sama.

## 4. Contoh

**Class dengan beberapa method, menggabungkan konsep percabangan (Kelas X Modul 11):**
```javascript
class ProdukToko {
  constructor(nama, harga, stok) {
    this.nama = nama;
    this.harga = harga;
    this.stok = stok;
  }

  statusStok() {
    if (this.stok === 0) {
      return "Habis";
    } else if (this.stok < 5) {
      return "Hampir Habis";
    } else {
      return "Tersedia";
    }
  }
}

let produk1 = new ProdukToko("Buku Tulis", 5000, 20);
let produk2 = new ProdukToko("Pensil", 2000, 3);

console.log(`${produk1.nama}: ${produk1.statusStok()}`); // Tersedia
console.log(`${produk2.nama}: ${produk2.statusStok()}`); // Hampir Habis
```

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Buat class `Buku` dengan properti judul, penulis, tahunTerbit, dan method `info()` yang mengembalikan teks ringkasan buku. Buat minimal 3 objek dari class ini dan tampilkan info masing-masing.

**Tugas rumah:**
Buat class `Karyawan` dengan properti nama, gajiPokok, dan lembur (jam). Buat method `hitungGaji()` yang menghitung gaji total (gajiPokok + lembur × 50000 per jam). Buat minimal 3 objek karyawan dengan data berbeda dan tampilkan gaji masing-masing.

## 6. Asesmen Formatif

- [ ] Class dideklarasikan dengan constructor yang mengisi properti dengan benar
- [ ] Minimal 1 method (selain constructor) dibuat dan dipakai secara bermakna
- [ ] Beberapa objek dibuat dari class yang sama dan terbukti punya data independen (mengubah satu objek tidak memengaruhi objek lain)

## 7. Tantangan (opsional)

Tambahkan method `tambahLembur(jam)` pada class `Karyawan` yang menambah nilai properti `lembur` milik objek tersebut (`this.lembur += jam`). Uji bahwa method ini benar-benar mengubah data objek, bukan hanya mengembalikan nilai baru tanpa menyimpannya.
