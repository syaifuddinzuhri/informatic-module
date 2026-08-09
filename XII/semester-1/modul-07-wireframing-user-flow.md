# Modul 7 — Wireframing & User Flow

**Minggu ke:** 9 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menjelaskan tujuan wireframe (low-fidelity design) dalam proses desain.
- Membuat wireframe kasar untuk sebuah halaman/layar menggunakan bentuk dan placeholder sederhana.
- Menyusun user flow untuk memetakan alur perpindahan antar layar dalam sebuah aplikasi/website.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| Wireframe | Sketsa kasar tata letak halaman, fokus pada struktur dan fungsi, bukan tampilan visual final |
| Low-fidelity (lo-fi) | Tingkat "kematangan" desain yang rendah — sederhana, cepat dibuat, mudah diubah |
| High-fidelity (hi-fi) | Desain yang sudah mendekati tampilan final (warna, tipografi, gambar asli) |
| User flow | Diagram yang memetakan urutan langkah/layar yang dilalui pengguna untuk mencapai suatu tujuan |
| Placeholder | Elemen sementara (kotak abu-abu, teks "Lorem ipsum") yang mewakili konten asli yang belum final |

## 3. Penjelasan

### 3.1 Mengapa Wireframe Dulu, Bukan Langsung Desain Cantik?

Proyek Mini 1 (Modul 6) langsung membuat desain dengan warna dan detail visual — cara ini cukup untuk latihan skill dasar, tapi **bukan alur kerja yang disarankan** untuk proyek nyata. Alasannya: jika desain visual (warna, gambar, font) sudah dibuat detail sejak awal, lalu ternyata **struktur/tata letaknya salah** (misalnya tombol penting sulit ditemukan), banyak pekerjaan visual jadi sia-sia dan harus diulang.

**Wireframe** menunda keputusan visual dan fokus dulu ke pertanyaan struktural: *elemen apa saja yang dibutuhkan, dan di mana posisinya?* Ciri khas wireframe:
- Hanya memakai warna abu-abu, hitam, putih (tanpa palet warna final).
- Kotak placeholder untuk gambar, garis untuk mewakili teks (atau teks dummy pendek).
- Tombol dan elemen interaktif digambar sebagai kotak sederhana berlabel, tanpa styling detail.

### 3.2 Membuat Wireframe di Figma

Teknik: gunakan shape dasar (Modul 2) dengan warna abu-abu saja, susun dengan Align/Distribute (Modul 3), **tanpa** menerapkan prinsip warna/tipografi (Modul 4) dulu. Kecepatan lebih penting daripada kerapian visual di tahap ini — wireframe yang baik biasanya dibuat dalam hitungan menit per layar, bukan jam.

### 3.3 User Flow — Memetakan Alur Antar Layar

Setelah wireframe tiap layar individual selesai, **user flow** memetakan bagaimana pengguna **berpindah** antar layar untuk mencapai suatu tujuan. Contoh user flow sederhana untuk "memesan makanan di aplikasi":

```
[Halaman Utama] → (tap menu) → [Detail Menu] → (tap "Tambah ke Keranjang") → [Keranjang] → (tap "Checkout") → [Halaman Pembayaran] → (tap "Bayar") → [Konfirmasi Pesanan]
```

Di Figma, user flow biasa digambar sebagai kotak-kotak (mewakili tiap layar/wireframe) dihubungkan panah, disertai label aksi yang memicu perpindahan (misalnya "tap tombol X"). Ini bisa dibuat di canvas Figma biasa menggunakan shape + line + teks (Modul 2), diletakkan berdampingan dengan wireframe-nya.

## 4. Contoh

**Langkah praktik: membuat wireframe + user flow untuk fitur "Login".**
1. Buat frame Mobile baru, beri nama "Wireframe - Login".
2. Susun elemen kasar: kotak untuk logo, dua kotak panjang untuk input (email, password), satu kotak untuk tombol "Masuk", teks kecil "Belum punya akun? Daftar" — semua memakai warna abu-abu/hitam-putih saja.
3. Duplikat pola serupa untuk membuat wireframe "Halaman Daftar" dan "Halaman Utama (setelah login)".
4. Di canvas terpisah, susun ketiga wireframe tersebut berdampingan, hubungkan dengan garis panah + label aksi ("tap Masuk" → berhasil ke Halaman Utama; "tap Daftar" → ke Halaman Daftar).

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Buat wireframe untuk 2 layar (misalnya "Halaman Utama" dan "Halaman Detail Produk" dari sebuah aplikasi toko online fiktif), hanya menggunakan shape abu-abu dan placeholder, tanpa warna/detail visual.

**Tugas rumah:**
Lengkapi menjadi 4-5 wireframe layar yang saling terhubung (misalnya alur lengkap dari Halaman Utama sampai Konfirmasi Pesanan), lalu buat diagram user flow yang menghubungkan wireframe-wireframe tersebut dengan panah berlabel.

## 6. Asesmen Formatif

- [ ] Wireframe murni fokus struktur (tanpa warna/detail visual final)
- [ ] Semua elemen penting sudah terwakili meski dalam bentuk kasar
- [ ] User flow menggambarkan urutan layar dan aksi yang memicu perpindahan dengan jelas
- [ ] Alur logis — tidak ada layar yang "menggantung" tanpa jalan masuk/keluar yang jelas

## 7. Tantangan (opsional)

Buat 2 versi wireframe berbeda untuk layar yang sama (misalnya dua tata letak berbeda untuk "Halaman Utama") — latihan ini mensimulasikan bagaimana desainer sering membuat beberapa alternatif sebelum memutuskan satu struktur terbaik untuk dilanjutkan ke tahap UI Design.
