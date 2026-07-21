# Modul 26 — Menangani Form HTML dengan PHP

**Minggu ke:** 13 (Semester 2) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menjelaskan alur pengiriman data dari form HTML ke PHP menggunakan method `GET` dan `POST`.
- Mengambil data form dengan `$_GET` dan `$_POST`.
- Menggabungkan validasi sederhana (mirip Modul 18, versi server-side) untuk memproses data form.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| `method="GET"` | Data form dikirim lewat URL (terlihat di address bar), cocok untuk pencarian/filter |
| `method="POST"` | Data form dikirim tersembunyi di body request, cocok untuk data sensitif/input besar |
| `$_GET` | Array associative PHP berisi data yang dikirim lewat method GET |
| `$_POST` | Array associative PHP berisi data yang dikirim lewat method POST |
| `action` (pada form) | Menentukan file PHP mana yang akan memproses data saat form disubmit |
| `isset()` | Fungsi PHP mengecek apakah sebuah variabel/data sudah "ada" (misal, form sudah disubmit atau belum) |

## 3. Penjelasan

Ini adalah modul penghubung paling penting: form yang dipelajari di Modul 18 (validasi sisi klien dengan JavaScript) sekarang **benar-benar mengirim data ke server** untuk diproses PHP — persis alur kerja website sungguhan (misalnya form pendaftaran, form login, form komentar).

Alurnya:
1. Buat file HTML berisi `<form method="POST" action="proses.php">`.
2. Setiap `<input>` diberi atribut `name` — inilah "key" yang dipakai PHP untuk mengambil datanya.
3. File tujuan (`action`) mengambil data lewat `$_POST["nama_input"]`.

**File `form.html`:**
```html
<form method="POST" action="proses.php">
  <input type="text" name="nama" placeholder="Nama lengkap">
  <input type="number" name="umur" placeholder="Umur">
  <button type="submit">Kirim</button>
</form>
```

**File `proses.php`:**
```php
<?php
if (isset($_POST["nama"]) && isset($_POST["umur"])) {
    $nama = $_POST["nama"];
    $umur = $_POST["umur"];

    if ($nama === "" || $umur === "") {
        echo "Nama dan umur wajib diisi!";
    } else {
        echo "Halo, $nama! Umurmu $umur tahun.";
    }
}
?>
```

`isset()` penting untuk mencegah error saat file `proses.php` diakses langsung tanpa lewat form (data `$_POST` belum ada sama sekali).

Perbedaan `GET` vs `POST`: coba ganti `method="POST"` menjadi `method="GET"` dan bandingkan tampilan URL setelah submit — data akan terlihat di address bar (`proses.php?nama=Budi&umur=16`), yang menunjukkan mengapa `POST` lebih cocok untuk data yang tidak ingin ditampilkan di URL.

## 4. Contoh

**Menggabungkan form + PHP dalam satu file (self-processing form)** — pola yang sangat umum dipakai:
```php
<!DOCTYPE html>
<html>
<body>
  <form method="POST" action="">
    Nama: <input type="text" name="nama"><br>
    Nilai: <input type="number" name="nilai"><br>
    <button type="submit">Cek Kategori</button>
  </form>

  <?php
  if (isset($_POST["nama"]) && isset($_POST["nilai"])) {
      $nama = $_POST["nama"];
      $nilai = $_POST["nilai"];

      if ($nilai >= 85) {
          $kategori = "A";
      } elseif ($nilai >= 70) {
          $kategori = "B";
      } else {
          $kategori = "C";
      }

      echo "<p>$nama mendapat kategori: $kategori</p>";
  }
  ?>
</body>
</html>
```
`action=""` berarti form mengirim data ke dirinya sendiri — pola praktis untuk halaman kecil.

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Buat form self-processing (seperti contoh di atas) untuk menghitung luas dan keliling persegi panjang: input panjang dan lebar lewat form, tampilkan hasilnya di halaman yang sama setelah submit.

**Tugas rumah:**
Buat form pendaftaran (nama, umur, kelas) yang datanya diproses file PHP terpisah (`action="proses.php"`). Tambahkan validasi: jika umur di bawah 15, tampilkan pesan "Umur belum memenuhi syarat pendaftaran SMA".

## 6. Asesmen Formatif

- [ ] Atribut `name` pada setiap `<input>` sesuai dengan key yang diambil `$_POST`/`$_GET`
- [ ] `isset()` digunakan untuk mencegah error saat form belum disubmit
- [ ] Validasi data form berjalan sesuai skenario yang diuji (data valid dan tidak valid)

## 7. Tantangan (opsional)

Bandingkan pengalaman: buat 1 fitur yang sama (misal validasi field kosong) dua kali — sekali di sisi JavaScript (client-side, Modul 18) dan sekali di sisi PHP (server-side, modul ini). Diskusikan: mengapa aplikasi nyata sering memakai **keduanya sekaligus**?
