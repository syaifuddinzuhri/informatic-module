# Modul 10 — JavaScript & DOM: Menghubungkan Data ke Tampilan

**Minggu ke:** 12 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Mereview manipulasi DOM (Kelas X Modul 17) untuk mengambil dan mengubah elemen HTML.
- Merender (menampilkan) data dari array of objects ke HTML menggunakan `.map()` dan template literal.
- Menggabungkan HTML semantik (Modul 7), CSS Flexbox (Modul 9), dan JavaScript menjadi satu halaman yang datanya dikendalikan dari kode.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| DOM | Representasi halaman HTML sebagai struktur objek yang bisa dibaca/diubah JavaScript (Kelas X Modul 17) |
| `document.getElementById()` / `querySelector()` | Mengambil elemen HTML dari JavaScript |
| `.innerHTML` | Properti untuk mengubah isi HTML suatu elemen |
| Render dari data | Membuat tampilan HTML secara otomatis berdasarkan isi sebuah array/objek JavaScript |

## 3. Penjelasan

Sejauh ini, kartu-kartu proyek pada galeri (Modul 9) ditulis manual satu per satu di HTML. Modul ini mengubah pendekatannya: data proyek disimpan sebagai **array of objects** di JavaScript, lalu HTML-nya **dihasilkan otomatis** dari data tersebut menggunakan `.map()` (Modul 4) dan template literal (Kelas X Modul 10). Ini adalah pola paling penting menuju Modul 12 (Galeri Proyek) dan Modul 14 (Proyek Akhir).

```html
<section id="proyek">
  <h2>Proyek Saya</h2>
  <div class="galeri-proyek" id="galeriProyek"></div>
</section>
```

```javascript
const daftarProyek = [
  { judul: "Proyek 1", deskripsi: "Deskripsi singkat proyek pertama." },
  { judul: "Proyek 2", deskripsi: "Deskripsi singkat proyek kedua." },
  { judul: "Proyek 3", deskripsi: "Deskripsi singkat proyek ketiga." }
];

const renderProyek = () => {
  let html = daftarProyek.map(p => `
    <article class="kartu">
      <h3>${p.judul}</h3>
      <p>${p.deskripsi}</p>
    </article>
  `).join("");

  document.getElementById("galeriProyek").innerHTML = html;
};

renderProyek();
```

Keuntungan pendekatan ini terasa jelas saat data bertambah: menambah proyek baru cukup menambah satu objek ke `daftarProyek`, **tanpa menulis ulang HTML** — `renderProyek()` akan otomatis menampilkannya.

## 4. Contoh

**Menambahkan properti gambar/link, dan merender atribut dinamis:**
```javascript
const daftarProyek = [
  { judul: "Website Sekolah", deskripsi: "Landing page sederhana.", link: "https://contoh.com/proyek1" },
  { judul: "Kalkulator BMI", deskripsi: "Aplikasi kecil menghitung BMI.", link: "https://contoh.com/proyek2" }
];

const renderProyek = () => {
  let html = daftarProyek.map(p => `
    <article class="kartu">
      <h3>${p.judul}</h3>
      <p>${p.deskripsi}</p>
      <a href="${p.link}" target="_blank">Lihat proyek</a>
    </article>
  `).join("");

  document.getElementById("galeriProyek").innerHTML = html;
};

renderProyek();
```
Perhatikan `${p.link}` disisipkan langsung ke atribut `href` — template literal bekerja sama fleksibelnya di dalam atribut HTML maupun teks biasa.

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Ubah galeri proyek pada kerangka HTML Modul 7-9 agar kontennya dihasilkan dari sebuah array `daftarProyek` (JavaScript), bukan ditulis manual di HTML. Tambahkan minimal 4 proyek dummy ke array tersebut.

**Tugas rumah:**
Tambahkan properti `teknologi` (array kecil, misal `["HTML", "CSS", "JavaScript"]`) pada tiap objek proyek. Render properti ini sebagai daftar tag kecil di dalam kartu menggunakan `.map()` bersarang (map di dalam map: satu untuk daftar proyek, satu lagi untuk daftar teknologi tiap proyek).

## 6. Asesmen Formatif

- [ ] Data proyek disimpan sebagai array of objects di JavaScript, bukan ditulis manual di HTML
- [ ] `.map()` dan template literal digunakan untuk menghasilkan potongan HTML dari data
- [ ] Menambah/mengubah data di array langsung tercermin di tampilan setelah `renderProyek()` dipanggil ulang

## 7. Tantangan (opsional)

Tambahkan tombol "Tampilkan Semua"/"Tampilkan 2 Saja" yang mengatur berapa banyak proyek yang dirender, menggunakan `.slice()` pada `daftarProyek` sebelum di-`map()`.
