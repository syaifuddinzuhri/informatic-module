# Modul 13 — Handoff untuk Developer: Inspect, Export, Spesifikasi Desain

**Minggu ke:** 15 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menjelaskan apa itu proses handoff dan mengapa penting dalam kolaborasi desainer-developer.
- Menggunakan mode Inspect di Figma untuk membaca ukuran, warna, jarak, dan properti CSS dari sebuah elemen.
- Mengekspor aset (gambar, ikon) dalam format dan resolusi yang tepat untuk development.
- Menyusun anotasi/spesifikasi tambahan yang tidak terlihat otomatis dari file Figma.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| Handoff | Proses menyerahkan file desain dari desainer ke developer, lengkap dengan spesifikasi teknis |
| Inspect (mode Inspect/Code) | Panel Figma yang menampilkan detail teknis elemen: ukuran, posisi, warna (hex), dan kode CSS setara |
| Export | Menyimpan elemen desain (gambar, ikon) menjadi file gambar (PNG, SVG, JPG) untuk dipakai di kode |
| Format vektor (SVG) | Format gambar yang tetap tajam di ukuran berapa pun, ideal untuk ikon dan logo |
| Format raster (PNG/JPG) | Format gambar berbasis pixel, ideal untuk foto |
| Redline/Anotasi | Catatan tambahan pada desain yang menjelaskan perilaku (misalnya "teks ini bisa maksimal 2 baris, lalu terpotong dengan ...") |

## 3. Penjelasan

### 3.1 Mengapa Handoff Penting?

Ingat kembali anatomi website dari Kelas XI (Modul 7): HTML (struktur), CSS (tampilan), JavaScript (perilaku). Semua yang sudah dirancang sepanjang semester ini di Figma — warna, jarak, ukuran, tipografi — pada akhirnya harus **diterjemahkan menjadi kode CSS** oleh developer (baik oleh diri sendiri, atau orang lain). Proses **handoff** memastikan penerjemahan ini akurat, tidak menebak-nebak "kira-kira warnanya apa" atau "kira-kira jaraknya berapa pixel".

### 3.2 Mode Inspect

Panel **Inspect** (biasanya di sisi kanan, tab terpisah dari Design/Prototype) menampilkan detail teknis elemen yang sedang dipilih:
- **Ukuran & posisi** — lebar, tinggi, jarak dari tepi frame (dalam pixel, siap dipakai sebagai nilai CSS).
- **Warna** — kode hex langsung bisa disalin, sudah sesuai dengan Color Style (Modul 10) jika dipakai.
- **Tipografi** — font family, size, weight, line-height, siap disalin ke properti CSS `font-*`.
- **Kode CSS** — Figma bahkan menampilkan potongan CSS otomatis (misalnya nilai `padding`, `gap`, `border-radius`) hasil terjemahan dari Auto Layout (Modul 5) — sangat mirip properti Flexbox yang sudah dipelajari di Kelas XI Modul 9!

Developer (atau siswa sendiri saat nanti mengimplementasikan desain ini menjadi kode) tinggal membuka mode Inspect, klik elemen yang ingin dikodekan, dan menyalin nilai-nilai yang dibutuhkan — jauh lebih akurat daripada mengira-ngira dari tampilan visual saja.

### 3.3 Export Aset

Untuk gambar dan ikon yang perlu dipakai langsung di kode (bukan sekadar dilihat di Figma):
1. Pilih elemen (gambar/ikon/logo) yang ingin diekspor.
2. Di panel kanan bagian bawah, klik **Export**, pilih format:
   - **SVG** — untuk ikon dan logo (tetap tajam di ukuran berapa pun, ukuran file kecil).
   - **PNG** — untuk gambar dengan transparansi atau elemen UI kompleks.
   - **JPG** — untuk foto (ukuran file lebih kecil dari PNG, tanpa transparansi).
3. Atur skala ekspor jika perlu (misalnya 1x, 2x untuk layar resolusi tinggi/retina).
4. Klik **Export [nama elemen]** untuk mengunduh file siap pakai.

### 3.4 Anotasi Tambahan

Tidak semua informasi bisa "dibaca otomatis" dari file Figma — misalnya perilaku saat teks terlalu panjang, atau urutan animasi yang kompleks. Kebiasaan baik: tambahkan **catatan/anotasi** langsung di canvas (teks kecil di luar frame, atau memakai fitur Comment Figma) menjelaskan hal-hal semacam ini, terutama untuk proyek yang akan dikerjakan/dilanjutkan oleh orang lain.

## 4. Contoh

**Langkah praktik: menyiapkan handoff untuk 1 layar dari Proyek Mini 2 (Modul 11).**
1. Buka mode Inspect pada frame "Halaman Utama".
2. Klik tombol utama, catat: ukuran, padding, corner radius, warna fill (hex), dan properti teksnya.
3. Ekspor logo/ikon yang dipakai sebagai SVG, dan gambar produk/foto sebagai PNG (skala 2x).
4. Tambahkan 1-2 anotasi teks di luar frame menjelaskan perilaku yang tidak terlihat jelas dari desain statis (misalnya "Tombol ini disabled jika form belum lengkap diisi").

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Buka mode Inspect pada 3 elemen berbeda dari desain sebelumnya (1 tombol, 1 teks, 1 kartu), catat seluruh nilai teknisnya (ukuran, warna hex, font, padding) dalam bentuk daftar sederhana.

**Tugas rumah:**
Siapkan paket handoff lengkap untuk salah satu halaman dari Proyek Mini 2 (Modul 11): ekspor seluruh ikon sebagai SVG dan gambar sebagai PNG, kumpulkan dalam satu folder, sertakan catatan spesifikasi (warna, tipografi utama) dalam bentuk dokumen singkat.

## 6. Asesmen Formatif

- [ ] Dapat membaca dan mencatat nilai ukuran, warna, dan tipografi lewat mode Inspect dengan tepat
- [ ] Aset diekspor dengan format yang sesuai kegunaannya (SVG untuk ikon/logo, PNG/JPG untuk foto)
- [ ] Anotasi tambahan (jika ada) jelas dan membantu, bukan sekadar mengulang apa yang sudah terlihat di desain
- [ ] Paket handoff tersusun rapi dan bisa dipahami tanpa penjelasan lisan tambahan

## 7. Tantangan (opsional)

Bandingkan properti Auto Layout (Modul 5) yang ditampilkan di mode Inspect dengan properti Flexbox CSS yang sudah dipelajari di Kelas XI (Modul 9) — buat daftar padanan (misalnya "gap" di Figma = `gap` di CSS, arah Auto Layout = `flex-direction`) untuk membuktikan bahwa keduanya secara konsep memang dirancang untuk saling "berbicara".
