# Modul 16 — Objek di JavaScript

**Minggu ke:** 2 (Semester 2) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menjelaskan konsep objek sebagai kumpulan data dengan properti bernama (key-value).
- Membuat, mengakses, dan mengubah properti objek.
- Menggabungkan array dan objek untuk merepresentasikan data yang lebih realistis (misal: daftar siswa dengan beberapa atribut).

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| Objek | Struktur data yang menyimpan data dalam pasangan `key: value` (properti bernama) |
| Properti | Satu pasangan nama-nilai dalam objek, misal `nama: "Budi"` |
| Method (dalam objek) | Fungsi yang disimpan sebagai properti objek |
| Notasi titik | Cara mengakses properti objek: `objek.namaProperti` |

## 3. Penjelasan

Array cocok untuk kumpulan data sejenis (daftar nama, daftar nilai). Tapi bagaimana menyimpan **satu siswa** dengan banyak atribut berbeda (nama, umur, kelas, nilai)? Di sinilah **objek** dipakai — data disimpan dengan nama (key), bukan nomor indeks.

```javascript
let siswa = {
  nama: "Rani",
  umur: 16,
  kelas: "X-1",
  nilaiRataRata: 85
};

console.log(siswa.nama);   // "Rani"
console.log(siswa.kelas);  // "X-1"

siswa.nilaiRataRata = 88;  // mengubah properti
siswa.alamat = "Jl. Merdeka"; // menambah properti baru
```

Objek bisa berisi method (fungsi) sebagai properti:
```javascript
let siswa2 = {
  nama: "Farhan",
  nilai: [80, 90, 75],
  hitungRataRata: function () {
    let total = 0;
    for (let i = 0; i < this.nilai.length; i++) {
      total += this.nilai[i];
    }
    return total / this.nilai.length;
  }
};

console.log(siswa2.hitungRataRata()); // memanggil method
```
`this` di dalam method merujuk ke objek itu sendiri (`siswa2`).

## 4. Contoh

**Menggabungkan array + objek: daftar siswa dalam satu kelas.**
```javascript
let daftarSiswa = [
  { nama: "Ani", nilai: 85 },
  { nama: "Budi", nilai: 70 },
  { nama: "Citra", nilai: 92 }
];

for (let i = 0; i < daftarSiswa.length; i++) {
  console.log(`${daftarSiswa[i].nama}: ${daftarSiswa[i].nilai}`);
}
```
Ini adalah bentuk data yang sangat umum dipakai dalam aplikasi web nyata — array berisi banyak objek, tiap objek merepresentasikan satu "record" (mirip satu baris tabel).

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Buat 1 objek `bukuFavorit` dengan properti: judul, penulis, tahunTerbit, sudahDibaca (boolean). Tampilkan semua properti dengan `console.log` menggunakan template literal.

**Tugas rumah:**
Buat array berisi 4 objek "produk toko" (properti: nama, harga, stok). Gunakan perulangan `for` untuk menampilkan semua produk, dan hitung total nilai seluruh stok (harga × stok, dijumlahkan semua produk).

## 6. Asesmen Formatif

- [ ] Dapat membuat objek dengan properti yang sesuai kebutuhan data
- [ ] Dapat mengakses dan mengubah properti dengan notasi titik
- [ ] Dapat menjelajahi array berisi objek dengan perulangan dan mengakses properti tiap objek dengan benar

## 7. Tantangan (opsional)

Dari array objek "produk toko" pada tugas rumah, buat program yang mencari produk dengan stok paling sedikit (mirip mencari nilai tertinggi/terendah pada Modul 15, tapi kali ini pada properti objek dalam array).
