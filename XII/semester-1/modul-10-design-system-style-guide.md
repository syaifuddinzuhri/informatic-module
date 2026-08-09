# Modul 10 — Design System: Style Guide (Color, Text, Effect Styles)

**Minggu ke:** 12 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menjelaskan tujuan Design System dalam menjaga konsistensi desain skala besar.
- Membuat dan menggunakan Color Styles dan Text Styles.
- Membuat dan menggunakan Effect Styles (shadow) untuk elemen seperti kartu/tombol.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| Design System | Kumpulan aturan, komponen, dan style yang terdokumentasi untuk menjaga konsistensi desain di seluruh produk |
| Style Guide | Bagian dari Design System berupa dokumentasi visual: warna, tipografi, style efek yang dipakai |
| Color Style | Warna yang disimpan dengan nama tertentu (misalnya "Primary/Blue-600"), bisa dipakai ulang dan diubah serentak |
| Text Style | Kombinasi font, ukuran, weight, line-height yang disimpan dengan nama (misalnya "Heading/H1") |
| Effect Style | Efek visual (seperti drop shadow) yang disimpan dengan nama, dipakai ulang secara konsisten |

## 3. Penjelasan

### 3.1 Mengapa Design System Dibutuhkan?

Proyek Mini 1 (Modul 6) mungkin hanya punya 1 halaman — mengingat warna dan ukuran font yang dipakai masih mudah. Tapi bayangkan proyek dengan 20 halaman: tanpa sistem yang terdokumentasi, warna "biru primer" bisa jadi punya 5 kode hex berbeda di 5 halaman berbeda karena diketik ulang manual setiap kali — tidak konsisten dan sulit diubah.

**Design System** menyelesaikan ini dengan menyimpan keputusan desain (warna, tipografi, efek) sebagai **Style** yang diberi nama, bisa dipakai ulang, dan — yang terpenting — **jika style diubah, semua elemen yang memakainya ikut berubah otomatis**, mirip cara kerja Component (Modul 5) tapi untuk properti visual, bukan seluruh elemen.

### 3.2 Membuat Color Styles

1. Pilih sebuah elemen dengan warna fill yang sudah ditentukan (Modul 4).
2. Di panel Fill, klik ikon style (4 titik) di sebelah kotak warna → **Create style**.
3. Beri nama terstruktur, misalnya `Primary/Blue-600`, `Neutral/Gray-900`, `Accent/Red-500` — penamaan berjenjang ini memudahkan pencarian saat daftar warna sudah banyak.
4. Style ini sekarang muncul di panel Fill setiap kali membuat elemen baru, tinggal dipilih tanpa mengetik ulang kode hex.

### 3.3 Membuat Text Styles

Sama seperti Color Style, tapi untuk kombinasi properti teks (Modul 2, 4):
1. Pilih teks yang sudah diatur font, size, weight-nya sesuai hierarki tipografi (Modul 4).
2. Klik ikon style pada panel Text → **Create style**.
3. Beri nama sesuai levelnya: `Heading/H1`, `Heading/H2`, `Body/Regular`, `Caption/Small`.

### 3.4 Effect Styles

Untuk efek seperti **drop shadow** (bayangan halus di belakang kartu/tombol agar terlihat "mengambang"):
1. Pilih elemen, tambahkan efek **Drop Shadow** di panel kanan, atur blur dan opacity secukupnya (jangan berlebihan).
2. Simpan sebagai style, beri nama misalnya `Shadow/Card`, `Shadow/Button-Hover`.

## 4. Contoh

**Langkah praktik: mendokumentasikan style guide dari desain Modul 4-6.**
1. Kumpulkan seluruh warna yang sudah dipakai di Proyek Mini 1 (Modul 6), ubah menjadi Color Styles dengan penamaan terstruktur.
2. Kumpulkan seluruh kombinasi teks (H1, H2, Body, Caption dari Modul 4), ubah menjadi Text Styles.
3. Buat 1 frame baru berjudul "Style Guide", susun swatch warna (kotak kecil berlabel nama style) dan contoh tiap Text Style secara rapi menggunakan Auto Layout (Modul 5) — inilah dokumentasi visual Design System sederhana.

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Buat minimal 4 Color Styles dan 4 Text Styles dari desain yang sudah ada sebelumnya. Terapkan ulang style tersebut (bukan warna/teks manual) pada minimal 2 elemen yang sudah ada.

**Tugas rumah:**
Susun 1 halaman "Style Guide" lengkap berisi: palet warna (dengan nama style), contoh semua Text Style, dan minimal 1 Effect Style (shadow), disusun rapi menggunakan Auto Layout. Halaman ini akan menjadi bagian dari proyek akhir semester (Modul 14).

## 6. Asesmen Formatif

- [ ] Color Styles dan Text Styles dibuat dengan penamaan yang terstruktur dan konsisten
- [ ] Style (bukan nilai manual) benar-benar dipakai ulang pada elemen desain
- [ ] Halaman Style Guide tersusun rapi dan mudah dipahami sebagai dokumentasi
- [ ] Mengubah 1 Color/Text Style membuat semua elemen yang memakainya ikut berubah (diuji langsung)

## 7. Tantangan (opsional)

Cari tahu tentang fitur **Team Library** di Figma — bagaimana Component dan Style dari satu file bisa dipakai lintas file lain (berguna saat sebuah tim desain bekerja pada banyak file proyek berbeda tapi tetap ingin konsisten).
