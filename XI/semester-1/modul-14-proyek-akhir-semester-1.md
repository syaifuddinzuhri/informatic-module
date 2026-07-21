# Modul 14 — Proyek Akhir Semester 1

**Minggu ke:** 16 (Semester 1) | **Alokasi:** 2 JP (90 menit, dapat diperpanjang 1 pertemuan jika perlu)

---

## 1. Tujuan Pembelajaran

- Mengintegrasikan Fetch API, JSON, array methods modern, dan/atau class (Modul 7-13) dalam satu aplikasi web utuh.
- Merancang aplikasi yang mengambil data dari API publik dan menampilkannya secara interaktif.
- Menguji dan menyempurnakan aplikasi, termasuk menangani kondisi gagal memuat data.

## 2. Konsep Kunci

Modul ini adalah proyek integratif — menggabungkan seluruh materi Semester 1 Kelas XI: algoritma lanjutan (opsional dipakai bila relevan), array methods modern, arrow function, JSON, asynchronous, Fetch API, dan pengantar OOP.

## 3. Penjelasan

Proyek akhir semester ini menuntut siswa membangun aplikasi web yang **benar-benar terhubung ke data dari internet** — langkah besar dari sekadar mengolah data yang ditulis manual di kode. Alur kerja yang disarankan:

1. Pilih studi kasus (atau ajukan sendiri) yang memakai salah satu API publik yang aman untuk latihan (JSONPlaceholder atau API publik gratis lain yang direkomendasikan guru).
2. Rancang tampilan: apa yang ditampilkan, bagaimana pengguna berinteraksi (pencarian/filter/tombol).
3. Bangun dengan `fetch()`, olah data dengan `.map()`/`.filter()`/`.reduce()`, tampilkan lewat DOM.
4. (Opsional, nilai tambah) Gunakan class (Modul 13) untuk merepresentasikan data yang diambil.
5. Uji aplikasi termasuk skenario gagal (matikan koneksi internet sesaat, amati apakah pesan error tampil dengan baik).

## 4. Pilihan Studi Kasus

1. **Direktori Pengguna Interaktif**: ambil data dari `/users`, tampilkan sebagai kartu, tambahkan input pencarian untuk memfilter berdasarkan nama/kota.
2. **Papan Tugas (Todo Viewer)**: ambil data dari `/todos`, tampilkan dengan status selesai/belum, tambahkan tombol filter "Semua / Selesai / Belum Selesai" (menggabungkan `.filter()` dan event handling Kelas X Modul 17-18).
3. **Galeri Postingan**: ambil data dari `/posts`, tampilkan judul & isi ringkas, tambahkan fitur "tampilkan lebih banyak" (memuat 10 data berikutnya menggunakan `.slice()`).

Setiap pilihan **wajib** memakai: `fetch()` dengan `.then()`/`.catch()`, minimal 2 array method modern (`map`/`filter`/`reduce`), dan interaksi pengguna (input/tombol) yang mengubah tampilan.

## 5. Latihan/Tugas

**Tahap kerja (di kelas + lanjutan di rumah jika perlu):**
1. Ajukan pilihan studi kasus ke guru.
2. Bangun aplikasi sesuai alur kerja di atas.
3. Uji dengan berbagai skenario (data lengkap, filter tidak menemukan hasil, koneksi gagal).
4. Siapkan penjelasan singkat: bagaimana alur data dari `fetch()` sampai tampil di layar, dan bagian mana yang paling menantang.

## 6. Asesmen Formatif (Rubrik Proyek)

- [ ] **Integrasi Fetch API**: data berhasil diambil dan ditampilkan dari API publik
- [ ] **Penggunaan array method modern**: minimal 2 method (`map`/`filter`/`reduce`) dipakai secara bermakna
- [ ] **Interaktivitas**: pengguna bisa memengaruhi tampilan (pencarian/filter/tombol), bukan tampilan statis
- [ ] **Penanganan error**: aplikasi menampilkan pesan yang jelas saat data gagal dimuat
- [ ] **Refleksi**: siswa mampu menjelaskan alur asynchronous dari permintaan data sampai tampil di layar

## 7. Tantangan (opsional)

Gunakan class (Modul 13) untuk membungkus data yang diambil dari API — misal setiap data pengguna diubah menjadi objek `new Pengguna(data)` dengan method tambahan seperti `.ringkasan()`, sebelum ditampilkan ke halaman.
