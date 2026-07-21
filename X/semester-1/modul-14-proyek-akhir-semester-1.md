# Modul 14 — Proyek Akhir Semester 1

**Minggu ke:** 16 (Semester 1) | **Alokasi:** 2 JP (90 menit, dapat diperpanjang 1 pertemuan jika perlu)

---

## 1. Tujuan Pembelajaran

- Mengintegrasikan variabel, operator, percabangan, perulangan, dan fungsi dalam satu program JavaScript utuh.
- Merancang program dari pseudocode terlebih dahulu sebelum coding (menerapkan kembali kebiasaan Modul 1-6).
- Menguji program dengan beberapa skenario input dan memperbaiki kesalahan (debugging dasar).

## 2. Konsep Kunci

Modul ini adalah proyek integratif — menggabungkan seluruh materi Semester 1: berpikir komputasional, pseudocode/flowchart, variabel, tipe data, operator, input/output, percabangan, perulangan, dan fungsi.

## 3. Penjelasan

Proyek ini adalah puncak Semester 1: siswa membuktikan bisa membawa sebuah ide dari **rancangan algoritma** sampai menjadi **program JavaScript yang benar-benar berjalan**. Alur kerja yang disarankan:

1. Pilih salah satu studi kasus (atau ajukan ide sendiri).
2. Buat dekomposisi masalah singkat dan pseudocode.
3. Tulis kode JavaScript di file HTML.
4. Uji program dengan minimal 3 skenario input berbeda (termasuk kasus "ekstrem", misal input 0 atau angka negatif).
5. Perbaiki bila ada error atau hasil yang tidak sesuai logika.

## 4. Pilihan Studi Kasus

1. **Kalkulator sederhana**: minta 2 angka dan operator (+, -, *, /) lewat `prompt()`, gunakan `switch` atau `if/else` untuk memilih operasi, tampilkan hasil. Gunakan fungsi `hitung(a, b, operator)`.
2. **Permainan tebak angka**: program "memikirkan" angka acak 1-100 (`Math.random()` dapat diperkenalkan guru sebagai bonus), pemain menebak lewat `prompt()` berulang kali (`while`) sampai benar, hitung jumlah percobaan dengan variabel counter.
3. **Konversi nilai akhir siswa**: input nilai tugas, UTS, UAS lewat `prompt()`, hitung nilai akhir dengan bobot (misal 30%-30%-40%) menggunakan fungsi `hitungNilaiAkhir()`, tentukan predikat A/B/C/D dengan percabangan.

> Guru dapat memberi contoh kerangka `Math.random()` bila memilih opsi 2:
> `let angkaRahasia = Math.floor(Math.random() * 100) + 1;` menghasilkan bilangan acak 1-100.

## 5. Latihan/Tugas

**Di kelas + lanjutan di rumah jika perlu (individu):**
1. Buat pseudocode singkat untuk studi kasus yang dipilih.
2. Tulis kode JavaScript lengkap dalam file HTML.
3. Uji program, screenshot/catat hasil dari minimal 3 percobaan berbeda.
4. Siapkan penjelasan singkat (untuk direview guru): bagian kode mana yang paling menantang, dan bagaimana cara mengatasinya.

## 6. Asesmen Formatif (Rubrik Proyek)

- [ ] **Kelengkapan fitur**: program mencakup input, proses (dengan percabangan/perulangan/fungsi), dan output yang sesuai studi kasus
- [ ] **Kebenaran logika**: hasil program sesuai harapan pada semua skenario uji
- [ ] **Penggunaan fungsi**: minimal 1 fungsi dengan parameter dan `return` dipakai secara bermakna (bukan asal ada)
- [ ] **Kerapian kode**: penamaan variabel jelas, ada komentar penjelas di bagian penting
- [ ] **Refleksi**: siswa bisa menjelaskan bagian kode yang sulit dan cara mengatasinya

## 7. Tantangan (opsional)

Tambahkan validasi input (misal: menolak angka negatif pada kalkulator, atau membatasi jumlah maksimal percobaan pada tebak angka) sebagai fitur tambahan di luar kriteria dasar.
