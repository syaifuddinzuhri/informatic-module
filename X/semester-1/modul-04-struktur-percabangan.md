# Modul 4 — Struktur Algoritma Percabangan

**Minggu ke:** 5 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menjelaskan pengertian struktur percabangan (decision) dalam algoritma.
- Menyusun algoritma dengan percabangan satu kondisi, dua kondisi, dan bertingkat (nested).
- Menggambarkan percabangan dalam flowchart menggunakan simbol keputusan.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| Percabangan | Struktur algoritma yang memilih salah satu jalur berdasarkan suatu kondisi |
| Kondisi | Pernyataan benar/salah yang menentukan jalur mana yang dijalankan |
| Percabangan bertingkat (nested) | Percabangan di dalam percabangan, untuk kondisi yang lebih dari 2 pilihan |

## 3. Penjelasan

Kehidupan sehari-hari penuh keputusan: "JIKA hujan MAKA bawa payung, JIKA TIDAK bawa topi." Struktur percabangan meniru cara berpikir ini dalam algoritma.

Bentuk dasar:
- **Satu kondisi (JIKA):** hanya menjalankan aksi bila kondisi benar.
- **Dua kondisi (JIKA...JIKA TIDAK):** memilih salah satu dari dua jalur.
- **Bertingkat (nested):** ada JIKA di dalam JIKA, dipakai saat pilihan lebih dari dua.

Penting ditekankan: pada setiap percabangan, **hanya satu jalur yang dieksekusi**, tidak pernah dua-duanya sekaligus.

## 4. Contoh

**Kasus:** Menentukan kategori nilai (A/B/C/D) berdasarkan skor.

**Pseudocode:**
```
MULAI
BACA nilai
JIKA nilai >= 85 MAKA
    TULIS "A"
JIKA TIDAK, JIKA nilai >= 70 MAKA
    TULIS "B"
JIKA TIDAK, JIKA nilai >= 55 MAKA
    TULIS "C"
JIKA TIDAK
    TULIS "D"
SELESAI
```

Ini adalah contoh percabangan bertingkat — setiap "JIKA TIDAK, JIKA ..." adalah pengecekan tambahan hanya dijalankan bila kondisi sebelumnya salah.

Diskusi kelas: Jika nilai = 90, kondisi mana yang benar dan berapa banyak pengecekan yang sebenarnya terjadi? (Jawaban: hanya 1 pengecekan, langsung "A", tidak perlu cek yang lain.)

## 5. Latihan/Tugas

**Di kelas (individu, 25 menit):**
Buat pseudocode untuk menentukan apakah tahun adalah tahun kabisat (aturan: habis dibagi 4 DAN (tidak habis dibagi 100 ATAU habis dibagi 400)).

**Tugas rumah:**
Buat pseudocode dan flowchart untuk sistem "diskon toko": jika total belanja ≥ Rp500.000 diskon 20%, jika ≥ Rp200.000 diskon 10%, selain itu tidak ada diskon. Tampilkan total belanja setelah diskon.

## 6. Asesmen Formatif

- [ ] Setiap kondisi menghasilkan hasil benar/salah yang jelas
- [ ] Percabangan bertingkat disusun dengan urutan kondisi yang logis (dari paling ketat/tinggi ke longgar, atau sebaliknya sesuai kasus)
- [ ] Tidak ada jalur yang tumpang tindih atau tidak tercakup (semua kemungkinan nilai punya keluaran)

## 7. Tantangan (opsional)

Buat pseudocode untuk menentukan jenis segitiga (sama sisi, sama kaki, sembarang) berdasarkan panjang 3 sisi yang diinput.
