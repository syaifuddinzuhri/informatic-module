# Modul 11 — Struktur Percabangan di JavaScript

**Minggu ke:** 13 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menulis percabangan `if`, `else if`, `else` di JavaScript.
- Menulis percabangan `switch` untuk kasus banyak pilihan.
- Mengonversi pseudocode percabangan (Modul 4) menjadi kode JavaScript yang benar.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| `if` | Menjalankan blok kode jika kondisi bernilai `true` |
| `else if` | Mengecek kondisi tambahan jika `if` sebelumnya `false` |
| `else` | Blok kode yang dijalankan jika semua kondisi di atas `false` |
| `switch` | Struktur percabangan untuk membandingkan satu nilai dengan banyak kemungkinan (case) |
| `break` | Menghentikan `switch` agar tidak "jatuh" ke case berikutnya |

## 3. Penjelasan

Struktur `if/else if/else` di JavaScript adalah terjemahan langsung dari `JIKA/JIKA TIDAK, JIKA/JIKA TIDAK` yang sudah dipelajari di Modul 4. Sintaksnya:

```javascript
if (kondisi1) {
  // dijalankan jika kondisi1 true
} else if (kondisi2) {
  // dijalankan jika kondisi1 false DAN kondisi2 true
} else {
  // dijalankan jika semua kondisi di atas false
}
```

`switch` lebih ringkas dipakai ketika membandingkan **satu variabel** dengan banyak nilai spesifik (bukan rentang), misalnya hari dalam seminggu atau pilihan menu. Setiap `case` wajib diakhiri `break`, kecuali memang sengaja ingin "jatuh" ke case berikutnya.

```javascript
switch (hari) {
  case 1:
    console.log("Senin");
    break;
  case 2:
    console.log("Selasa");
    break;
  default:
    console.log("Hari tidak dikenali");
}
```

## 4. Contoh

**Konversi pseudocode Modul 4 (kategori nilai) ke JavaScript:**

```javascript
let nilai = Number(prompt("Masukkan nilai:"));

if (nilai >= 85) {
  console.log("Kategori: A");
} else if (nilai >= 70) {
  console.log("Kategori: B");
} else if (nilai >= 55) {
  console.log("Kategori: C");
} else {
  console.log("Kategori: D");
}
```

**Contoh `switch`:**
```javascript
let menu = prompt("Pilih menu (nasi/mi/roti):");

switch (menu) {
  case "nasi":
    console.log("Harga: Rp15.000");
    break;
  case "mi":
    console.log("Harga: Rp12.000");
    break;
  case "roti":
    console.log("Harga: Rp8.000");
    break;
  default:
    console.log("Menu tidak tersedia");
}
```

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Konversi pseudocode tugas rumah Modul 4 (sistem diskon toko) menjadi kode JavaScript menggunakan `if/else if/else`, lengkap dengan `prompt()` untuk input total belanja.

**Tugas rumah:**
Buat program `switch` untuk menentukan nama hari dari angka 1-7 (1 = Senin, ..., 7 = Minggu), termasuk `default` untuk input di luar 1-7 yang menampilkan pesan "Input tidak valid".

## 6. Asesmen Formatif

- [ ] Struktur `if/else if/else` ditulis dengan kurung kurawal dan kondisi yang benar
- [ ] `switch` menggunakan `break` di setiap case (kecuali disengaja tidak)
- [ ] Program berhasil dites dengan minimal 3 nilai input berbeda untuk memastikan semua jalur teruji

## 7. Tantangan (opsional)

Ubah program kategori nilai (contoh di atas) agar juga memvalidasi: jika nilai di luar rentang 0-100, tampilkan pesan "Nilai tidak valid" sebelum mengecek kategori.
