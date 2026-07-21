# Modul 18 — Form HTML + Validasi JavaScript

**Minggu ke:** 4 (Semester 2) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Membuat form HTML sederhana dengan berbagai elemen input.
- Mengambil nilai input dari form menggunakan JavaScript.
- Menulis validasi dasar sebelum data "dikirim"/diproses (misal: field tidak boleh kosong).

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| Form | Elemen HTML untuk mengumpulkan input dari pengguna (`<form>`, `<input>`, dll) |
| `.value` | Properti untuk membaca isi sebuah elemen input |
| Validasi | Proses memastikan data yang dimasukkan pengguna sesuai aturan sebelum diproses |
| `preventDefault()` | Mencegah form melakukan reload halaman saat disubmit, agar JavaScript bisa mengambil alih proses |

## 3. Penjelasan

Modul ini menjembatani Semester 1 (JavaScript) dengan Semester 2 bagian PHP (mulai Modul 20): form adalah cara utama pengguna mengirim data ke sebuah program, baik diproses langsung di browser (JavaScript) maupun dikirim ke server (PHP).

Validasi di sisi JavaScript (**client-side**) berguna untuk memberi umpan balik cepat ke pengguna sebelum data benar-benar dikirim — misalnya menampilkan pesan error saat kolom nama dikosongkan.

```html
<form id="formDaftar">
  <input type="text" id="nama" placeholder="Nama lengkap">
  <input type="number" id="umur" placeholder="Umur">
  <button type="submit">Daftar</button>
</form>
<p id="hasil"></p>

<script>
  let form = document.getElementById("formDaftar");
  let hasil = document.getElementById("hasil");

  form.addEventListener("submit", function (event) {
    event.preventDefault(); // mencegah reload halaman

    let nama = document.getElementById("nama").value;
    let umur = document.getElementById("umur").value;

    if (nama === "" || umur === "") {
      hasil.textContent = "Nama dan umur wajib diisi!";
    } else if (Number(umur) < 0) {
      hasil.textContent = "Umur tidak valid!";
    } else {
      hasil.textContent = `Pendaftaran berhasil: ${nama}, ${umur} tahun.`;
    }
  });
</script>
```

## 4. Contoh

Contoh di atas menunjukkan pola umum validasi form:
1. Tangkap event `submit` pada `<form>`, cegah reload dengan `event.preventDefault()`.
2. Ambil semua nilai input dengan `.value`.
3. Cek satu per satu dengan `if/else if/else` — tampilkan pesan error yang spesifik untuk tiap kasus yang tidak valid.
4. Jika semua valid, jalankan aksi utama (di sini: tampilkan pesan sukses).

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Kembangkan contoh di atas: tambahkan validasi umur minimal 15 tahun (untuk pendaftaran siswa SMA), tampilkan pesan error khusus jika umur kurang dari itu.

**Tugas rumah:**
Buat form pendaftaran akun sederhana dengan 3 input: username, password, konfirmasi password. Validasi: semua field wajib diisi, dan password harus sama dengan konfirmasi password. Tampilkan pesan sesuai kondisi masing-masing.

## 6. Asesmen Formatif

- [ ] `event.preventDefault()` digunakan agar halaman tidak reload saat submit
- [ ] Validasi mengecek semua field yang relevan, bukan hanya satu
- [ ] Pesan error/sukses jelas dan sesuai kondisi yang terjadi (bukan pesan generik)

## 7. Tantangan (opsional)

Tambahkan validasi format sederhana: username harus minimal 5 karakter (`nama.length >= 5`).
