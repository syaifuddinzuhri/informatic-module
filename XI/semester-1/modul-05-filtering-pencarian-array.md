# Modul 5 — Filtering & Pencarian Data dengan Array Methods

**Minggu ke:** 6 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menggunakan `.filter()` untuk menyaring array berdasarkan suatu kondisi.
- Menggunakan `.find()` untuk mencari elemen pertama yang cocok, serta `.some()`/`.every()` untuk mengecek keberadaan/kesesuaian data.
- Menggunakan `.reduce()` untuk meringkas array menjadi satu nilai (total, rata-rata, nilai maksimum).
- Menghubungkan konsep pencarian manual (Modul 3) dengan pendekatan array method modern.

## 2. Konsep Kunci

| Method | Fungsi |
|---|---|
| `.filter(fungsi)` | Membuat array **baru** berisi semua elemen yang lolos suatu kondisi |
| `.find(fungsi)` | Mengembalikan elemen **pertama** yang cocok dengan kondisi (atau `undefined` jika tidak ada) |
| `.some(fungsi)` | Mengembalikan `true` jika **minimal satu** elemen memenuhi kondisi |
| `.every(fungsi)` | Mengembalikan `true` hanya jika **semua** elemen memenuhi kondisi |
| `.reduce(fungsi, nilaiAwal)` | Meringkas seluruh elemen array menjadi satu nilai (total, rata-rata, dst) |

## 3. Penjelasan

Modul 3 mengajarkan **linear search** dan **binary search** — mencari data dengan menulis sendiri perulangan dan pengecekan kondisi langkah demi langkah. Sekarang kita mempelajari cara yang lebih ringkas: JavaScript sudah menyediakan method siap pakai untuk pola pencarian dan penyaringan yang paling umum, terutama pada array berisi objek (data yang lebih realistis, seperti daftar siswa atau produk).

### 3.1 `.filter()` — Menyaring Banyak Data Sekaligus

```javascript
let siswa = [
  { nama: "Ani", nilai: 85 },
  { nama: "Budi", nilai: 60 },
  { nama: "Citra", nilai: 92 }
];

let siswaLulus = siswa.filter(s => s.nilai >= 75);
console.log(siswaLulus); // [{nama:"Ani",...}, {nama:"Citra",...}]
```
`.filter()` selalu mengembalikan **array baru** — bisa berisi banyak elemen, sedikit elemen, atau bahkan kosong jika tidak ada yang cocok.

### 3.2 `.find()` — Mencari Satu Data Spesifik

Ini adalah versi "modern" dari **linear search** (Modul 3): mencari satu elemen tertentu, tapi berhenti begitu ketemu.
```javascript
let ditemukan = siswa.find(s => s.nama === "Budi");
console.log(ditemukan); // {nama: "Budi", nilai: 60}

let tidakAda = siswa.find(s => s.nama === "Dewi");
console.log(tidakAda); // undefined
```

### 3.3 `.some()` dan `.every()` — Mengecek Kondisi

```javascript
let adaYangTidakLulus = siswa.some(s => s.nilai < 75);
console.log(adaYangTidakLulus); // true (Budi < 75)

let semuaLulus = siswa.every(s => s.nilai >= 75);
console.log(semuaLulus); // false (karena Budi belum lulus)
```
`.some()` menjawab pertanyaan "apakah **ada** yang...?", sedangkan `.every()` menjawab "apakah **semua**...?" — keduanya selalu mengembalikan `true`/`false`.

### 3.4 `.reduce()` — Meringkas Menjadi Satu Nilai

```javascript
let totalNilai = siswa.reduce((total, s) => total + s.nilai, 0);
console.log(totalNilai); // 237

let rataRata = totalNilai / siswa.length;
console.log(rataRata); // 79
```

## 4. Contoh

**Menggabungkan beberapa method sekaligus (pola umum "saring lalu ubah", diperkuat dari Modul 4):**
```javascript
let produk = [
  { nama: "Buku Tulis", harga: 5000, stok: 20 },
  { nama: "Pensil", harga: 2000, stok: 0 },
  { nama: "Penghapus", harga: 3000, stok: 8 }
];

// cari produk yang habis stoknya
let produkHabis = produk.find(p => p.stok === 0);
console.log(produkHabis); // {nama: "Pensil", ...}

// cek apakah ada produk yang stoknya habis
console.log(produk.some(p => p.stok === 0)); // true

// hitung total nilai seluruh stok yang tersedia
let totalNilaiStok = produk
  .filter(p => p.stok > 0)
  .reduce((total, p) => total + p.harga * p.stok, 0);
console.log(totalNilaiStok);
```

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Diberikan array 6 objek siswa (nama, nilai), gunakan: `.filter()` untuk menampilkan siswa dengan nilai < 60, `.find()` untuk mencari siswa dengan nama tertentu, dan `.some()` untuk mengecek apakah ada siswa dengan nilai sempurna (100).

**Tugas rumah:**
Menggunakan array objek "produk" dari Modul 4 (tugas rumah), gunakan `.every()` untuk mengecek apakah semua produk memiliki stok lebih dari 0, dan `.reduce()` untuk mencari harga produk **termahal** (petunjuk: bandingkan `akumulator` dengan harga tiap produk, kembalikan yang lebih besar).

## 6. Asesmen Formatif

- [ ] Dapat memilih method yang tepat sesuai kebutuhan (`filter` untuk banyak data, `find` untuk satu data, `some`/`every` untuk mengecek kondisi, `reduce` untuk meringkas)
- [ ] Dapat menjelaskan hubungan antara `.find()` dan konsep linear search (Modul 3) dengan kalimat sendiri
- [ ] `.reduce()` digunakan dengan nilai awal (`nilaiAwal`) yang sesuai konteks (0 untuk total, atau elemen pertama untuk mencari maksimum)

## 7. Tantangan (opsional)

Gunakan `.reduce()` untuk mencari siswa dengan nilai **tertinggi** dari array (bukan sekadar menjumlahkan) — petunjuk: bandingkan nilai objek `akumulator` dengan objek yang sedang diperiksa, kembalikan objek yang nilainya lebih besar.
