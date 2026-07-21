# Modul 9 — JSON: Format Data Pertukaran Informasi

**Minggu ke:** 11 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menjelaskan apa itu JSON dan mengapa banyak dipakai untuk pertukaran data di web.
- Mengonversi objek/array JavaScript menjadi teks JSON (`JSON.stringify`) dan sebaliknya (`JSON.parse`).
- Membaca struktur data JSON yang bersarang (nested).

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| JSON (JavaScript Object Notation) | Format teks untuk merepresentasikan data, mirip objek/array JavaScript, dipakai luas untuk pertukaran data antar aplikasi |
| `JSON.stringify()` | Mengonversi objek/array JavaScript menjadi teks JSON |
| `JSON.parse()` | Mengonversi teks JSON menjadi objek/array JavaScript |
| Nested data | Data yang berada di dalam data lain (objek di dalam objek, array di dalam objek, dst) |

## 3. Penjelasan

Sejauh ini objek dan array (Kelas X, Modul 15-16) hanya ada "di dalam kode". Tapi bagaimana caranya dua program berbeda (misalnya browser dan server, atau aplikasi dan API) bertukar data? Mereka butuh format teks standar yang disepakati bersama — inilah **JSON**.

JSON terlihat sangat mirip objek/array JavaScript, tapi sebenarnya adalah **teks murni** (string), dengan aturan lebih ketat: semua nama properti wajib pakai tanda kutip ganda.

```javascript
let siswa = { nama: "Rani", umur: 16, aktif: true };

let teksJSON = JSON.stringify(siswa);
console.log(teksJSON); // '{"nama":"Rani","umur":16,"aktif":true}'
console.log(typeof teksJSON); // "string" — ini teks biasa, bukan objek lagi!

let objekKembali = JSON.parse(teksJSON);
console.log(objekKembali.nama); // "Rani" — sudah jadi objek lagi, bisa diakses .nama
```

Data JSON sering **bersarang** — array berisi objek, objek berisi array, dst (mirip konsep array-of-objects Kelas X Modul 16, tapi lebih dalam):

```javascript
let dataSekolah = {
  namaSekolah: "SMA Negeri 1",
  siswa: [
    { nama: "Ani", nilai: [85, 90, 78] },
    { nama: "Budi", nilai: [70, 65, 80] }
  ]
};

console.log(dataSekolah.siswa[0].nama);       // "Ani"
console.log(dataSekolah.siswa[0].nilai[1]);   // 90
console.log(dataSekolah.siswa[1].nilai.length); // 3
```

Modul ini menjadi bekal penting untuk Modul 11-12 (Fetch API) — hampir semua data yang diambil dari API di internet berformat JSON.

## 4. Contoh

**Kasus: menyimpan dan memuat ulang data sederhana (simulasi tanpa localStorage dulu, murni latihan konversi):**
```javascript
let keranjangBelanja = [
  { nama: "Buku Tulis", harga: 5000, jumlah: 3 },
  { nama: "Pensil", harga: 2000, jumlah: 5 }
];

let teksTersimpan = JSON.stringify(keranjangBelanja);
console.log("Data tersimpan sebagai teks:", teksTersimpan);

let keranjangDimuatUlang = JSON.parse(teksTersimpan);
let totalHarga = keranjangDimuatUlang.reduce((total, item) => total + item.harga * item.jumlah, 0);
console.log("Total belanja:", totalHarga);
```

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Buat objek "profil siswa" bersarang (nama, kelas, dan array nilai 3 mata pelajaran). Ubah menjadi JSON dengan `JSON.stringify()`, tampilkan teksnya, lalu ubah kembali menjadi objek dengan `JSON.parse()` dan akses beberapa propertinya.

**Tugas rumah:**
Diberikan (oleh guru atau ditulis manual) sebuah teks JSON berisi array 3-4 objek "buku" (judul, penulis, tahun), gunakan `JSON.parse()` lalu tampilkan daftar judul buku menggunakan `.map()` (Modul 7).

## 6. Asesmen Formatif

- [ ] Dapat menjelaskan bahwa hasil `JSON.stringify()` adalah string, bukan objek
- [ ] Dapat mengakses data pada struktur JSON/objek yang bersarang (lebih dari 1 level)
- [ ] Tidak tertukar antara `JSON.stringify()` (objek → teks) dan `JSON.parse()` (teks → objek)

## 7. Tantangan (opsional)

Coba `JSON.stringify()` sebuah objek yang berisi sebuah fungsi sebagai salah satu propertinya. Amati apa yang terjadi pada properti fungsi tersebut di hasil JSON — diskusikan mengapa itu terjadi (JSON hanya bisa merepresentasikan data, bukan kode/fungsi).
