# Modul 3 — Frame, Alignment & Layout Dasar

**Minggu ke:** 4 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menjelaskan fungsi Frame sebagai representasi satu layar/halaman, serta ukuran umum device (desktop, tablet, mobile).
- Menggunakan Align & Distribute untuk merapikan posisi elemen secara presisi.
- Menjelaskan konsep Constraints dasar untuk elemen di dalam frame.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| Frame | Wadah berukuran tetap yang merepresentasikan satu layar/halaman (misalnya satu halaman mobile app) |
| Preset ukuran | Ukuran frame standar sesuai device umum (misalnya iPhone 14: 390×844, Desktop: 1440×1024) |
| Align (kiri/tengah/kanan/atas/bawah) | Merapikan posisi elemen relatif terhadap elemen lain atau terhadap frame |
| Distribute | Menyamakan jarak antar beberapa elemen secara otomatis |
| Constraints | Aturan bagaimana posisi/ukuran elemen menyesuaikan saat frame induknya berubah ukuran |

## 3. Penjelasan

### 3.1 Frame — Representasi Satu Layar

Frame (dari Modul 1) bukan sekadar "kotak besar" — ia mewakili **satu layar/halaman sungguhan** yang nanti akan dilihat pengguna di device tertentu. Karena itu, ukurannya sebaiknya mengikuti **ukuran device nyata**:

| Kategori | Contoh preset | Ukuran umum |
|---|---|---|
| Desktop/Website | Desktop | 1440×1024 atau 1920×1080 |
| Tablet | iPad | 768×1024 |
| Mobile | iPhone 14, Android Large | sekitar 390×844 |

Memilih ukuran yang sesuai sejak awal penting agar desain terasa realistis — sebuah tombol yang terlihat pas di frame Desktop bisa jadi terlalu kecil untuk disentuh di frame Mobile.

### 3.2 Align & Distribute — Merapikan Secara Presisi

Menggeser elemen dengan mouse saja rentan tidak presisi (miring beberapa pixel). Figma menyediakan alat **Align** (muncul di panel kanan saat 2+ elemen dipilih):
- **Align left/center/right** — merapikan elemen secara horizontal.
- **Align top/middle/bottom** — merapikan elemen secara vertikal.
- **Distribute horizontal/vertical spacing** — menyamakan jarak antar 3 atau lebih elemen secara otomatis.

Kombinasi align tengah horizontal + tengah vertikal terhadap frame akan menempatkan sebuah elemen **tepat di tengah frame** — teknik yang sangat sering dipakai.

### 3.3 Constraints — Pengantar Dasar

**Constraints** menentukan bagaimana sebuah elemen bereaksi saat frame induknya diubah ukurannya (misalnya melihat desain yang sama di lebar layar berbeda). Beberapa aturan dasar:
- **Left/Right/Top/Bottom** — elemen menempel pada jarak tetap dari sisi tertentu frame.
- **Center** — elemen tetap di tengah meski frame melebar.
- **Scale** — elemen ikut membesar/mengecil proporsional dengan frame.

Konsep ini akan terasa lebih penting lagi setelah mempelajari Auto Layout (Modul 5), yang mengotomatiskan sebagian besar pengaturan constraints secara lebih pintar.

## 4. Contoh

**Langkah praktik: menyusun 3 tombol sejajar dengan jarak sama menggunakan Align & Distribute.**
1. Buat frame Mobile baru (390×844).
2. Buat 3 rectangle kecil (masing-masing 100×40, berperan sebagai tombol), letakkan sembarang di dalam frame.
3. Pilih ketiganya (`Shift + klik`), gunakan **Align top** agar sejajar horizontal, lalu **Distribute horizontal spacing** agar jaraknya sama rata.
4. Pilih ketiga tombol + frame-nya, gunakan **Align horizontal center** terhadap frame agar kelompok tombol berada di tengah frame secara horizontal.

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Buat 1 frame Desktop, letakkan 4 kotak kecil (mewakili menu navigasi) secara acak, lalu rapikan menggunakan Align (sejajar) dan Distribute (jarak sama). Bandingkan hasil sebelum dan sesudah dirapikan.

**Tugas rumah:**
Buat 1 frame Mobile berisi susunan sederhana: judul di atas (align tengah horizontal terhadap frame), 3 kartu kecil tersusun vertikal dengan jarak sama (distribute vertical spacing), dan 1 tombol di bagian bawah (align tengah horizontal, menempel dekat sisi bawah frame).

## 6. Asesmen Formatif

- [ ] Frame dibuat dengan ukuran sesuai device yang dituju (bukan ukuran sembarang)
- [ ] Elemen dirapikan menggunakan Align, bukan digeser manual dengan mata
- [ ] Distribute digunakan dengan benar untuk menyamakan jarak 3+ elemen
- [ ] Dapat menjelaskan fungsi dasar Constraints dengan kalimat sendiri

## 7. Tantangan (opsional)

Buat 1 frame Desktop lebar, terapkan Constraints "Left & Right" pada sebuah elemen (misalnya bar navigasi), lalu ubah lebar frame secara manual — amati bagaimana elemen tersebut ikut melebar mengikuti frame, dibandingkan elemen lain yang constraint-nya "Left" saja (tetap ukuran tetap, hanya menempel di kiri).
