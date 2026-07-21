# Modul 27 — Proyek Akhir Tahun: Aplikasi Web Sederhana

**Minggu ke:** 14 (Semester 2) | **Alokasi:** 2 JP (90 menit, dapat diperpanjang 1-2 pertemuan)

---

## 1. Tujuan Pembelajaran

- Merancang dan membangun aplikasi web sederhana yang menggabungkan HTML, JavaScript, dan PHP.
- Menerapkan seluruh siklus belajar setahun: berpikir komputasional → algoritma → JavaScript → PHP.
- Menguji dan menyempurnakan aplikasi berdasarkan skenario penggunaan nyata.

## 2. Konsep Kunci

Modul ini adalah proyek puncak — menggabungkan seluruh materi kelas X: dekomposisi masalah, pseudocode, variabel, tipe data, operator, percabangan, perulangan, fungsi, array, objek, DOM, form, dan pemrosesan server-side.

## 3. Penjelasan

Proyek akhir tahun berbeda dari proyek-proyek sebelumnya karena menuntut siswa memutuskan sendiri **kombinasi JavaScript dan PHP** yang tepat untuk aplikasinya — validasi cepat di sisi klien (JavaScript), penyimpanan/pemrosesan di sisi server (PHP).

Alur kerja proyek:
1. **Rancang** — tentukan masalah/aplikasi yang ingin dibuat, buat dekomposisi singkat.
2. **Desain form** — buat halaman HTML dengan form input yang relevan.
3. **Validasi klien** — tambahkan validasi JavaScript dasar (field kosong, dsb) seperti Modul 18.
4. **Proses server** — buat file PHP untuk mengambil data form dan memprosesnya (Modul 26), gunakan array/fungsi bila relevan.
5. **Uji** — coba aplikasi dengan berbagai skenario input, termasuk input tidak valid.

## 4. Pilihan Studi Kasus

1. **Buku Tamu Digital**: form nama, asal, pesan → PHP menampilkan pesan ucapan terima kasih dan menampilkan ulang data yang diinput dengan rapi.
2. **Kalkulator Nilai Akhir Siswa (versi web)**: form input nilai tugas, UTS, UAS → PHP menghitung nilai akhir dengan fungsi (Modul 25) dan menentukan predikat dengan percabangan (Modul 22).
3. **Form Pendaftaran Kegiatan Sekolah**: form nama, kelas, pilihan ekstrakurikuler (pakai `<select>`) → PHP memvalidasi data dan menampilkan ringkasan pendaftaran.
4. **Konversi Satuan (suhu/panjang/berat)**: form input nilai dan jenis konversi (pakai `<select>` atau radio button) → PHP memproses dengan fungsi dan percabangan/`switch`.

Setiap pilihan di atas **wajib** memakai minimal: 1 form dengan validasi JavaScript dasar, pemrosesan `$_POST` di PHP, minimal 1 fungsi PHP, dan minimal 1 struktur percabangan atau perulangan.

## 5. Latihan/Tugas

**Tahap kerja (dikerjakan bertahap, di kelas + rumah):**
1. Ajukan pilihan studi kasus ke guru (boleh usulan sendiri, dengan persetujuan).
2. Buat dekomposisi masalah dan sketsa tampilan form (boleh gambar tangan).
3. Bangun form HTML + validasi JavaScript.
4. Bangun file PHP pemroses data.
5. Uji aplikasi dengan minimal 3 skenario (data valid, data kosong, data ekstrem/tidak wajar).
6. Siapkan bahan presentasi untuk Modul 28 (dijelaskan lebih lanjut di modul berikutnya).

## 6. Asesmen Formatif (Rubrik Proyek Akhir Tahun)

- [ ] **Kelengkapan alur**: form → validasi JavaScript → proses PHP → output berjalan tanpa putus
- [ ] **Penggunaan fungsi**: minimal 1 fungsi PHP dipakai secara bermakna
- [ ] **Penggunaan struktur kontrol**: percabangan dan/atau perulangan diterapkan sesuai kebutuhan logika aplikasi
- [ ] **Penanganan data tidak valid**: aplikasi tidak error/crash saat menerima input kosong atau aneh
- [ ] **Kerapian kode & tampilan**: penamaan variabel jelas, tampilan form mudah dipahami pengguna

## 7. Tantangan (opsional)

Tambahkan penyimpanan data sederhana ke file teks (`file_put_contents()`) agar data yang dikirim lewat form tidak hilang setelah halaman ditutup — pengayaan bagi siswa yang sudah menyelesaikan kriteria dasar lebih cepat.
