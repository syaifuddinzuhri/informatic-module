# Modul 14 — Proyek Akhir Semester 1: Website Portofolio Pribadi

**Minggu ke:** 16 (Semester 1) | **Alokasi:** 2 JP (90 menit, dapat diperpanjang 1-2 pertemuan)

---

## 1. Tujuan Pembelajaran

- Mengintegrasikan HTML semantik, CSS (box model, Flexbox), dan JavaScript/DOM (Modul 7-13) menjadi satu website portofolio utuh.
- Merancang, membangun, menguji, dan mempresentasikan website portofolio pribadi.
- Merefleksikan perjalanan belajar dari algoritma (awal semester) hingga pembangunan website nyata (akhir semester).

## 2. Konsep Kunci

Modul ini adalah proyek puncak Semester 1 — menggabungkan seluruh materi web Modul 7-13: struktur HTML semantik, styling CSS dan Flexbox, rendering data dengan JavaScript, galeri proyek dengan filter, serta form kontak dengan validasi.

## 3. Penjelasan

Website Portofolio Pribadi menyatukan seluruh bagian yang sudah dibangun terpisah di modul-modul sebelumnya menjadi satu halaman (atau beberapa halaman terhubung) yang koheren:

| Bagian | Dibangun di |
|---|---|
| Struktur halaman (header, nav, section, footer) | Modul 7 |
| Styling dasar (warna, tipografi, box model) | Modul 8 |
| Layout navigasi & galeri (Flexbox) | Modul 9 |
| Render data proyek dari array JavaScript | Modul 10 |
| Halaman "Tentang Saya" dengan daftar skill | Modul 11 |
| Galeri proyek dengan filter kategori | Modul 12 |
| Form kontak dengan validasi | Modul 13 |

Alur kerja proyek akhir:
1. **Rancang** — tentukan bagian apa saja yang akan ada (minimal: Beranda/Header, Tentang Saya, Proyek, Kontak) dan susun sketsa strukturnya.
2. **Bangun struktur HTML** — gunakan elemen semantik, satu halaman dengan beberapa `<section>` (pola *single-page*) atau beberapa halaman terhubung lewat `<nav>`.
3. **Styling** — terapkan CSS agar tampilan konsisten dan rapi (warna, tipografi, box model, Flexbox).
4. **Render data dinamis** — bagian "Tentang Saya" (skill) dan "Proyek" (galeri + filter) diambil dari array JavaScript, bukan ditulis manual.
5. **Form Kontak** — sertakan validasi dasar.
6. **Uji** — buka di browser, coba semua interaksi (navigasi, filter proyek, submit form dengan data valid/tidak valid), dan periksa tampilan di layar sempit (responsif).

## 4. Struktur Minimal yang Disarankan

1. **Header/Beranda** — nama, tagline singkat, foto/avatar, navigasi ke bagian lain.
2. **Tentang Saya** — deskripsi diri dan daftar skill (dirender dari array, Modul 11).
3. **Proyek** — galeri kartu proyek dengan filter kategori (Modul 12), berisi proyek nyata yang pernah dibuat siswa (boleh dari Kelas X: kalkulator, to-do list, dsb).
4. **Kontak** — form dengan validasi (Modul 13).
5. **Footer** — informasi tambahan (misalnya tahun, atau tautan media sosial dummy).

## 5. Latihan/Tugas

**Tahap kerja (dikerjakan bertahap, di kelas + rumah):**
1. Gabungkan seluruh potongan kode dari Modul 7-13 (yang sudah dibuat bertahap) menjadi satu proyek folder rapi (`index.html`, `style.css`, `script.js` terpisah disarankan, bukan semua dalam satu file).
2. Sesuaikan seluruh konten (nama, deskripsi, skill, proyek, kontak) dengan data diri sendiri.
3. Uji tampilan di layar lebar dan sempit (responsif berkat Flexbox).
4. Siapkan presentasi singkat: bagian mana yang paling dibanggakan, dan tantangan terbesar dalam membangunnya.

## 6. Asesmen Formatif (Rubrik Proyek Akhir Semester 1)

- [ ] **Struktur HTML semantik**: header, nav, main/section, footer digunakan dengan tepat
- [ ] **Styling konsisten**: warna, tipografi, dan box model seragam di seluruh halaman
- [ ] **Layout Flexbox**: navigasi dan galeri proyek tersusun rapi dan responsif
- [ ] **Data-driven**: skill dan galeri proyek dirender dari array JavaScript, bukan ditulis manual
- [ ] **Form kontak**: validasi dasar berfungsi, pesan sukses/error jelas
- [ ] **Presentasi & refleksi**: siswa mampu menjelaskan struktur, pilihan desain, dan tantangan yang dihadapi

## 7. Tantangan (opsional)

Tambahkan mode gelap/terang (dark/light mode) sederhana: tombol yang menambah/menghapus sebuah class (misalnya `mode-gelap`) pada `<body>`, dengan aturan CSS berbeda untuk class tersebut.
