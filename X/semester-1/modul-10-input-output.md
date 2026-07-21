# Modul 10 — Input dan Output di JavaScript

**Minggu ke:** 12 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menggunakan `prompt()` untuk menerima input dari pengguna.
- Menggunakan `alert()` dan `console.log()` untuk menampilkan output.
- Menggunakan template literal (backtick) untuk menggabungkan teks dan variabel.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| `prompt()` | Menampilkan kotak dialog untuk meminta input teks dari pengguna |
| `alert()` | Menampilkan kotak dialog pesan/output ke pengguna |
| Template literal | Cara menulis string dengan backtick `` ` ` `` yang bisa menyisipkan variabel langsung `${variabel}` |
| Type casting/konversi tipe | Mengubah tipe data, misal teks menjadi angka dengan `Number()` |

## 3. Penjelasan

Sampai modul sebelumnya, nilai variabel selalu ditulis manual di kode (`let umur = 16;`). Modul ini memperkenalkan cara program **menerima input langsung dari pengguna** — ini yang membuat program terasa interaktif, sama seperti "BACA" pada pseudocode.

`prompt("pertanyaan")` selalu mengembalikan hasil bertipe **string**, meskipun pengguna mengetik angka. Karena itu, jika hasil input akan dipakai untuk perhitungan matematika, harus dikonversi dulu dengan `Number()`.

Template literal (`` ` `` bukan `'` atau `"`) memudahkan menggabungkan teks dan variabel tanpa banyak tanda `+`:
```javascript
let nama = "Dewi";
console.log(`Halo, ${nama}!`); // lebih rapi daripada "Halo, " + nama + "!"
```

## 4. Contoh

```javascript
let namaInput = prompt("Siapa nama kamu?");
let umurInput = prompt("Berapa umur kamu?");
let umur = Number(umurInput); // konversi string ke number

alert(`Halo ${namaInput}, tahun depan umurmu ${umur + 1} tahun.`);
console.log(`Nama: ${namaInput}, Umur: ${umur}, Tipe umur: ${typeof umur}`);
```

Diskusikan di kelas: apa yang terjadi bila baris `Number(umurInput)` dihapus dan langsung `umurInput + 1`? (Hasilnya penggabungan teks, misal `"161"`, bukan penjumlahan angka `17` — karena `umurInput` masih string.)

> Catatan teknis: `prompt()` dan `alert()` hanya berjalan saat file HTML dibuka lewat browser (bukan di Node.js/beberapa online editor). Jika environment sekolah tidak mendukung, gunakan variabel manual dan fokuskan latihan pada template literal serta `Number()`.

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Buat program yang meminta input nama, kelas, dan nilai ujian (angka) lewat `prompt()`, lalu tampilkan ringkasan menggunakan template literal lewat `alert()` dan `console.log()`.

**Tugas rumah:**
Buat program konversi suhu (Celsius → Fahrenheit, dari Modul 3) versi interaktif: minta input suhu Celsius lewat `prompt()`, konversi ke number, hitung Fahrenheit, tampilkan hasil dengan template literal.

## 6. Asesmen Formatif

- [ ] Input dari `prompt()` dikonversi ke `Number()` sebelum dipakai untuk perhitungan
- [ ] Template literal digunakan dengan benar (`` `${variabel}` ``, bukan salah sintaks)
- [ ] Output ditampilkan dengan pesan yang jelas dan mudah dibaca (bukan hanya angka mentah)

## 7. Tantangan (opsional)

Buat program yang meminta 2 input angka lewat `prompt()`, lalu tampilkan hasil penjumlahannya. Uji coba: apa yang terjadi jika lupa konversi ke `Number()`? Jelaskan hasilnya dengan kalimat sendiri.
