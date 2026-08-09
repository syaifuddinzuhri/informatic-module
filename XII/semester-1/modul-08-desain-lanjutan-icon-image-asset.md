# Modul 8 — Desain UI Lanjutan: Icon, Image & Asset Management

**Minggu ke:** 10 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menggunakan ikon dari library bawaan/plugin Figma secara konsisten.
- Mengelola gambar (image fill, crop, penempatan) di dalam desain.
- Menggunakan plugin dasar Figma untuk mempercepat alur kerja desain.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| Icon library | Kumpulan ikon siap pakai (misalnya set ikon dari plugin) yang bisa langsung disisipkan ke desain |
| Image fill | Cara mengisi sebuah shape dengan gambar (bukan warna polos) |
| Crop | Memotong/menyesuaikan bagian gambar yang ditampilkan di dalam sebuah shape |
| Plugin | Alat tambahan pihak ketiga yang bisa dipasang di Figma untuk memperluas fungsinya (ikon, gambar dummy, dsb) |

## 3. Penjelasan

### 3.1 Ikon — Konsistensi Gaya Visual

Ikon adalah elemen kecil yang sering luput diperhatikan tapi berdampak besar pada kesan profesional sebuah desain. Prinsip penting: **gunakan satu gaya ikon yang konsisten** di seluruh desain (misalnya semua ikon bergaya "outline" tipis, atau semua bergaya "filled/solid") — jangan mencampur gaya berbeda dalam satu halaman.

Figma menyediakan ikon dasar lewat menu **Resources → Icons**, dan banyak set ikon lengkap tersedia sebagai **plugin** gratis (misalnya set ikon populer) yang bisa dipasang lewat menu **Plugins**.

### 3.2 Gambar — Image Fill dan Crop

Untuk menampilkan gambar (foto produk, ilustrasi, foto profil), teknik paling umum di Figma adalah **Image Fill**:
1. Buat shape (rectangle/ellipse) dengan ukuran dan bentuk yang diinginkan.
2. Pada panel Fill, pilih **Image** (bukan Solid), lalu upload gambar.
3. Gunakan opsi **Fill/Fit/Crop** untuk mengatur bagaimana gambar menyesuaikan bentuk shape-nya — **Fill** akan memotong bagian gambar yang berlebih agar mengisi penuh shape tanpa distorsi (paling umum dipakai).

Teknik ini menggantikan placeholder abu-abu dari tahap wireframe (Modul 7) dengan gambar sungguhan pada tahap UI Design.

### 3.3 Plugin — Mempercepat Alur Kerja

Beberapa kategori plugin yang umum dipakai pemula:
- **Konten dummy** — plugin yang mengisi teks/nama/gambar dummy secara otomatis (menghemat waktu dibanding mengetik "Lorem ipsum" manual berulang kali).
- **Ikon** — set ikon lengkap dengan gaya konsisten.
- **Pengecekan desain** — misalnya plugin cek kontras warna (bekal untuk Modul 12).

Cara memasang: buka menu **Plugins → Browse plugins in Community**, cari nama plugin, klik **Install/Run**.

## 4. Contoh

**Langkah praktik: melengkapi wireframe Modul 7 menjadi UI dengan ikon dan gambar.**
1. Ambil salah satu wireframe "Halaman Utama" dari Modul 7 (duplikat dulu agar wireframe aslinya tidak berubah).
2. Ganti kotak placeholder foto produk dengan Image Fill (gunakan gambar dummy dari plugin atau unggahan sendiri).
3. Tambahkan ikon (misalnya ikon keranjang belanja, ikon pencarian) dari Resources/plugin, pastikan semuanya bergaya sama (outline atau filled, pilih salah satu).
4. Terapkan warna dan tipografi dari Modul 4 untuk melengkapi tampilan visual.

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Pasang minimal 1 plugin ikon dari Community, sisipkan minimal 4 ikon berbeda ke dalam salah satu desain yang sudah dibuat sebelumnya, pastikan gaya ikonnya konsisten.

**Tugas rumah:**
Ubah 1 wireframe dari Modul 7 (tugas rumah) menjadi desain UI penuh: ganti seluruh placeholder dengan gambar (Image Fill) dan ikon yang konsisten, lengkapi dengan warna dan tipografi dari Modul 4.

## 6. Asesmen Formatif

- [ ] Ikon yang dipakai bergaya konsisten di seluruh desain (tidak mencampur outline dan filled)
- [ ] Image Fill diterapkan dengan benar (gambar tidak gepeng/distorsi akibat salah pengaturan Fill/Fit)
- [ ] Minimal 1 plugin berhasil dipasang dan dipakai dalam proses desain

## 7. Tantangan (opsional)

Buat sebuah Component ikon (menghubungkan ke Modul 5) dari salah satu ikon yang dipakai, agar bisa dipakai ulang secara konsisten sebagai Instance di berbagai bagian desain, alih-alih menyalin ikon mentah berulang kali.
