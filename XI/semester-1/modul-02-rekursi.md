# Modul 2 — Rekursi: Konsep & Contoh Dasar

**Minggu ke:** 3 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menjelaskan konsep rekursi sebagai fungsi yang memanggil dirinya sendiri.
- Mengidentifikasi *base case* (kondisi berhenti) dan *recursive case* dalam sebuah fungsi rekursif.
- Menulis fungsi rekursif sederhana di JavaScript (faktorial, deret Fibonacci).

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| Rekursi | Teknik di mana sebuah fungsi memanggil dirinya sendiri untuk menyelesaikan masalah yang lebih kecil |
| Base case | Kondisi yang menghentikan rekursi (tanpa ini, terjadi rekursi tak berhenti) |
| Recursive case | Bagian fungsi yang memanggil dirinya sendiri dengan input yang "lebih kecil"/lebih dekat ke base case |

## 3. Penjelasan

Rekursi adalah cara berpikir baru: menyelesaikan masalah dengan memecahnya menjadi **versi lebih kecil dari masalah yang sama**, lalu memanggil solusi yang sama untuk versi kecil itu.

Analogi: boneka Matryoshka (boneka bersarang) — untuk membuka boneka terluar, kita buka lapisannya, lalu di dalamnya ada boneka yang sama tapi lebih kecil, dibuka dengan cara yang sama, sampai boneka terkecil (tidak bisa dibuka lagi) — inilah **base case**.

Setiap fungsi rekursif wajib punya dua bagian:
1. **Base case** — kondisi paling sederhana yang jawabannya sudah pasti, TANPA perlu memanggil fungsi lagi.
2. **Recursive case** — memanggil fungsi yang sama dengan input yang lebih kecil/sederhana, mendekati base case.

Tanpa base case yang benar, rekursi akan berjalan **tanpa henti** hingga program crash (mirip infinite loop pada Modul 12 Kelas X, tapi versi rekursi disebut *stack overflow*).

```javascript
function faktorial(n) {
  if (n <= 1) {        // base case
    return 1;
  }
  return n * faktorial(n - 1); // recursive case
}

console.log(faktorial(5)); // 5 * 4 * 3 * 2 * 1 = 120
```

Telusuri manual bersama siswa: `faktorial(5)` memanggil `5 * faktorial(4)`, yang memanggil `4 * faktorial(3)`, dst, sampai `faktorial(1)` mengembalikan `1` — baru semua pemanggilan "dibongkar" balik dari bawah ke atas.

## 4. Contoh

**Deret Fibonacci** (setiap angka adalah jumlah dua angka sebelumnya: 0, 1, 1, 2, 3, 5, 8, ...):
```javascript
function fibonacci(n) {
  if (n <= 1) {          // base case
    return n;
  }
  return fibonacci(n - 1) + fibonacci(n - 2); // recursive case
}

for (let i = 0; i < 8; i++) {
  console.log(fibonacci(i)); // 0 1 1 2 3 5 8 13
}
```

Bandingkan dengan versi perulangan (`for`) yang sudah dikenal dari Kelas X — tunjukkan bahwa masalah yang sama bisa diselesaikan dengan dua pendekatan berbeda (iteratif vs rekursif), dan rekursi kadang menuliskan solusi yang lebih pendek meski secara internal "bekerja lebih keras" (Fibonacci rekursif menghitung ulang banyak nilai yang sama — bisa didiskusikan sebagai contoh kasus rekursi yang kurang efisien, menghubungkan ke Modul 1).

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Buat fungsi rekursif `jumlahSampai(n)` yang menghitung total 1+2+3+...+n. Tentukan base case dan recursive case-nya terlebih dahulu di atas kertas sebelum menulis kode.

**Tugas rumah:**
Buat fungsi rekursif `pangkat(basis, eksponen)` yang menghitung `basis` pangkat `eksponen` (misal `pangkat(2, 5)` = 32), tanpa menggunakan operator `**` bawaan JavaScript.

## 6. Asesmen Formatif

- [ ] Dapat mengidentifikasi base case dan recursive case pada fungsi rekursif yang diberikan
- [ ] Fungsi rekursif yang ditulis berhenti dengan benar (tidak stack overflow)
- [ ] Dapat menelusuri (dry run) secara manual bagaimana sebuah fungsi rekursif "dibongkar" dari pemanggilan terakhir ke awal

## 7. Tantangan (opsional)

Buat fungsi rekursif `jumlahDigit(n)` yang menghitung jumlah semua digit sebuah bilangan (misal `jumlahDigit(1234)` = 1+2+3+4 = 10). Petunjuk base case: bilangan satu digit (n < 10) langsung mengembalikan dirinya sendiri.
