# Modul 20 — Pengenalan PHP: Konsep Server-Side & Instalasi

**Minggu ke:** 7 (Semester 2) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menjelaskan perbedaan mendasar antara pemrograman sisi klien (JavaScript) dan sisi server (PHP).
- Menyiapkan lingkungan pengembangan PHP lokal (XAMPP/Laragon) atau alternatif daring.
- Menjalankan file PHP pertama dan menampilkan output dengan `echo`.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| Server-side | Kode yang dijalankan di server sebelum halaman dikirim ke browser pengguna |
| Client-side | Kode yang dijalankan di browser pengguna (seperti JavaScript yang sudah dipelajari) |
| PHP | Bahasa pemrograman server-side populer untuk membangun website dinamis |
| `<?php ?>` | Tag pembuka/penutup untuk menyisipkan kode PHP di dalam file |
| `echo` | Perintah PHP untuk menampilkan output ke halaman |
| Local server (XAMPP/Laragon) | Program yang mensimulasikan server web di komputer sendiri untuk menjalankan PHP |

## 3. Penjelasan

Sejauh ini seluruh kode berjalan **di browser pengguna** (client-side) — JavaScript. Tapi bagaimana ketika kita mengisi form pendaftaran online dan data itu harus disimpan atau diproses oleh pemilik website, bukan cuma tampil di layar kita? Di sinilah **server-side programming** dibutuhkan.

Perbedaan mendasar:
- **JavaScript (client-side)**: kode dikirim ke browser pengguna, lalu **browser pengguna** yang menjalankannya. Pengguna bisa melihat kodenya (View Source).
- **PHP (server-side)**: kode dijalankan **di server**, hasil (HTML biasa) yang dikirim ke browser. Pengguna **tidak bisa** melihat kode PHP aslinya — hanya hasil akhirnya.

Karena PHP butuh "server" untuk berjalan, file `.php` **tidak bisa** dibuka langsung dengan klik 2 kali seperti file `.html`. Perlu program seperti **XAMPP** atau **Laragon** yang menjalankan server lokal (Apache) di komputer.

Langkah instalasi (disesuaikan OS lab sekolah):
1. Unduh dan instal XAMPP (Windows/Mac) atau Laragon (Windows).
2. Jalankan modul Apache dari control panel XAMPP/Laragon.
3. Simpan file `.php` di folder `htdocs` (XAMPP) atau `www` (Laragon).
4. Buka browser, akses `http://localhost/nama_file.php`.

> Jika instalasi tidak memungkinkan di semua komputer lab, gunakan alternatif daring seperti replit.com (buat Repl PHP) atau onlinephpfunctions.com sebagai solusi sementara.

## 4. Contoh

**File `halo.php`:**
```php
<?php
echo "Halo, dunia PHP!";
echo "<br>";
echo "Ini baris kedua.";
?>
```

Diakses lewat `http://localhost/halo.php`, browser menampilkan teks tersebut sebagai HTML biasa — meskipun kodenya PHP, hasil yang dikirim ke browser tetaplah HTML.

**Menggabungkan PHP dan HTML dalam satu file:**
```php
<!DOCTYPE html>
<html>
<body>
  <h1>Halaman Pertamaku</h1>
  <?php
    echo "<p>Ini paragraf yang dibuat dari PHP.</p>";
  ?>
</body>
</html>
```

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Instal dan jalankan XAMPP/Laragon (atau alternatif daring), buat file `perkenalan.php` yang menampilkan nama, kelas, dan sekolah menggunakan beberapa `echo`.

**Tugas rumah:**
Buat file PHP yang menampilkan sebuah "kartu profil" sederhana menggunakan HTML + PHP (nama, hobi, cita-cita), dengan minimal 3 baris `echo` berbeda.

## 6. Asesmen Formatif

- [ ] Server lokal (XAMPP/Laragon) berhasil dijalankan dan file PHP dapat diakses lewat `localhost`
- [ ] Dapat menjelaskan perbedaan client-side (JavaScript) dan server-side (PHP) dengan kalimat sendiri
- [ ] `echo` digunakan dengan benar untuk menampilkan teks/HTML

## 7. Tantangan (opsional)

Coba tampilkan tanggal dan waktu saat ini menggunakan fungsi PHP `date("d-m-Y H:i:s")` di dalam `echo`.
