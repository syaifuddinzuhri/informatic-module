# Modul 8 — Variabel & Tipe Data di JavaScript

**Minggu ke:** 10 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Mendeklarasikan variabel menggunakan `let` dan `const`.
- Mengidentifikasi tipe data dasar: `number`, `string`, `boolean`.
- Menjelaskan kapan menggunakan `let` vs `const`.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| Variabel | Nama yang menyimpan sebuah nilai dan bisa dipakai/diubah dalam program |
| `let` | Kata kunci untuk membuat variabel yang nilainya boleh berubah |
| `const` | Kata kunci untuk membuat variabel yang nilainya tetap (constant) |
| `number` | Tipe data untuk angka (bulat maupun desimal) |
| `string` | Tipe data untuk teks, ditulis dalam tanda kutip `" "` atau `' '` |
| `boolean` | Tipe data untuk nilai benar/salah: `true` atau `false` |
| `typeof` | Operator untuk memeriksa tipe data suatu nilai |

## 3. Penjelasan

Variabel di JavaScript adalah implementasi nyata dari konsep "wadah nilai" yang sudah dikenal di algoritma (Modul 3). Bedanya, sekarang kita menulisnya dengan sintaks yang harus tepat agar komputer mengerti.

Dua cara mendeklarasikan variabel:
- `let nama = "Budi";` → nilai **boleh diubah** nanti (`nama = "Ani";`).
- `const PI = 3.14;` → nilai **tidak boleh diubah** setelah didefinisikan. Gunakan untuk nilai yang memang tetap (misal nama hari, konstanta matematika).

Aturan penamaan variabel: dimulai huruf/`_`/`$`, tidak boleh diawali angka, tidak boleh mengandung spasi, disarankan pakai gaya `camelCase` (contoh: `namaLengkap`, bukan `nama lengkap`).

Tiga tipe data dasar yang dipelajari dulu:
```javascript
let umur = 16;          // number
let nama = "Sinta";     // string
let sudahLulus = false; // boolean
```

## 4. Contoh

```javascript
let nama = "Rizky";
let umur = 16;
const asalSekolah = "SMA Negeri 1";
let sudahDaftarUlang = true;

console.log(nama);
console.log(typeof nama);       // "string"
console.log(typeof umur);       // "number"
console.log(typeof sudahDaftarUlang); // "boolean"

umur = 17; // boleh, karena pakai let
// asalSekolah = "SMA Negeri 2"; // ERROR! const tidak boleh diubah
```

Guru mendemonstrasikan error yang muncul bila baris terakhir (mengubah `const`) tidak dikomentari — penting agar siswa mengenali pesan error sejak awal, bukan takut padanya.

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Buat file `data-diri.html`. Deklarasikan variabel untuk: nama (string), umur (number), kelas (string), tinggiBadan (number), sukaOlahraga (boolean). Tampilkan semua nilainya dengan `console.log`, lalu tampilkan juga `typeof` masing-masing.

**Tugas rumah:**
Buat program yang mendeklarasikan variabel harga sebuah barang (`const`, karena harga tetap saat ini) dan jumlah barang yang dibeli (`let`, karena bisa berubah). Tampilkan hasil kali keduanya (total harga) dengan `console.log`.

## 6. Asesmen Formatif

- [ ] Menggunakan `let`/`const` sesuai konteks (nilai berubah vs tetap)
- [ ] Nama variabel mengikuti aturan penamaan JavaScript (camelCase, tidak diawali angka)
- [ ] Dapat menjelaskan tipe data dari sebuah nilai tanpa harus menjalankan `typeof`

## 7. Tantangan (opsional)

Coba tulis `let umur = "16";` lalu cek `typeof umur`. Mengapa hasilnya `"string"`, bukan `"number"`, padahal isinya angka? Diskusikan pentingnya tanda kutip.
