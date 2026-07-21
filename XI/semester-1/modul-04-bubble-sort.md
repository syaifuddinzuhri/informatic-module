# Modul 4 — Algoritma Pengurutan: Bubble Sort

**Minggu ke:** 5 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menjelaskan konsep dasar algoritma pengurutan (sorting).
- Menulis algoritma *bubble sort* untuk mengurutkan array angka.
- Menelusuri (dry run) proses bubble sort langkah demi langkah.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| Sorting | Proses menyusun ulang elemen array menjadi urutan tertentu (menaik/menurun) |
| Bubble sort | Algoritma pengurutan dengan cara membandingkan dan menukar pasangan elemen bersebelahan berulang kali |
| Swap (tukar) | Operasi menukar posisi dua elemen dalam array |

## 3. Penjelasan

Mengapa data perlu diurutkan? Modul 3 sudah menunjukkan binary search butuh data terurut agar bisa bekerja cepat. **Sorting** adalah langkah untuk membuat data terurut dari data acak.

**Bubble sort** adalah algoritma pengurutan paling sederhana untuk dipahami (meski bukan yang paling efisien): bandingkan dua elemen bersebelahan, tukar jika urutannya salah, ulangi dari awal sampai tidak ada lagi yang perlu ditukar. Nama "bubble" (gelembung) karena elemen terbesar perlahan "naik ke permukaan" (bergerak ke posisi akhir) setiap putaran, seperti gelembung udara.

```javascript
function bubbleSort(arr) {
  let n = arr.length;
  for (let i = 0; i < n - 1; i++) {
    for (let j = 0; j < n - 1 - i; j++) {
      if (arr[j] > arr[j + 1]) {
        // tukar arr[j] dan arr[j+1]
        let temp = arr[j];
        arr[j] = arr[j + 1];
        arr[j + 1] = temp;
      }
    }
  }
  return arr;
}

console.log(bubbleSort([5, 2, 8, 1, 9, 3]));
```

Perhatikan pola "tukar dengan variabel bantu (`temp`)" — ini persis konsep "menukar isi dua gelas" yang sudah dipelajari di algoritma sekuensial Kelas X (Modul 3), sekarang diterapkan pada elemen array.

## 4. Contoh

**Telusuri manual bubble sort pada `[5, 2, 8, 1]` (putaran pertama):**
1. Bandingkan 5 dan 2 → tukar → `[2, 5, 8, 1]`
2. Bandingkan 5 dan 8 → tidak ditukar (sudah urut) → `[2, 5, 8, 1]`
3. Bandingkan 8 dan 1 → tukar → `[2, 5, 1, 8]`

Setelah putaran pertama, angka terbesar (8) sudah "naik" ke posisi paling akhir. Putaran berikutnya mengulang proses yang sama pada bagian yang belum pasti urut (`[2, 5, 1]`), dan seterusnya.

Guru dapat mendemonstrasikan ini di papan tulis dengan kartu angka, secara fisik menukar posisi kartu — visualisasi konkret sangat membantu pemahaman algoritma sorting.

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Telusuri manual bubble sort untuk array `[9, 3, 7, 1, 5]` di kertas (tuliskan array setelah setiap penukaran), baru setelah itu implementasikan kodenya dan bandingkan hasil penelusuran manual dengan output program.

**Tugas rumah:**
Modifikasi `bubbleSort` agar bisa mengurutkan dari besar ke kecil (descending), hanya dengan mengubah satu tanda perbandingan.

## 6. Asesmen Formatif

- [ ] Dapat menjelaskan proses bubble sort dengan kalimat sendiri (bandingkan-tukar-ulangi)
- [ ] Dapat menelusuri manual minimal 1 putaran bubble sort dengan benar
- [ ] Kode `bubbleSort` menghasilkan array terurut yang benar untuk berbagai input (termasuk array yang sudah terurut atau berisi angka sama)

## 7. Tantangan (opsional)

Tambahkan "optimasi" sederhana: hentikan bubble sort lebih awal jika dalam satu putaran penuh tidak ada penukaran sama sekali (artinya array sudah terurut, tidak perlu putaran berikutnya). Petunjuk: gunakan variabel boolean penanda apakah ada penukaran di suatu putaran.
