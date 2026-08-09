# Modul 9 — Prototyping & Interaksi

**Minggu ke:** 11 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menjelaskan tujuan prototype dalam proses desain (mensimulasikan pengalaman pengguna sebelum coding).
- Menghubungkan antar frame menggunakan mode Prototype di Figma.
- Menerapkan interaksi dasar (On Click/Tap, transisi) dan menjalankan simulasi prototype (Present mode).

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| Prototype | Simulasi interaktif dari desain statis, memungkinkan "diklik-klik" seperti aplikasi sungguhan |
| Mode Prototype | Mode kerja di Figma (terpisah dari mode Design) khusus untuk menghubungkan antar frame |
| Connection/Interaction | Panah penghubung dari satu elemen ke frame tujuan, dengan trigger dan aksi tertentu |
| Trigger | Kejadian yang memicu perpindahan, misalnya **On Click**, **On Drag**, **While Hovering** |
| Transition | Efek animasi perpindahan antar frame, misalnya **Instant**, **Dissolve**, **Slide In** |
| Present mode | Tampilan simulasi penuh layar untuk mencoba prototype seperti pengguna sungguhan |

## 3. Penjelasan

### 3.1 Dari Wireframe ke Prototype

Modul 7 menyusun **user flow** sebagai diagram statis (kotak dan panah di atas kertas/canvas). **Prototype** mengubah alur itu menjadi **benar-benar bisa dicoba** — mengklik sebuah tombol di Figma akan benar-benar "berpindah" ke frame lain, mensimulasikan pengalaman memakai aplikasi sungguhan sebelum satu baris kode pun ditulis.

### 3.2 Menghubungkan Frame di Mode Prototype

Langkah dasar:
1. Pindah ke tab **Prototype** di panel kanan atas Figma (sebelah tab Design).
2. Pilih elemen yang akan jadi "tombol" (misalnya tombol "Masuk"), akan muncul lingkaran kecil di tepi elemen.
3. Drag lingkaran kecil tersebut ke frame tujuan (misalnya frame "Halaman Utama").
4. Atur **Trigger** (biasanya **On Click** untuk tombol/tautan) dan **Transition** (misalnya **Smart Animate** atau **Slide In** untuk kesan halus).
5. Ulangi untuk semua tombol/tautan yang perlu berpindah frame, mengikuti user flow yang sudah dipetakan (Modul 7).

### 3.3 Mencoba Prototype (Present Mode)

Setelah koneksi antar frame selesai, klik tombol **Present** (ikon segitiga play, pojok kanan atas) untuk membuka simulasi layar penuh. Di sini, klik tombol-tombol yang sudah dihubungkan seperti benar-benar memakai aplikasi — inilah cara utama **menguji apakah alur desain sudah masuk akal** sebelum diserahkan ke tahap development.

Present mode juga bisa dibagikan lewat tautan (Share) kepada orang lain (misalnya guru atau teman) untuk dicoba tanpa perlu membuka file Figma editornya langsung — berguna untuk sesi presentasi/uji coba (dibahas lebih lanjut di Modul 12).

## 4. Contoh

**Langkah praktik: membuat prototype sederhana dari 3 wireframe/UI Login (Modul 7-8).**
1. Siapkan 3 frame: "Halaman Login", "Halaman Daftar", "Halaman Utama".
2. Di mode Prototype, hubungkan tombol "Masuk" pada frame Login → frame "Halaman Utama" (trigger On Click, transition Smart Animate).
3. Hubungkan teks tautan "Daftar di sini" pada frame Login → frame "Halaman Daftar" (trigger On Click, transition Instant).
4. Hubungkan tombol "Kembali"/"Sudah punya akun? Masuk" pada frame Daftar → kembali ke frame Login.
5. Klik **Present**, coba seluruh alur: dari Login → Daftar → kembali ke Login → Masuk → Halaman Utama.

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Hubungkan minimal 3 frame yang sudah dibuat sebelumnya (Modul 7-8) menjadi satu alur prototype yang bisa dicoba lewat Present mode. Uji coba sendiri — pastikan tidak ada tombol yang "buntu" (tidak terhubung ke mana pun).

**Tugas rumah:**
Lengkapi prototype menjadi alur penuh sesuai user flow yang dibuat di Modul 7 (minimal 4-5 frame terhubung). Coba variasikan minimal 2 jenis transition berbeda (misalnya Instant untuk perpindahan tab, Slide In untuk membuka halaman baru) dan jelaskan alasan pemilihannya.

## 6. Asesmen Formatif

- [ ] Semua tombol/tautan penting terhubung ke frame tujuan yang benar (tidak ada yang "buntu")
- [ ] Trigger dipilih sesuai konteks interaksi (On Click untuk tombol, dst)
- [ ] Prototype bisa dicoba secara lancar lewat Present mode mengikuti user flow yang direncanakan
- [ ] Dapat menjelaskan alasan pemilihan jenis transition untuk interaksi tertentu

## 7. Tantangan (opsional)

Coba fitur **Overlay** (alih-alih berpindah frame penuh) untuk mensimulasikan pop-up/modal (misalnya konfirmasi "Apakah Anda yakin ingin keluar?") yang muncul di atas frame yang sedang aktif, tanpa berpindah halaman sepenuhnya.
