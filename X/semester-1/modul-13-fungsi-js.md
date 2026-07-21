# Modul 13 — Fungsi di JavaScript

**Minggu ke:** 15 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menjelaskan tujuan penggunaan fungsi (menghindari pengulangan kode, membuat kode lebih terorganisir).
- Mendeklarasikan fungsi dengan parameter dan mengembalikan nilai (`return`).
- Memanggil fungsi yang sudah dibuat dari bagian lain program.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| Fungsi | Blok kode yang diberi nama, bisa dipanggil berulang kali tanpa menulis ulang |
| Parameter | Nilai yang "dimasukkan" ke fungsi saat dipanggil |
| `return` | Kata kunci yang mengembalikan hasil dari fungsi ke pemanggilnya |
| Memanggil fungsi (call) | Menjalankan fungsi dengan menuliskan namanya diikuti kurung `()` |

## 3. Penjelasan

Bayangkan harus menghitung luas persegi panjang di 5 tempat berbeda dalam program — menyalin kode yang sama 5 kali itu boros dan rawan salah ketik. **Fungsi** menyelesaikan ini: tulis logikanya sekali, panggil sebanyak yang dibutuhkan.

```javascript
function hitungLuas(panjang, lebar) {
  let luas = panjang * lebar;
  return luas;
}

console.log(hitungLuas(8, 5));  // 40
console.log(hitungLuas(10, 3)); // 30
```

Bagian penting:
- `function namaFungsi(parameter1, parameter2) { ... }` — mendefinisikan fungsi.
- **Parameter** (`panjang`, `lebar`) adalah "variabel sementara" yang nilainya diisi saat fungsi dipanggil.
- `return` mengirim nilai keluar dari fungsi. Tanpa `return`, fungsi tetap berjalan tapi hasilnya `undefined`.
- Fungsi baru benar-benar berjalan saat **dipanggil** (`hitungLuas(8, 5)`), bukan saat didefinisikan.

## 4. Contoh

**Mengubah program kategori nilai (Modul 11) menjadi fungsi yang bisa dipanggil ulang:**

```javascript
function tentukanKategori(nilai) {
  if (nilai >= 85) {
    return "A";
  } else if (nilai >= 70) {
    return "B";
  } else if (nilai >= 55) {
    return "C";
  } else {
    return "D";
  }
}

console.log(tentukanKategori(90)); // A
console.log(tentukanKategori(60)); // C
console.log(`Nilai 72 dapat kategori ${tentukanKategori(72)}`);
```

Perhatikan: fungsi yang sama dipakai 3 kali dengan input berbeda — inilah keuntungan utama fungsi.

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Buat fungsi `konversiSuhu(celsius)` yang mengembalikan nilai Fahrenheit. Panggil fungsi ini minimal 3 kali dengan input suhu berbeda, tampilkan hasilnya dengan template literal.

**Tugas rumah:**
Buat fungsi `cekGenapGanjil(angka)` yang mengembalikan teks `"Genap"` atau `"Ganjil"`. Gunakan fungsi ini di dalam sebuah `for` untuk mengecek bilangan 1 sampai 10 sekaligus.

## 6. Asesmen Formatif

- [ ] Fungsi dideklarasikan dengan nama dan parameter yang sesuai kebutuhan
- [ ] Fungsi menggunakan `return` (bukan hanya `console.log` di dalam fungsi) agar hasilnya bisa dipakai ulang
- [ ] Fungsi dipanggil lebih dari satu kali dengan input berbeda untuk membuktikan reusability

## 7. Tantangan (opsional)

Buat fungsi `hitungFaktorial(n)` yang menghitung n! (contoh: 5! = 5×4×3×2×1 = 120) menggunakan perulangan `for` di dalam fungsi.
