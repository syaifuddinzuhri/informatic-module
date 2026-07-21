# Modul 12 — Struktur Perulangan di JavaScript

**Minggu ke:** 14 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menulis perulangan `for` untuk jumlah pengulangan yang pasti.
- Menulis perulangan `while` dan `do...while` untuk pengulangan berbasis kondisi.
- Mengonversi pseudocode perulangan (Modul 5) menjadi kode JavaScript.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| `for` | Perulangan dengan struktur (inisialisasi; kondisi; perubahan), cocok untuk jumlah pasti |
| `while` | Perulangan yang mengecek kondisi dulu sebelum menjalankan blok kode |
| `do...while` | Perulangan yang menjalankan blok kode dulu, baru mengecek kondisi (minimal 1 kali jalan) |
| Infinite loop | Perulangan yang tidak pernah berhenti karena kondisi berhenti tidak pernah tercapai (bug!) |

## 3. Penjelasan

`for` adalah terjemahan dari "UNTUK i DARI ... SAMPAI ..." pada Modul 5:

```javascript
for (let i = 1; i <= 5; i++) {
  console.log(i);
}
```
Tiga bagian di dalam kurung: **inisialisasi** (`let i = 1`), **kondisi berhenti** (`i <= 5`), **perubahan tiap putaran** (`i++`, artinya `i = i + 1`).

`while` adalah terjemahan dari "SELAMA ... " pada Modul 5 — cocok saat jumlah pengulangan tidak diketahui pasti:
```javascript
let total = 0;
let angka = Number(prompt("Masukkan angka (0 untuk berhenti):"));
while (angka !== 0) {
  total += angka;
  angka = Number(prompt("Masukkan angka (0 untuk berhenti):"));
}
console.log(`Total: ${total}`);
```

**Peringatan penting:** jika kondisi berhenti tidak pernah tercapai, program akan macet (infinite loop) dan browser bisa hang. Selalu pastikan ada bagian kode yang mengubah nilai yang dicek pada kondisi (`i++`, update `angka`, dst).

## 4. Contoh

**Tabel perkalian (dari tantangan Modul 5):**
```javascript
let n = Number(prompt("Masukkan bilangan:"));
for (let i = 1; i <= 10; i++) {
  console.log(`${n} x ${i} = ${n * i}`);
}
```

**`do...while` — menu yang minimal tampil sekali:**
```javascript
let ulangi;
do {
  console.log("Program berjalan minimal satu kali");
  ulangi = confirm("Ulangi lagi?"); // confirm() mengembalikan true/false
} while (ulangi);
```

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Buat program `for` yang mencetak bilangan genap dari 2 sampai 20 saja (petunjuk: gunakan kondisi `i % 2 === 0` di dalam `if`, atau atur langkah `i += 2`).

**Tugas rumah:**
Konversi pseudocode FPB dari tantangan Modul 5 menjadi kode JavaScript menggunakan `while`. Uji dengan minimal 2 pasang bilangan berbeda.

## 6. Asesmen Formatif

- [ ] Memilih jenis perulangan (`for` vs `while`) sesuai kasus (jumlah pasti vs tidak pasti)
- [ ] Tidak terjadi infinite loop saat program dijalankan
- [ ] Variabel kondisi (`i`, atau variabel lain) diperbarui dengan benar setiap iterasi

## 7. Tantangan (opsional)

Buat program `for` bersarang (`for` di dalam `for`) untuk mencetak pola segitiga bintang sederhana:
```
*
**
***
****
*****
```
