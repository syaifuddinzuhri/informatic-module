# Modul 5 — Components, Variants & Auto Layout

**Minggu ke:** 6 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Membuat Component dan menggunakan Instance-nya secara berulang.
- Membuat Variants untuk satu component yang punya beberapa kondisi/state (misalnya tombol: default, hover, disabled).
- Menerapkan Auto Layout agar elemen tersusun rapi secara otomatis dan mudah menyesuaikan ukuran.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| Component (Master Component) | Elemen "template" utama yang bisa digandakan berulang kali |
| Instance | Salinan dari sebuah component — bisa disesuaikan sedikit, tapi tetap "terhubung" ke master |
| Variants | Beberapa versi berbeda dari satu component (misalnya tombol Primary/Secondary, atau state Default/Hover/Disabled), dikelompokkan jadi satu set yang bisa dipilih lewat dropdown |
| Auto Layout | Fitur Figma yang mengatur jarak, arah, dan ukuran elemen secara otomatis mengikuti isinya |

## 3. Penjelasan

### 3.1 Components & Instances — Elemen yang Bisa Dipakai Ulang

Bayangkan tombol "Kirim" dipakai di 10 halaman berbeda. Tanpa Component, mengubah warnanya berarti mengedit satu per satu di 10 tempat. Dengan **Component**:

1. Buat desain tombol seperti biasa (rectangle + teks, sudah rapi dengan prinsip Modul 4).
2. Pilih elemen tersebut, klik ikon **Create Component** (atau `Ctrl/Cmd + Alt/Opt + K`) — elemen berubah menjadi Component utama (ditandai ikon berlian ungu).
3. Salin (`Ctrl/Cmd + C` lalu `V`, atau drag dari panel Assets) untuk membuat **Instance** di tempat lain — instance ini otomatis mengikuti perubahan pada Component utamanya.

Jika Component utama diubah warnanya, **semua instance ikut berubah otomatis** — inilah kekuatan utama Component: konsistensi dan efisiensi mengedit.

### 3.2 Variants — Banyak Versi dalam Satu Set

Sebuah tombol biasanya butuh beberapa versi: warna Primary vs Secondary, atau state Default vs Disabled. **Variants** mengelompokkan versi-versi ini menjadi satu set yang bisa dipilih lewat dropdown di panel kanan, tanpa perlu Component terpisah untuk tiap versi:

1. Buat beberapa Component tombol dengan tampilan berbeda (Primary, Secondary, Disabled).
2. Pilih semuanya, klik **Combine as Variants**.
3. Beri nama properti yang jelas (misalnya `Type=Primary`, `Type=Secondary`, `State=Disabled`) agar mudah dipilih saat dipakai.

### 3.3 Auto Layout — Menyusun Otomatis

**Auto Layout** (`Shift + A` pada elemen terpilih) mengubah sekumpulan elemen menjadi "kontainer pintar" yang:
- Otomatis mengatur jarak antar elemen (**gap**) secara konsisten.
- Otomatis mengatur arah susunan (**horizontal** atau **vertical**), setara `flex-direction` di CSS (Kelas XI Modul 9) — konsep ini akan terasa sangat familiar bagi yang sudah belajar Flexbox.
- Otomatis membesar/mengecil mengikuti isi (**Hug contents**) atau mengikuti ukuran frame (**Fill container**).
- Punya **padding** yang bisa diatur, setara padding CSS (Kelas XI Modul 8).

Auto Layout adalah alasan utama kartu/tombol yang dibuat dengan benar akan **otomatis merapikan diri** meski teksnya diganti jadi lebih panjang/pendek — sangat berbeda dari elemen biasa yang harus dirapikan manual setiap kali isinya berubah.

## 4. Contoh

**Langkah praktik: membuat Component tombol dengan Variants dan Auto Layout.**
1. Buat rectangle dengan teks "Kirim" di dalamnya, rapikan dengan prinsip Modul 4 (warna primer, padding 8pt grid).
2. Pilih rectangle + teks, terapkan **Auto Layout** (`Shift + A`) — atur padding horizontal 24, padding vertikal 12, gap (jika ada ikon) 8.
3. Jadikan Component (`Ctrl/Cmd + Alt/Opt + K`), beri nama "Button".
4. Duplikat, ubah warna fill jadi abu-abu untuk versi "Secondary", dan buat versi "Disabled" dengan opacity lebih rendah.
5. Pilih ketiga Component tombol, **Combine as Variants**, beri nama properti `Type` dengan pilihan Primary/Secondary/Disabled.
6. Buat beberapa Instance dari Component ini di frame lain, coba ganti pilihan Variant-nya lewat panel kanan.

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Buat 1 Component tombol dengan Auto Layout (padding dan gap sesuai 8pt grid). Buat minimal 3 Instance di tempat berbeda, ubah teks salah satu instance dan amati bagaimana Auto Layout otomatis menyesuaikan lebar tombol.

**Tugas rumah:**
Kembangkan tombol tersebut menjadi Variants dengan minimal 3 versi (misalnya Primary/Secondary/Disabled, atau Small/Medium/Large). Buat juga 1 Component "Kartu Produk" (gambar placeholder + judul + harga) menggunakan Auto Layout vertikal.

## 6. Asesmen Formatif

- [ ] Component dan Instance dipakai dengan benar — perubahan pada Component induk tercermin di semua Instance
- [ ] Variants dikelompokkan dengan penamaan properti yang jelas
- [ ] Auto Layout diterapkan dengan padding dan gap konsisten (mengikuti 8pt grid dari Modul 4)
- [ ] Elemen dengan Auto Layout menyesuaikan ukuran secara otomatis saat isinya berubah

## 7. Tantangan (opsional)

Buat Component "Input Field" (kotak form dengan label) menggunakan Auto Layout arah vertikal, lalu buat Variants untuk state "Default", "Focused" (border lebih tebal/berwarna), dan "Error" (border merah + teks keterangan error kecil di bawahnya).
