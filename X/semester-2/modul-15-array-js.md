# Modul 15 — Array di JavaScript

**Minggu ke:** 1 (Semester 2) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menjelaskan konsep array sebagai kumpulan data dalam satu variabel.
- Mengakses, mengubah, menambah, dan menghapus elemen array.
- Menggunakan perulangan `for` untuk menjelajahi (iterasi) isi array.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| Array | Struktur data untuk menyimpan banyak nilai dalam satu variabel, berurutan |
| Indeks | Nomor urut elemen array, **dimulai dari 0** (bukan 1) |
| `.length` | Properti untuk mengetahui jumlah elemen dalam array |
| `.push()` | Method untuk menambah elemen di akhir array |
| `.pop()` | Method untuk menghapus elemen terakhir array |

## 3. Penjelasan

Sejauh ini satu variabel hanya menyimpan satu nilai. Bagaimana jika ingin menyimpan nilai 30 siswa dalam satu kelas? Tanpa array, kita butuh 30 variabel terpisah — tidak praktis. **Array** menyelesaikan ini: satu variabel, banyak nilai, diakses lewat nomor indeks.

```javascript
let namaSiswa = ["Ani", "Budi", "Citra", "Dewi"];

console.log(namaSiswa[0]); // "Ani"  -> indeks dimulai dari 0!
console.log(namaSiswa[2]); // "Citra"
console.log(namaSiswa.length); // 4
```

Mengubah, menambah, dan menghapus elemen:
```javascript
namaSiswa[1] = "Budianto";     // mengubah elemen indeks 1
namaSiswa.push("Eka");         // menambah "Eka" di akhir
namaSiswa.pop();               // menghapus elemen terakhir
```

Menjelajahi seluruh isi array memakai `for` (menghubungkan kembali ke Modul 12):
```javascript
for (let i = 0; i < namaSiswa.length; i++) {
  console.log(`Siswa ke-${i + 1}: ${namaSiswa[i]}`);
}
```

## 4. Contoh

**Kasus: menghitung rata-rata nilai dari array.**
```javascript
let nilai = [80, 75, 90, 65, 88];
let total = 0;

for (let i = 0; i < nilai.length; i++) {
  total += nilai[i];
}

let rataRata = total / nilai.length;
console.log(`Rata-rata nilai: ${rataRata}`);
```

Diskusikan: mengapa `nilai.length` dipakai, bukan angka tetap `5`? (Agar kode tetap benar meskipun jumlah data berubah — kebiasaan penting menulis kode yang fleksibel.)

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Buat array berisi 5 nama makanan favorit. Tampilkan semua isinya menggunakan `for`, lalu tambahkan 1 makanan baru dengan `.push()` dan tampilkan ulang array setelah perubahan.

**Tugas rumah:**
Buat array berisi 6 nilai ujian. Gunakan perulangan untuk mencari nilai tertinggi dan nilai terendah dari array tersebut (petunjuk: buat variabel `tertinggi` dan `terendah`, awali dengan elemen pertama, bandingkan dengan setiap elemen lain di dalam loop).

## 6. Asesmen Formatif

- [ ] Memahami bahwa indeks array dimulai dari 0, bukan 1
- [ ] Dapat menjelajahi array dengan `for` menggunakan `.length` (bukan angka tetap)
- [ ] Dapat membedakan operasi mengakses (`array[i]`), mengubah (`array[i] = ...`), menambah (`.push()`), dan menghapus (`.pop()`)

## 7. Tantangan (opsional)

Buat array berisi 10 angka acak (boleh ditulis manual). Buat program yang menghitung berapa banyak angka genap dalam array tersebut menggunakan `for` dan `if`.
