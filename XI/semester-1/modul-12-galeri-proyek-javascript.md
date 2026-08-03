# Modul 12 — Membangun Galeri Proyek dengan JavaScript

**Minggu ke:** 14 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Merender galeri proyek/portofolio secara dinamis dari array data menggunakan `.map()` dan DOM (memperdalam Modul 10).
- Menambahkan interaktivitas sederhana pada galeri (misalnya filter kategori proyek).
- Menyusun tampilan galeri yang rapi menggunakan CSS Flexbox (Modul 9).

## 2. Konsep Kunci

Modul ini memperdalam pola Modul 10 (render data ke HTML) khusus untuk kebutuhan **galeri proyek** — bagian paling penting dari sebuah Website Portofolio Pribadi, karena di sinilah karya-karya yang ingin ditampilkan benar-benar "dipajang".

## 3. Penjelasan

Data proyek portofolio biasanya punya lebih dari sekadar judul dan deskripsi — ada **kategori** (misalnya "Web", "Aplikasi Sederhana", "Tugas Sekolah") yang bisa dipakai untuk fitur filter, mengulang pola filter yang sudah dipelajari di Modul 5 dan Modul 6 (kali ini diterapkan ke tampilan, bukan hanya console).

```javascript
const daftarProyek = [
  { judul: "Landing Page Sekolah", kategori: "Web", deskripsi: "Halaman informasi sekolah sederhana." },
  { judul: "Kalkulator BMI", kategori: "Aplikasi Sederhana", deskripsi: "Menghitung indeks massa tubuh." },
  { judul: "To-Do List", kategori: "Aplikasi Sederhana", deskripsi: "Pengelola tugas harian." },
  { judul: "Company Profile", kategori: "Web", deskripsi: "Profil perusahaan fiktif untuk latihan." }
];

let kategoriAktif = "semua";

const renderGaleri = () => {
  let proyekTampil = daftarProyek.filter(p => {
    return kategoriAktif === "semua" || p.kategori === kategoriAktif;
  });

  let html = proyekTampil.map(p => `
    <article class="kartu">
      <span class="kategori-tag">${p.kategori}</span>
      <h3>${p.judul}</h3>
      <p>${p.deskripsi}</p>
    </article>
  `).join("");

  document.getElementById("galeriProyek").innerHTML = html;
};

const gantiFilter = (kategori) => {
  kategoriAktif = kategori;
  renderGaleri();
};

renderGaleri();
```

```html
<div class="filter-kategori">
  <button onclick="gantiFilter('semua')">Semua</button>
  <button onclick="gantiFilter('Web')">Web</button>
  <button onclick="gantiFilter('Aplikasi Sederhana')">Aplikasi Sederhana</button>
</div>
<div class="galeri-proyek" id="galeriProyek"></div>
```

## 4. Contoh

**Styling tombol filter dengan flexbox (Modul 9), menandai tombol yang sedang aktif:**
```css
.filter-kategori {
  display: flex;
  gap: 10px;
  margin-bottom: 16px;
}

.filter-kategori button {
  padding: 8px 16px;
  border: 1px solid #ccc;
  border-radius: 999px;
  background: white;
  cursor: pointer;
}

.kategori-tag {
  font-size: 0.8rem;
  color: #666;
}
```

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Bangun galeri proyek dengan minimal 5 data dummy (judul, kategori, deskripsi) dan minimal 3 kategori berbeda. Pastikan tombol filter bekerja dengan benar menggunakan `.filter()`.

**Tugas rumah:**
Ganti data dummy dengan proyek yang benar-benar (atau rencananya) pernah/akan dibuat siswa selama belajar Informatika (boleh proyek dari Kelas X, misalnya kalkulator, to-do list). Tambahkan gaya visual pada tombol filter yang sedang aktif (misalnya warna latar berbeda) menggunakan penambahan/pengecekan class di JavaScript.

## 6. Asesmen Formatif

- [ ] Galeri proyek dirender dari array data, bukan ditulis manual per kartu
- [ ] Fitur filter kategori berfungsi dengan benar menggunakan `.filter()`
- [ ] Tampilan galeri rapi dan responsif menggunakan flexbox

## 7. Tantangan (opsional)

Tambahkan fitur pencarian (`<input>` teks) yang menggabungkan `.filter()` berdasarkan kategori **dan** kata kunci pada judul/deskripsi sekaligus.
