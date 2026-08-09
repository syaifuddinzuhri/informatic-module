# Modul 12 — Usability & Aksesibilitas dalam Desain

**Minggu ke:** 14 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menjelaskan prinsip dasar usability (kemudahan pemakaian) dalam desain antarmuka.
- Menerapkan prinsip aksesibilitas dasar: kontras warna dan ukuran teks yang terbaca.
- Melakukan uji coba sederhana (usability testing informal) terhadap prototype yang sudah dibuat.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| Usability | Seberapa mudah dan efisien pengguna bisa menyelesaikan tugasnya memakai sebuah desain |
| Aksesibilitas | Sejauh mana desain bisa dipakai oleh sebanyak mungkin orang, termasuk yang punya keterbatasan penglihatan/motorik |
| Kontras warna | Perbedaan kecerahan antara warna teks dan warna latar belakang — kontras rendah membuat teks sulit dibaca |
| Touch target | Area sentuh minimal sebuah elemen interaktif (tombol, ikon) agar mudah disentuh, terutama di layar mobile |
| Usability testing | Proses mengamati pengguna nyata mencoba sebuah desain untuk menemukan bagian yang membingungkan |

## 3. Penjelasan

### 3.1 Prinsip Dasar Usability

Beberapa prinsip usability yang mudah diterapkan pemula (diringkas dari heuristik desain yang umum dipakai industri):
- **Konsistensi** — elemen yang sama fungsinya harus terlihat sama di seluruh halaman (tombol utama selalu warna yang sama, ikon yang sama artinya sama di semua tempat).
- **Umpan balik jelas** — setiap aksi pengguna (klik tombol, mengisi form) sebaiknya memberi tanda bahwa aksinya "diterima" (misalnya perubahan warna tombol, pesan konfirmasi).
- **Mencegah kesalahan** — desain form yang jelas labelnya, tombol destruktif (misalnya "Hapus Akun") dibuat berbeda tampilan dari tombol biasa agar tidak tertekan tanpa sengaja.
- **Kesederhanaan** — jangan menampilkan terlalu banyak pilihan/informasi sekaligus dalam satu layar; utamakan yang paling relevan dengan tujuan pengguna saat itu.

### 3.2 Aksesibilitas — Kontras Warna

Salah satu masalah aksesibilitas paling umum: teks dengan kontras rendah terhadap latar belakang (misalnya abu-abu muda di atas putih) sulit dibaca, terutama bagi pengguna dengan gangguan penglihatan atau saat layar dilihat di kondisi cahaya terang.

Standar umum yang dipakai industri (WCAG — Web Content Accessibility Guidelines): rasio kontras minimal **4.5:1** untuk teks berukuran normal. Alat bantu memeriksa ini bisa berupa plugin Figma (dari Modul 8) atau situs pengecek kontras — cukup masukkan kode warna teks dan latar, alat akan menunjukkan apakah kontrasnya lolos standar.

### 3.3 Aksesibilitas — Ukuran Teks & Touch Target

- **Ukuran teks minimal** — body text sebaiknya tidak lebih kecil dari 14px (Modul 4) agar tetap nyaman dibaca di layar kecil.
- **Touch target minimal** — untuk desain mobile, elemen yang bisa disentuh (tombol, ikon) sebaiknya berukuran minimal sekitar 44×44px, meski secara visual mungkin terlihat lebih kecil — beri padding yang cukup di sekitar ikon kecil agar area sentuhnya tetap luas.

### 3.4 Usability Testing Informal

Sebelum sebuah desain "dianggap selesai", cara sederhana mengujinya: minta 2-3 orang lain (teman sekelas) mencoba prototype (Modul 9) lewat Present mode, berikan satu tugas spesifik (misalnya "coba pesan makanan lewat aplikasi ini"), amati di mana mereka bingung atau tersendat — **tanpa memberi petunjuk**. Kebingungan yang muncul adalah sinyal bagian desain yang perlu diperbaiki.

## 4. Contoh

**Langkah praktik: audit kontras dan usability pada Proyek Mini 2 (Modul 11).**
1. Ambil desain UI dari Modul 11, periksa 3-4 kombinasi warna teks-latar yang dipakai menggunakan alat cek kontras.
2. Perbaiki kombinasi yang gagal standar (misalnya dengan menggelapkan warna teks atau mencerahkan latar).
3. Minta 1 teman mencoba prototype lewat Present mode dengan 1 tugas spesifik, catat bagian mana yang membuat mereka ragu/bingung.

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Periksa kontras warna pada minimal 4 kombinasi teks-latar dari desain sebelumnya menggunakan alat cek kontras. Catat mana yang lolos dan mana yang perlu diperbaiki, lalu perbaiki yang gagal.

**Tugas rumah:**
Lakukan usability testing informal dengan 1-2 orang (teman/keluarga) terhadap prototype Modul 11 — beri instruksi tugas tanpa petunjuk, amati dan catat minimal 2 hal yang membingungkan mereka. Tuliskan rencana perbaikan singkat berdasarkan temuan ini.

## 6. Asesmen Formatif

- [ ] Dapat menjelaskan minimal 3 prinsip usability dengan kalimat sendiri
- [ ] Kontras warna teks-latar pada desain sendiri sudah diperiksa dan diperbaiki bila perlu
- [ ] Memahami konsep touch target minimal untuk desain mobile
- [ ] Melakukan usability testing informal dan mencatat temuan secara jujur (termasuk hal yang tidak berjalan baik)

## 7. Tantangan (opsional)

Revisi Proyek Mini 2 (Modul 11) berdasarkan temuan usability testing — dokumentasikan perubahan yang dilakukan (sebelum vs sesudah) sebagai bukti proses iterasi desain, sebuah kebiasaan penting dalam praktik UI/UX profesional.
