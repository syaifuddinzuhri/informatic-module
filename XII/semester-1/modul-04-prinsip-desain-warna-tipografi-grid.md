# Modul 4 — Prinsip Desain: Warna, Tipografi & Grid System

**Minggu ke:** 5 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menjelaskan dasar teori warna dan memilih palet warna yang harmonis untuk sebuah desain.
- Menyusun hierarki tipografi (heading, subheading, body text) yang jelas dan mudah dibaca.
- Menerapkan grid system dan spacing yang konsisten dalam sebuah tampilan.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| Palet warna | Kumpulan warna terbatas (biasanya 3-6 warna) yang dipakai konsisten di seluruh desain |
| Warna primer/sekunder/aksen | Warna utama identitas produk, warna pendukung, dan warna penekan (misalnya untuk tombol penting) |
| Hierarki tipografi | Susunan ukuran/ketebalan teks yang menunjukkan mana yang paling penting (judul) sampai kurang penting (keterangan kecil) |
| Grid system | Kerangka kolom tak terlihat yang membantu menyusun elemen secara rapi dan konsisten |
| Spacing | Jarak antar elemen — konsistensi spacing membuat desain terasa rapi dan "bernapas" |
| 8pt grid | Kebiasaan umum industri: semua ukuran dan jarak dibuat kelipatan 8 (8, 16, 24, 32, dst) agar konsisten |

## 3. Penjelasan

### 3.1 Warna

Palet warna yang baik biasanya terdiri dari:
- **Warna primer** — mewakili identitas utama produk (misalnya biru untuk aplikasi perbankan).
- **Warna sekunder** — warna pendukung, dipakai lebih jarang dari primer.
- **Warna aksen** — dipakai khusus untuk hal yang ingin ditonjolkan (tombol utama, notifikasi).
- **Warna netral** — hitam, putih, abu-abu dalam beberapa tingkat kegelapan, dipakai untuk teks dan latar belakang.

Prinsip praktis: batasi jumlah warna (jangan lebih dari 4-5 warna inti) agar desain terasa kohesif, bukan berantakan. Di Figma, warna yang sudah dipilih bisa disimpan sebagai **Color Styles** agar mudah dipakai ulang secara konsisten (dibahas lebih dalam di Modul 10).

### 3.2 Tipografi — Hierarki

Tujuan hierarki tipografi: pengguna harus bisa langsung tahu **mana yang paling penting** hanya dengan sekilas melihat, tanpa membaca semua teks.

| Level | Contoh ukuran | Kegunaan |
|---|---|---|
| Heading (H1) | 32-40px, bold | Judul utama halaman |
| Subheading (H2/H3) | 20-24px, medium/bold | Judul bagian |
| Body text | 14-16px, regular | Teks paragraf/isi utama |
| Caption/Label | 12px, regular | Keterangan kecil, label form |

Aturan praktis: batasi maksimal 2-3 jenis font dalam satu desain (misalnya satu font untuk heading, satu untuk body), dan gunakan **font weight** (bukan sekadar ukuran) untuk membedakan tingkat kepentingan.

### 3.3 Grid System & Spacing

**Grid system** adalah kerangka kolom (biasanya 12 kolom untuk desktop) yang membantu menempatkan elemen secara konsisten — bisa diaktifkan di Figma lewat menu Layout Grid pada frame.

**Spacing** yang konsisten sama pentingnya dengan warna dan tipografi. Kebiasaan industri: gunakan **8pt grid** — semua jarak (padding, margin, gap antar elemen) dibuat kelipatan 8 (8px, 16px, 24px, 32px, dst). Ini membuat desain terasa lebih rapi tanpa harus "menebak-nebak" jarak yang pas, dan akan sangat memudahkan proses coding nanti (developer bisa langsung memakai skala spacing yang sama).

## 4. Contoh

**Langkah praktik: menyusun ulang "kartu profil" dari Modul 2 dengan prinsip desain yang lebih matang.**
1. Tentukan palet warna: 1 warna primer (misalnya biru `#2563EB`), 1 warna netral gelap untuk teks (`#1F2937`), 1 warna netral terang untuk background kartu (`#F9FAFB`).
2. Terapkan hierarki tipografi: nama memakai 16px Bold, deskripsi memakai 12px Regular warna abu-abu lebih terang.
3. Sesuaikan seluruh padding dan jarak antar elemen di dalam kartu agar memakai kelipatan 8 (misalnya padding 16px, jarak foto-ke-teks 12px → dibulatkan ke 16px agar konsisten skala 8pt).

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Tentukan 1 palet warna (primer, netral gelap, netral terang, 1 aksen) untuk sebuah tema bebas (misalnya "aplikasi belajar", "toko online"). Terapkan pada kartu profil Modul 2: ubah warna dan rapikan spacing mengikuti 8pt grid.

**Tugas rumah:**
Buat 1 frame berisi contoh hierarki tipografi lengkap (H1, H2, Body, Caption) menggunakan palet warna yang sudah ditentukan. Sertakan keterangan ukuran font dan warna di sampingnya (boleh berupa teks kecil sebagai catatan).

## 6. Asesmen Formatif

- [ ] Palet warna dipakai konsisten (tidak lebih dari 4-5 warna inti dalam satu desain)
- [ ] Hierarki tipografi jelas — judul, subjudul, dan body text mudah dibedakan sekilas
- [ ] Spacing antar elemen konsisten mengikuti kelipatan 8 (8pt grid)

## 7. Tantangan (opsional)

Cari tahu tentang **kontras warna** dan alat cek kontras (misalnya WebAIM Contrast Checker) — cek apakah kombinasi warna teks dan latar belakang yang dipilih cukup kontras untuk mudah dibaca. Ini akan dibahas lebih formal di Modul 12 (Usability & Aksesibilitas).
