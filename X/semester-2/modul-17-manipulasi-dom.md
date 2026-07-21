# Modul 17 — Manipulasi DOM Dasar

**Minggu ke:** 3 (Semester 2) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menjelaskan apa itu DOM (Document Object Model) dan hubungannya antara HTML dan JavaScript.
- Mengambil elemen HTML menggunakan `document.getElementById()` / `document.querySelector()`.
- Mengubah isi/tampilan halaman dan merespons event klik dengan JavaScript.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| DOM | Representasi halaman HTML sebagai struktur objek yang bisa "dibaca" dan "diubah" JavaScript |
| `document.getElementById()` | Mengambil satu elemen HTML berdasarkan atribut `id` |
| `.innerHTML` / `.textContent` | Properti untuk membaca/mengubah isi teks/HTML suatu elemen |
| Event | Kejadian yang bisa direspons program, misal klik, ketik, submit form |
| `addEventListener()` | Mendaftarkan fungsi yang dijalankan ketika sebuah event terjadi pada elemen |

## 3. Penjelasan

Sampai sekarang, output program hanya muncul di Console atau `alert()` — belum benar-benar "menyatu" dengan tampilan halaman web. Modul ini adalah titik penting: JavaScript mulai **mengubah halaman web secara langsung**, inilah yang membuat website terasa hidup dan interaktif.

Browser merepresentasikan HTML sebagai **DOM** — semacam "pohon" elemen yang bisa diakses dan diubah lewat JavaScript. Langkah dasarnya:
1. **Ambil elemen** dari HTML (`document.getElementById("idElemen")`).
2. **Baca atau ubah** isinya (`.textContent`, `.innerHTML`, `.value` untuk input).
3. (Opsional) **Respons event**, misal saat tombol diklik (`addEventListener("click", fungsi)`).

## 4. Contoh

**File `dom.html`:**
```html
<!DOCTYPE html>
<html>
<body>
  <h1 id="judul">Judul Awal</h1>
  <p id="pesan">Ini pesan awal.</p>
  <button id="tombolUbah">Ubah Judul</button>

  <script>
    let judul = document.getElementById("judul");
    let pesan = document.getElementById("pesan");
    let tombol = document.getElementById("tombolUbah");

    tombol.addEventListener("click", function () {
      judul.textContent = "Judul Sudah Berubah!";
      pesan.textContent = "Tombol berhasil diklik pada " + new Date().toLocaleTimeString();
    });
  </script>
</body>
</html>
```

Jalankan file ini di browser, klik tombolnya, amati bagaimana teks berubah **tanpa reload halaman** — ini konsep inti interaktivitas web.

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Buat halaman HTML dengan sebuah `<p>` dan 2 tombol: "Tambah" dan "Kurang". Buat variabel `counter` dimulai dari 0. Setiap tombol "Tambah" diklik, `counter` bertambah 1 dan tampil di `<p>`; tombol "Kurang" mengurangi 1.

**Tugas rumah:**
Buat halaman HTML dengan sebuah `<input type="text">` dan tombol "Sapa". Saat tombol diklik, ambil nilai input (`.value`), tampilkan pesan sapaan (`"Halo, [nama]!"`) di sebuah elemen `<p>` menggunakan template literal.

## 6. Asesmen Formatif

- [ ] Elemen HTML berhasil diambil dengan `getElementById`/`querySelector` tanpa error `null`
- [ ] Perubahan tampilan terjadi sesuai event yang didefinisikan (klik, dst)
- [ ] Program menggabungkan konsep sebelumnya (variabel, fungsi) dengan manipulasi DOM

## 7. Tantangan (opsional)

Kembangkan latihan "Tambah/Kurang" agar counter tidak bisa kurang dari 0 (gunakan percabangan `if` sebelum mengurangi).
