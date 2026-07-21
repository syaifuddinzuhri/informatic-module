# Modul 7 — Pengenalan JavaScript: Lingkungan Kerja & Sintaks Dasar

**Minggu ke:** 9 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menjelaskan apa itu JavaScript dan mengapa dijalankan di browser.
- Menjalankan kode JavaScript pertama melalui Console browser dan file HTML.
- Menuliskan komentar dan mengenali aturan dasar sintaks JavaScript (titik koma, huruf besar/kecil, kurung kurawal).

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| JavaScript | Bahasa pemrograman yang berjalan di browser (sisi klien) untuk membuat halaman web interaktif |
| Console | Panel di DevTools browser untuk menjalankan JavaScript langsung dan melihat hasil/error |
| `<script>` | Tag HTML untuk menyisipkan atau memanggil kode JavaScript ke halaman web |
| Statement | Satu perintah/instruksi dalam kode, biasanya diakhiri titik koma `;` |
| Komentar | Catatan dalam kode yang diabaikan mesin, untuk penjelasan bagi manusia (`//` atau `/* */`) |

## 3. Penjelasan

JavaScript adalah "otak" interaktif dari halaman web: HTML menyusun struktur, CSS mengatur tampilan, JavaScript membuat halaman **merespons** — klik tombol, validasi form, animasi, dsb.

Ada dua cara mudah menjalankan JavaScript sebagai pemula:
1. **Browser Console** (klik kanan halaman → Inspect → tab Console) — cocok untuk eksperimen cepat baris demi baris.
2. **File HTML dengan tag `<script>`** — cara "sungguhan" menulis program yang bisa disimpan dan dijalankan ulang.

Aturan sintaks dasar yang perlu dibiasakan sejak awal:
- Setiap statement idealnya diakhiri titik koma `;` (opsional tapi jadi kebiasaan baik).
- JavaScript **case-sensitive**: `nama` dan `Nama` dianggap berbeda.
- Blok kode (isi fungsi, kondisi, perulangan) diapit kurung kurawal `{ }`.
- Komentar satu baris: `// ini komentar`. Komentar banyak baris: `/* ini komentar */`.

## 4. Contoh

**Cara 1 — Langsung di Console browser:**
```javascript
console.log("Halo, dunia!");
```
Ketik baris ini di Console lalu tekan Enter — hasil "Halo, dunia!" langsung muncul.

**Cara 2 — File HTML (`latihan.html`):**
```html
<!DOCTYPE html>
<html>
<head>
  <title>Latihan JavaScript</title>
</head>
<body>
  <h1>Buka Console untuk melihat hasil</h1>
  <script>
    // Ini adalah komentar, tidak dieksekusi
    console.log("Halo, dunia!");
    console.log("Ini baris kedua");
  </script>
</body>
</html>
```
Simpan file, buka dengan browser, lalu buka DevTools → Console untuk melihat hasil `console.log`.

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
1. Buka Console browser, coba jalankan `console.log("Nama saya ...")` dengan nama masing-masing.
2. Buat file `latihan.html` seperti contoh, tambahkan 3 baris `console.log` berisi: nama, kelas, dan cita-cita.

**Tugas rumah:**
Buat file HTML baru berisi minimal 5 baris `console.log` yang menceritakan tentang diri sendiri (hobi, makanan favorit, dll), lengkap dengan minimal 1 komentar menjelaskan bagian kode tersebut.

## 6. Asesmen Formatif

- [ ] Siswa dapat membuka dan menggunakan Console browser
- [ ] File HTML dengan tag `<script>` berhasil dijalankan tanpa error
- [ ] Komentar digunakan dengan benar dan tidak memengaruhi hasil program

## 7. Tantangan (opsional)

Cari tahu (searching singkat) apa perbedaan `console.log`, `console.warn`, dan `console.error` — coba ketiganya di Console dan amati tampilannya.
