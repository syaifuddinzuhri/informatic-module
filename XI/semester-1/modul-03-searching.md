# Modul 3 — Algoritma Pencarian: Linear Search & Binary Search

**Minggu ke:** 4 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menulis algoritma *linear search* untuk mencari elemen dalam array.
- Menulis algoritma *binary search* untuk mencari elemen dalam array terurut.
- Membandingkan jumlah langkah kedua algoritma pada kasus yang sama.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| Linear search | Mencari elemen dengan memeriksa setiap elemen array satu per satu dari awal |
| Binary search | Mencari elemen dalam array **terurut** dengan berulang kali membagi dua area pencarian |
| Prasyarat data terurut | Binary search hanya bisa dipakai jika array sudah terurut (ascending/descending) |

## 3. Penjelasan

Modul ini menerapkan langsung ide dari Modul 1 (efisiensi) dalam bentuk algoritma nyata yang bisa dikodekan.

**Linear search** — cara paling sederhana, cocok untuk data apa pun (terurut atau tidak):
```javascript
function linearSearch(arr, target) {
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] === target) {
      return i; // ditemukan di indeks i
    }
  }
  return -1; // tidak ditemukan
}

console.log(linearSearch([3, 8, 1, 7, 5], 7)); // 3
```

**Binary search** — jauh lebih cepat, tapi **wajib** array sudah terurut:
```javascript
function binarySearch(arr, target) {
  let kiri = 0;
  let kanan = arr.length - 1;

  while (kiri <= kanan) {
    let tengah = Math.floor((kiri + kanan) / 2);

    if (arr[tengah] === target) {
      return tengah; // ditemukan
    } else if (arr[tengah] < target) {
      kiri = tengah + 1; // buang separuh kiri
    } else {
      kanan = tengah - 1; // buang separuh kanan
    }
  }
  return -1; // tidak ditemukan
}

console.log(binarySearch([1, 3, 5, 7, 8, 9], 7)); // 3
```

Telusuri bersama: mencari `7` pada `[1, 3, 5, 7, 8, 9]` — `tengah` awal adalah indeks 2 (nilai 5), karena `5 < 7`, buang bagian kiri, cari lagi di `[7, 8, 9]`, dst. Tunjukkan bahwa hanya butuh 2 kali pengecekan, dibanding linear search yang butuh 4 kali pengecekan untuk kasus yang sama.

## 4. Contoh

**Menghitung jumlah langkah untuk membandingkan kedua algoritma** (tambahkan counter untuk observasi, bukan bagian "wajib" algoritma):
```javascript
function linearSearchHitung(arr, target) {
  let langkah = 0;
  for (let i = 0; i < arr.length; i++) {
    langkah++;
    if (arr[i] === target) {
      console.log(`Ditemukan setelah ${langkah} langkah`);
      return i;
    }
  }
  console.log(`Tidak ditemukan setelah ${langkah} langkah`);
  return -1;
}
```
Siswa dapat menambahkan counter serupa pada `binarySearch` sebagai latihan, lalu membandingkan hasil counter keduanya pada array besar (misal 50-100 elemen).

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Implementasikan `linearSearch` dan `binarySearch` (array terurut), uji keduanya dengan array 15 angka dan 3 nilai pencarian berbeda (ada yang ditemukan, ada yang tidak).

**Tugas rumah:**
Tambahkan penghitung langkah (seperti contoh di atas) pada kedua fungsi. Uji dengan array berisi 30 angka terurut, bandingkan jumlah langkah linear search vs binary search untuk mencari elemen di posisi awal, tengah, dan akhir array. Tulis kesimpulan singkat dari hasil perbandingan.

## 6. Asesmen Formatif

- [ ] `linearSearch` bekerja benar pada data terurut maupun tidak terurut
- [ ] `binarySearch` bekerja benar HANYA pada data yang sudah terurut, dan siswa memahami mengapa
- [ ] Dapat menjelaskan dengan kalimat sendiri mengapa binary search umumnya lebih cepat

## 7. Tantangan (opsional)

Ubah `binarySearch` menjadi versi **rekursif** (menghubungkan kembali ke Modul 2) — setiap "pemanggilan ulang" mencari pada separuh array yang tersisa, dengan base case saat `kiri > kanan`.
