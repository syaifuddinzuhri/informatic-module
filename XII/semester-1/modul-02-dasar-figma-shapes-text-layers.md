# Modul 2 — Dasar Figma: Shapes, Teks & Layers

**Minggu ke:** 3 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Membuat dan mengedit shape dasar (rectangle, ellipse, line) beserta propertinya (warna, ukuran, sudut).
- Menambahkan dan mengatur teks (font, ukuran, warna, perataan).
- Mengelola layer: mengganti nama, mengelompokkan (group), dan mengatur urutan tumpukan (layer order).

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| Rectangle/Ellipse/Line tool | Alat dasar membuat bentuk kotak, lingkaran/oval, dan garis |
| Fill | Warna/isi sebuah elemen |
| Stroke | Garis tepi/border sebuah elemen |
| Corner radius | Kelengkungan sudut sebuah bentuk (membuat kotak jadi bersudut tumpul) |
| Layer | Satu elemen individual dalam desain (satu shape, satu teks, dst) |
| Group | Mengelompokkan beberapa layer menjadi satu unit agar mudah dipindah/diatur bersama |
| Layer order | Urutan tumpukan elemen — elemen di atas dalam panel layer tampil "di depan" elemen lain |

## 3. Penjelasan

### 3.1 Shape Dasar

Semua desain kompleks di Figma pada akhirnya tersusun dari bentuk-bentuk dasar. Tiga alat utama:
- **Rectangle (`R`)** — membuat kotak, dasar dari hampir semua elemen (tombol, kartu, kontainer).
- **Ellipse (`O`)** — membuat lingkaran/oval, sering dipakai untuk foto profil, ikon bulat.
- **Line (`L`)** — membuat garis, sering dipakai sebagai pembatas antar bagian (divider).

Setiap shape punya properti di panel kanan:
- **Fill** — warna isi (klik kotak warna untuk mengubah, termasuk kode hex).
- **Stroke** — garis tepi, bisa diatur ketebalan dan warnanya terpisah dari fill.
- **Corner radius** — nilai 0 menghasilkan sudut tajam; makin besar nilainya, makin membulat sudutnya (nilai besar pada kotak persegi akan menghasilkan bentuk pil/lingkaran penuh).

### 3.2 Teks

Alat **Text (`T`)** menambahkan teks ke canvas. Properti penting yang wajib dikenal:
- **Font family** — jenis huruf (Figma menyediakan banyak font gratis bawaan).
- **Font size** — ukuran teks, diukur dalam pixel (px).
- **Font weight** — ketebalan huruf (Regular, Medium, Bold, dst).
- **Text align** — perataan teks (kiri, tengah, kanan, justify).
- **Line height** & **letter spacing** — jarak antar baris dan antar huruf, memengaruhi keterbacaan.

### 3.3 Mengelola Layer

Setiap elemen yang dibuat otomatis muncul di **layer panel**, tersusun sesuai urutan pembuatan. Kebiasaan penting sejak awal:
- **Selalu ganti nama layer** (double-click nama di panel layer) sesuai isinya — misalnya "Tombol Login" bukan "Rectangle 24". File dengan puluhan/ratusan layer bernama default akan sangat sulit ditelusuri.
- **Group** (`Ctrl/Cmd + G`) beberapa layer yang berkaitan menjadi satu — misalnya ikon + teks label yang membentuk satu tombol, supaya bisa dipindah/diatur bersama sebagai satu unit.
- **Layer order** menentukan tampilan tumpang tindih — layer paling atas di panel akan menutupi layer di bawahnya jika posisinya beririsan di canvas.

## 4. Contoh

**Langkah praktik: membuat sebuah "kartu profil" sederhana menggunakan shape dan teks.**
1. Buat rectangle ukuran 300×150, beri `corner radius` 12, fill warna putih, stroke abu-abu tipis. Beri nama layer "Kartu".
2. Buat ellipse 60×60 di dalam kartu (untuk foto profil), fill warna abu-abu muda sebagai placeholder. Beri nama "Foto Profil".
3. Tambahkan teks nama (font size 16, bold) dan teks deskripsi singkat (font size 12, regular) di sebelah foto.
4. Pilih ellipse, kedua teks, dan rectangle "Kartu" — kelompokkan (`Ctrl/Cmd + G`), beri nama grup "Kartu Profil - Ani".

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Buat 3 shape berbeda (rectangle, ellipse, line) dengan variasi fill, stroke, dan corner radius. Tambahkan minimal 2 elemen teks dengan font size dan weight berbeda. Beri nama semua layer sesuai isinya (tidak boleh ada nama default seperti "Rectangle 1").

**Tugas rumah:**
Buat 3 "kartu profil" sederhana seperti pada contoh (boleh untuk 3 orang berbeda: diri sendiri dan 2 teman fiktif), masing-masing dikelompokkan (grouped) dengan nama layer yang jelas dan konsisten.

## 6. Asesmen Formatif

- [ ] Dapat membuat dan mengedit properti shape (fill, stroke, corner radius) dengan tepat
- [ ] Dapat mengatur properti teks dasar (font, size, weight, align)
- [ ] Semua layer diberi nama yang jelas dan sesuai isinya, bukan nama default
- [ ] Elemen yang berkaitan dikelompokkan (grouped) dengan benar

## 7. Tantangan (opsional)

Cari tahu (eksperimen) perbedaan **Group** (`Ctrl/Cmd + G`) dan **Frame** dari elemen terpilih (`Ctrl/Cmd + Alt/Opt + G`) — keduanya sama-sama "mengelompokkan", tapi Frame punya kemampuan tambahan yang tidak dimiliki Group biasa. Modul 3 akan membahas Frame lebih dalam.
