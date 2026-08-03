# Modul 8 — CSS Dasar: Selector, Box Model, Warna & Tipografi

**Minggu ke:** 10 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menghubungkan CSS ke HTML menggunakan file eksternal.
- Menggunakan selector dasar (tag, class, id) untuk menentukan elemen yang diberi gaya.
- Menjelaskan dan menerapkan box model (content, padding, border, margin).
- Mengatur warna dan tipografi dasar (font, ukuran, perataan teks).

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| CSS (Cascading Style Sheets) | Bahasa untuk mengatur tampilan (warna, ukuran, tata letak) elemen HTML |
| Selector | Cara menunjuk elemen HTML mana yang akan diberi gaya (tag, `.class`, `#id`) |
| Box model | Cara browser menghitung ukuran elemen: content → padding → border → margin |
| `class` | Atribut HTML untuk mengelompokkan beberapa elemen yang diberi gaya sama |
| `id` | Atribut HTML untuk menandai satu elemen unik (hanya boleh dipakai sekali per halaman) |

## 3. Penjelasan

CSS menghubungkan diri ke HTML lewat tag `<link>` di bagian `<head>` — cara yang disarankan (dibanding menulis gaya langsung di tag HTML) karena memisahkan struktur (HTML) dari tampilan (CSS), membuat keduanya lebih mudah dikelola:

```html
<head>
  <link rel="stylesheet" href="style.css">
</head>
```

**Selector** menentukan elemen mana yang diberi gaya:
```css
/* selector tag — semua <h1> */
h1 {
  color: navy;
}

/* selector class — semua elemen dengan class="kartu" */
.kartu {
  padding: 16px;
}

/* selector id — HANYA elemen dengan id="judulUtama" */
#judulUtama {
  font-size: 2rem;
}
```
`class` boleh dipakai berulang pada banyak elemen (misalnya semua kartu proyek), sedangkan `id` hanya untuk satu elemen unik dalam satu halaman.

**Box model** menjelaskan bagaimana browser menghitung ukuran setiap elemen — dari dalam ke luar: **content** (isi), **padding** (jarak dalam ke isi), **border** (garis tepi), **margin** (jarak ke elemen lain):
```css
.kartu {
  padding: 16px;
  border: 1px solid #ccc;
  margin: 12px;
}
```

**Warna dan tipografi dasar:**
```css
body {
  font-family: Arial, sans-serif;
  color: #333;
  background-color: #f9f9f9;
}

h1 {
  font-size: 2rem;
  text-align: center;
}
```

## 4. Contoh

**Menstyle kerangka HTML dari Modul 7:**
```css
body {
  font-family: Arial, sans-serif;
  margin: 0;
  color: #222;
}

header {
  background-color: #2c3e50;
  color: white;
  padding: 20px;
}

section {
  padding: 24px;
}

.kartu {
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 16px;
  margin-bottom: 12px;
}

footer {
  background-color: #eee;
  padding: 16px;
  text-align: center;
}
```
Tambahkan `class="kartu"` pada setiap `<article>` di section "Proyek" (Modul 7) agar gaya di atas berlaku.

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Buat file `style.css` dan hubungkan ke kerangka HTML Modul 7. Terapkan warna latar untuk header dan footer, atur padding/margin agar konten tidak menempel ke tepi layar, dan atur tipografi dasar (font-family, ukuran judul).

**Tugas rumah:**
Tambahkan class `.kartu` pada setiap `<article>` proyek, beri gaya box model (padding, border, border-radius) agar terlihat seperti "kartu". Uji dengan mengubah nilai padding/margin dan amati perubahan tata letak.

## 6. Asesmen Formatif

- [ ] CSS dihubungkan lewat file eksternal (`<link>`), bukan gaya inline
- [ ] Selector class dipakai untuk elemen berulang (kartu proyek), selector id untuk elemen unik
- [ ] Box model diterapkan dengan benar (padding di dalam border, margin di luar border)
- [ ] Warna dan tipografi dasar diterapkan secara konsisten di seluruh halaman

## 7. Tantangan (opsional)

Cari tahu properti `box-sizing: border-box;` — bagaimana properti ini mengubah cara box model dihitung, dan mengapa banyak developer menambahkannya sebagai pengaturan dasar di awal file CSS mereka?
