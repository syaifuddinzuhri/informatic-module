# Modul 5 — Algoritma Pengurutan: Selection Sort & Insertion Sort

**Minggu ke:** 6 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menulis algoritma *selection sort* untuk mengurutkan array.
- Menulis algoritma *insertion sort* untuk mengurutkan array.
- Membandingkan cara kerja bubble sort, selection sort, dan insertion sort.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| Selection sort | Algoritma pengurutan dengan cara berulang kali mencari elemen terkecil dan menempatkannya di posisi yang tepat |
| Insertion sort | Algoritma pengurutan dengan cara mengambil elemen satu per satu dan "menyisipkannya" ke posisi yang tepat di bagian yang sudah terurut |

## 3. Penjelasan

**Selection sort** — mirip cara manusia mengurutkan kartu remi: cari kartu terkecil di antara sisa kartu, taruh di posisi paling depan, ulangi untuk sisa kartu yang belum diurutkan.

```javascript
function selectionSort(arr) {
  let n = arr.length;
  for (let i = 0; i < n - 1; i++) {
    let indeksMin = i;
    for (let j = i + 1; j < n; j++) {
      if (arr[j] < arr[indeksMin]) {
        indeksMin = j;
      }
    }
    // tukar elemen ke-i dengan elemen terkecil yang ditemukan
    let temp = arr[i];
    arr[i] = arr[indeksMin];
    arr[indeksMin] = temp;
  }
  return arr;
}
```

**Insertion sort** — mirip cara pemain kartu menyusun kartu di tangan: ambil kartu baru satu per satu, sisipkan ke posisi yang benar di antara kartu yang sudah tersusun rapi.

```javascript
function insertionSort(arr) {
  for (let i = 1; i < arr.length; i++) {
    let current = arr[i];
    let j = i - 1;

    while (j >= 0 && arr[j] > current) {
      arr[j + 1] = arr[j]; // geser elemen ke kanan
      j--;
    }
    arr[j + 1] = current; // sisipkan di posisi yang tepat
  }
  return arr;
}
```

Perbandingan singkat untuk didiskusikan di kelas:
- **Bubble sort**: menukar pasangan bersebelahan berulang kali.
- **Selection sort**: mencari elemen terkecil lalu menempatkannya, sedikit lebih efisien dari bubble sort untuk jumlah penukaran.
- **Insertion sort**: menyisipkan elemen ke posisi tepat, sangat efisien jika data sudah "hampir terurut".

## 4. Contoh

**Telusuri manual selection sort pada `[5, 2, 8, 1]`:**
1. Cari elemen terkecil di seluruh array → 1 (indeks 3) → tukar dengan indeks 0 → `[1, 2, 8, 5]`
2. Cari elemen terkecil mulai indeks 1 → 2 (sudah di posisi benar) → `[1, 2, 8, 5]`
3. Cari elemen terkecil mulai indeks 2 → 5 (indeks 3) → tukar dengan indeks 2 → `[1, 2, 5, 8]`

Guru dapat meminta siswa menelusuri insertion sort dengan array yang sama sebagai perbandingan langsung proses keduanya.

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Implementasikan `selectionSort` dan `insertionSort`, uji dengan array yang sama yang dipakai pada Modul 4 (bubble sort) untuk memastikan ketiganya menghasilkan output identik meski prosesnya berbeda.

**Tugas rumah:**
Buat tabel perbandingan (boleh manual di kertas atau diketik) berisi: nama algoritma, cara kerja singkat (1 kalimat), dan kapan algoritma tersebut terasa "masuk akal" dipakai (misal: insertion sort untuk data yang hampir terurut).

## 6. Asesmen Formatif

- [ ] `selectionSort` dan `insertionSort` menghasilkan array terurut yang benar
- [ ] Dapat menjelaskan perbedaan cara kerja ketiga algoritma sorting (bubble, selection, insertion) dengan kalimat sendiri
- [ ] Dapat menelusuri manual minimal 2 langkah dari salah satu algoritma dengan benar

## 7. Tantangan (opsional)

Tambahkan penghitung jumlah operasi "swap"/"geser" pada ketiga algoritma sorting (bubble, selection, insertion), lalu bandingkan jumlahnya untuk array acak sedang (10-15 elemen) dan array yang hampir terurut. Amati algoritma mana yang paling "hemat" pada tiap kondisi.
