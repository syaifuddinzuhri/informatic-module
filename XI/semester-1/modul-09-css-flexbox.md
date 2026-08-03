# Modul 9 — CSS Layout: Flexbox untuk Menyusun Halaman

**Minggu ke:** 11 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menjelaskan konsep flexbox (container dan item).
- Menggunakan `display: flex`, `justify-content`, `align-items`, dan `flex-direction` untuk menyusun layout.
- Menerapkan flexbox pada navigasi horizontal dan susunan kartu (galeri).

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| Flexbox | Model layout CSS untuk menyusun elemen dalam satu baris atau satu kolom secara fleksibel |
| Flex container | Elemen induk yang diberi `display: flex` |
| Flex item | Elemen anak langsung dari flex container, otomatis mengikuti aturan flex |
| `flex-direction` | Menentukan arah susunan item: `row` (horizontal, default) atau `column` (vertikal) |
| `justify-content` | Mengatur posisi item pada sumbu utama (misalnya rata kiri/kanan/tengah/berjarak sama) |
| `align-items` | Mengatur posisi item pada sumbu silang (tegak lurus sumbu utama) |
| `flex-wrap` | Mengizinkan item "turun baris" jika tidak muat dalam satu baris |

## 3. Penjelasan

Modul 8 sudah mengatur warna, jarak, dan tipografi — tapi belum mengatur **posisi** elemen secara fleksibel (misalnya menu navigasi sejajar horizontal, atau kartu-kartu proyek tersusun rapi berdampingan). **Flexbox** menyelesaikan ini.

Konsepnya sederhana: beri `display: flex` pada elemen **pembungkus** (flex container), maka semua anak langsungnya (flex item) otomatis tersusun sejajar:

```css
nav {
  display: flex;
  gap: 16px;             /* jarak antar item */
  justify-content: center; /* item ditengah secara horizontal */
}
```

```html
<nav>
  <a href="#tentang">Tentang</a>
  <a href="#proyek">Proyek</a>
  <a href="#kontak">Kontak</a>
</nav>
```
Tanpa flexbox, tautan `<a>` di dalam `<nav>` akan tersusun sesuai perilaku HTML biasa (sejajar tapi menempel rapat, tidak rapi). Dengan `display: flex` + `gap`, tautan tersusun rapi dengan jarak yang konsisten.

**Menyusun galeri kartu proyek berdampingan, dengan `flex-wrap` agar responsif:**
```css
.galeri-proyek {
  display: flex;
  flex-wrap: wrap;     /* kartu "turun baris" jika layar sempit */
  gap: 20px;
}

.kartu {
  flex: 1 1 250px;      /* lebar dasar 250px, boleh mengecil/membesar */
}
```

## 4. Contoh

**Menggabungkan flexbox dengan kerangka HTML Modul 7 dan gaya Modul 8:**
```html
<section id="proyek">
  <h2>Proyek Saya</h2>
  <div class="galeri-proyek">
    <article class="kartu">
      <h3>Proyek 1</h3>
      <p>Deskripsi singkat proyek pertama.</p>
    </article>
    <article class="kartu">
      <h3>Proyek 2</h3>
      <p>Deskripsi singkat proyek kedua.</p>
    </article>
    <article class="kartu">
      <h3>Proyek 3</h3>
      <p>Deskripsi singkat proyek ketiga.</p>
    </article>
  </div>
</section>
```
```css
.galeri-proyek {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
}

.kartu {
  flex: 1 1 250px;
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 16px;
}
```
Perhatikan `<div class="galeri-proyek">` di sini murni untuk keperluan styling (mengelompokkan kartu-kartu agar bisa diatur flexbox-nya) — sesuai catatan Modul 7 tentang kapan `<div>` masih boleh dipakai.

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Ubah `<nav>` pada kerangka HTML Modul 7 agar tautannya tersusun horizontal dan rapi menggunakan flexbox (`display: flex`, `gap`, `justify-content`).

**Tugas rumah:**
Bungkus kartu-kartu proyek dengan `<div class="galeri-proyek">`, terapkan flexbox dengan `flex-wrap: wrap` agar kartu tersusun rapi berdampingan dan otomatis turun baris di layar sempit. Uji dengan melebarkan/menyempitkan jendela browser.

## 6. Asesmen Formatif

- [ ] `display: flex` diterapkan pada elemen pembungkus (container) yang tepat
- [ ] Navigasi tersusun horizontal dan rapi menggunakan flexbox
- [ ] Galeri kartu proyek tersusun berdampingan dan responsif (`flex-wrap`) saat lebar layar berubah
- [ ] Dapat menjelaskan perbedaan `justify-content` dan `align-items` dengan kalimat sendiri

## 7. Tantangan (opsional)

Ubah `flex-direction` pada salah satu bagian halaman menjadi `column`, amati bagaimana `justify-content` dan `align-items` "bertukar peran" (karena sumbu utama berubah dari horizontal menjadi vertikal).
