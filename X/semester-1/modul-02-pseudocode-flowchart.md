# Modul 2 — Menyusun Algoritma: Pseudocode & Flowchart

**Minggu ke:** 3 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menjelaskan fungsi pseudocode dan flowchart sebagai alat bantu menyusun algoritma sebelum menulis kode.
- Menuliskan algoritma sederhana dalam bentuk pseudocode.
- Menggambar flowchart sederhana menggunakan simbol standar (mulai/selesai, proses, input/output, keputusan).

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| Pseudocode | Penulisan algoritma dengan bahasa semi-formal, mirip bahasa pemrograman tapi bebas aturan sintaks |
| Flowchart | Diagram alur yang menggambarkan algoritma menggunakan simbol-simbol standar |
| Simbol Terminal | Oval — menandai mulai/selesai |
| Simbol Proses | Persegi panjang — menandai suatu aksi/langkah |
| Simbol Input/Output | Jajar genjang — menandai pembacaan/penampilan data |
| Simbol Keputusan | Belah ketupat — menandai percabangan (ya/tidak) |

## 3. Penjelasan

Sebelum menulis kode, programmer profesional biasa merancang solusinya dulu di atas kertas — ini menghindari kesalahan logika yang mahal diperbaiki setelah kode ditulis panjang.

**Pseudocode** ditulis dengan kata kunci sederhana seperti `MULAI`, `BACA`, `TULIS`, `JIKA`, `SELESAI` — tidak ada aturan baku bahasa pemrograman, yang penting jelas dan berurutan.

**Flowchart** menggambarkan alur yang sama secara visual dengan simbol standar, dihubungkan tanda panah menunjukkan arah alur.

Keduanya menjawab pertanyaan yang sama: "Apa langkah-langkah untuk menyelesaikan masalah ini?" — hanya beda representasi (teks vs gambar).

## 4. Contoh

**Kasus:** Menentukan apakah sebuah bilangan genap atau ganjil.

**Pseudocode:**
```
MULAI
BACA bilangan
JIKA bilangan MOD 2 SAMA DENGAN 0 MAKA
    TULIS "Genap"
JIKA TIDAK
    TULIS "Ganjil"
SELESAI
```

**Flowchart (deskripsi simbol berurutan):**
1. Oval "Mulai"
2. Jajar genjang "Input bilangan"
3. Belah ketupat "bilangan % 2 == 0 ?"
4. Jika Ya → Persegi panjang "Tampilkan Genap"
5. Jika Tidak → Persegi panjang "Tampilkan Ganjil"
6. Oval "Selesai"

Guru mendemonstrasikan menggambar flowchart ini di papan tulis sambil menjelaskan tiap simbol.

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Buat pseudocode DAN flowchart untuk menentukan kelulusan siswa: jika nilai ≥ 75 maka "Lulus", jika tidak maka "Tidak Lulus".

**Tugas rumah:**
Buat pseudocode dan flowchart untuk menghitung luas persegi panjang (input panjang dan lebar, output luas). Gambar flowchart boleh manual di kertas (difoto) atau menggunakan aplikasi (draw.io, Canva, dsb).

## 6. Asesmen Formatif

- [ ] Pseudocode ditulis berurutan dengan kata kunci yang konsisten (MULAI/BACA/TULIS/SELESAI)
- [ ] Flowchart menggunakan simbol yang sesuai fungsinya (bukan asal bentuk)
- [ ] Alur flowchart logis dari mulai sampai selesai tanpa langkah yang hilang

## 7. Tantangan (opsional)

Buat pseudocode dan flowchart untuk menentukan bilangan terbesar dari 3 bilangan yang diinput pengguna.
