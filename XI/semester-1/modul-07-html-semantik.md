# Modul 7 — HTML Semantik: Struktur Halaman Web Modern

**Minggu ke:** 9 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menjelaskan anatomi sebuah website: peran HTML, CSS, dan JavaScript serta bagaimana ketiganya bekerja sama.
- Menjelaskan struktur dasar dokumen HTML dan fungsi tag-tag umum.
- Menggunakan elemen semantik (`header`, `nav`, `main`, `section`, `article`, `footer`) untuk menyusun halaman yang bermakna.
- Menyusun kerangka halaman multi-bagian sebagai persiapan proyek Website Portofolio Pribadi.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| HTML (HyperText Markup Language) | Bahasa **struktur/kerangka** — menentukan konten apa saja yang ada di halaman dan bagaimana konten itu dikelompokkan |
| CSS (Cascading Style Sheets) | Bahasa **tampilan** — mengatur warna, ukuran, jarak, dan tata letak dari kerangka HTML |
| JavaScript | Bahasa **perilaku/interaktivitas** — membuat halaman merespons aksi pengguna (klik, ketik, submit) |
| HTML semantik | Elemen HTML yang namanya menjelaskan **makna** kontennya, bukan sekadar wadah kosong |
| `<header>` | Bagian pembuka halaman/bagian, biasanya berisi judul dan navigasi |
| `<nav>` | Kumpulan tautan navigasi utama |
| `<main>` | Konten utama halaman (hanya boleh satu per halaman) |
| `<section>` | Kelompok konten yang berkaitan dengan satu topik tertentu |
| `<article>` | Konten mandiri yang bisa berdiri sendiri, misalnya satu kartu proyek atau satu postingan |
| `<footer>` | Bagian penutup halaman/bagian, biasanya berisi info kontak/hak cipta |
| `<div>` / `<span>` | Elemen generik tanpa makna khusus, dipakai hanya saat tidak ada tag semantik yang cocok |

## 3. Penjelasan

### 3.1 Anatomi Sebuah Website: HTML, CSS, dan JavaScript

Sepanjang Kelas X, HTML hanya dipakai sebagai "wadah" pendukung JavaScript (`<script>`, form input) — belum dipelajari secara khusus sebagai bahasa penyusun struktur halaman. Sebelum masuk lebih dalam, penting dipahami dulu **anatomi** sebuah website: tiga bahasa berbeda yang selalu bekerja bersama, masing-masing dengan tanggung jawab sendiri.

Analogi yang mudah diingat — tubuh manusia:

| Bahasa | Peran | Analogi | Contoh isi |
|---|---|---|---|
| **HTML** | Struktur/kerangka | Tulang — menentukan bentuk dasar dan susunan bagian tubuh | `<header>`, `<h1>`, `<p>`, `<img>`, `<form>` |
| **CSS** | Tampilan | Kulit, pakaian, dan gaya rambut — menentukan bagaimana kerangka itu terlihat | warna, `font-family`, `padding`, `display: flex` |
| **JavaScript** | Perilaku/interaktivitas | Otot dan otak — membuat tubuh bisa bergerak dan merespons rangsangan | `addEventListener`, validasi form, mengubah `.innerHTML` |

Ketiganya **saling melengkapi, bukan saling menggantikan**:
- Tanpa HTML, tidak ada apa pun untuk ditampilkan atau digerakkan — CSS dan JavaScript tidak punya "kerangka" untuk bekerja.
- Tanpa CSS, halaman tetap bisa dibaca browser, tapi tampilannya polos — hanya teks hitam bertumpuk dari atas ke bawah, tanpa warna atau tata letak.
- Tanpa JavaScript, halaman tetap tampil rapi (jika sudah ada CSS), tapi **statis** — tombol tidak merespons klik, form tidak bisa divalidasi, data tidak bisa berubah tanpa reload halaman.

Contoh konkret satu elemen yang sama, dilihat dari tiga sisi:
```html
<!-- HTML: mendefinisikan APA elemen ini dan ISINYA -->
<button id="tombolKirim">Kirim Pesan</button>
```
```css
/* CSS: mendefinisikan bagaimana TAMPILANNYA */
#tombolKirim {
  background-color: #2c3e50;
  color: white;
  padding: 10px 20px;
  border-radius: 6px;
}
```
```javascript
// JavaScript: mendefinisikan apa yang terjadi saat DIKLIK
document.getElementById("tombolKirim").addEventListener("click", () => {
  alert("Pesan terkirim!");
});
```

Modul 7 ini fokus pada bagian **HTML (kerangka)**. Modul 8-9 akan membahas **CSS (tampilan)**, dan Modul 10 dan seterusnya kembali menghubungkan **JavaScript (perilaku)** ke kerangka HTML yang sudah disusun — ketiganya akan disatukan di proyek akhir semester (Modul 14): **Website Portofolio Pribadi**.

### 3.2 Struktur Dasar Dokumen HTML

Setiap halaman HTML memiliki kerangka dasar:
```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <title>Judul Halaman</title>
</head>
<body>
  <!-- seluruh konten yang tampak ada di sini -->
</body>
</html>
```

### 3.3 HTML Semantik

**HTML semantik** berarti memilih tag yang namanya sesuai dengan **peran** kontennya, bukan asal `<div>` di mana-mana. Keuntungannya: kode lebih mudah dibaca sesama programmer, lebih mudah dipelihara, dan lebih ramah untuk aksesibilitas (pembaca layar) serta mesin pencari.

```html
<body>
  <header>
    <h1>Nama Saya</h1>
    <nav>
      <a href="#tentang">Tentang</a>
      <a href="#proyek">Proyek</a>
      <a href="#kontak">Kontak</a>
    </nav>
  </header>

  <main>
    <section id="tentang">
      <h2>Tentang Saya</h2>
      <p>Saya siswa kelas XI yang sedang belajar membangun website...</p>
    </section>

    <section id="proyek">
      <h2>Proyek Saya</h2>
      <article>
        <h3>Proyek 1</h3>
        <p>Deskripsi singkat proyek pertama.</p>
      </article>
      <article>
        <h3>Proyek 2</h3>
        <p>Deskripsi singkat proyek kedua.</p>
      </article>
    </section>
  </main>

  <footer>
    <p id="kontak">Kontak: nama@email.com</p>
  </footer>
</body>
```

Perhatikan setiap `<section>` mewakili satu topik besar (Tentang, Proyek), dan setiap `<article>` di dalamnya mewakili satu unit konten mandiri (satu proyek) — pola ini akan langsung dipakai kembali di Modul 11-14.

## 4. Contoh

**Kapan memakai `<div>` vs tag semantik:** gunakan tag semantik (`section`, `article`, dst) untuk struktur besar yang punya makna jelas; `<div>` masih boleh dipakai untuk pengelompokan kecil yang murni keperluan styling (misalnya membungkus beberapa elemen agar mudah diatur dengan CSS Flexbox di Modul 9), tanpa makna semantik khusus.

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Buat kerangka HTML seperti contoh di atas (header+nav, main dengan minimal 2 section, footer), isi dengan data diri sendiri (nama, deskripsi singkat, 2 judul proyek dummy).

**Tugas rumah:**
Kembangkan kerangka tersebut menjadi rencana struktur lengkap untuk Website Portofolio Pribadi (proyek akhir semester, Modul 14): tentukan section apa saja yang akan ada (misalnya Beranda, Tentang Saya, Proyek, Kontak) dan apa isi masing-masing secara garis besar.

## 6. Asesmen Formatif

- [ ] Dapat menjelaskan peran HTML, CSS, dan JavaScript dalam anatomi sebuah website dengan kalimat/analogi sendiri
- [ ] Struktur dokumen HTML lengkap (doctype, head dengan title, body)
- [ ] Elemen semantik dipakai sesuai perannya (header untuk pembuka, main untuk konten utama, section untuk topik, article untuk unit konten mandiri, footer untuk penutup)
- [ ] Tautan navigasi (`<nav>`) mengarah ke bagian yang benar menggunakan `#id`

## 7. Tantangan (opsional)

Tambahkan elemen `<aside>` (untuk konten pelengkap, misalnya daftar skill/keahlian di samping bagian "Tentang Saya") dan jelaskan mengapa `<aside>` lebih tepat dipakai di sana dibanding `<section>` biasa.
