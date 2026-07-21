# Modul 3 — Struktur Algoritma Sekuensial

**Minggu ke:** 4 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menjelaskan pengertian struktur sekuensial dalam algoritma.
- Menyusun algoritma sekuensial (pseudocode + flowchart) untuk kasus multi-langkah.
- Mengidentifikasi kesalahan urutan langkah dalam sebuah algoritma.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| Struktur sekuensial | Langkah-langkah dieksekusi berurutan dari atas ke bawah, masing-masing tepat satu kali |
| Variabel (dalam algoritma) | "Wadah" untuk menyimpan nilai sementara, misalnya hasil perhitungan |

## 3. Penjelasan

Struktur sekuensial adalah bentuk algoritma paling dasar: setiap langkah dikerjakan satu per satu, sesuai urutan penulisan, tanpa ada langkah yang diulang atau dilompati.

Ciri khas sekuensial: **tidak ada percabangan, tidak ada perulangan** — murni "kerjakan langkah 1, lalu 2, lalu 3, dst."

Dalam algoritma, kita mulai mengenal konsep **variabel** — tempat menyimpan nilai. Misalnya, saat menghitung luas persegi panjang, kita perlu "wadah" untuk menyimpan panjang, lebar, dan hasil kali keduanya.

## 4. Contoh

**Kasus:** Menghitung luas dan keliling persegi panjang.

**Pseudocode:**
```
MULAI
BACA panjang
BACA lebar
luas <- panjang * lebar
keliling <- 2 * (panjang + lebar)
TULIS luas
TULIS keliling
SELESAI
```

Perhatikan: tidak ada JIKA (percabangan) atau ULANGI (perulangan) — murni berurutan dari atas ke bawah.

**Kasus 2 (didiskusikan bersama):** Algoritma "menukar isi dua gelas" (gelas A berisi kopi, gelas B berisi teh, tukar isinya tanpa mencampur). Ini membutuhkan gelas ketiga (variabel bantu/temporary) — konsep penting yang nanti dipakai lagi saat coding.

```
MULAI
gelasC <- gelasA
gelasA <- gelasB
gelasB <- gelasC
SELESAI
```

## 5. Latihan/Tugas

**Di kelas (individu, 25 menit):**
Buat pseudocode sekuensial untuk menghitung nilai rata-rata dari 3 nilai ujian (input 3 nilai, output rata-rata).

**Tugas rumah:**
Buat pseudocode sekuensial untuk mengonversi suhu Celsius ke Fahrenheit (rumus: F = C × 9/5 + 32). Sertakan juga flowchart-nya.

## 6. Asesmen Formatif

- [ ] Tidak ada percabangan/perulangan yang tidak perlu dalam algoritma sekuensial
- [ ] Penggunaan variabel konsisten (nama variabel sama dari awal sampai akhir)
- [ ] Urutan langkah logis (variabel dihitung setelah nilai-nilai yang dibutuhkan sudah dibaca)

## 7. Tantangan (opsional)

Buat pseudocode sekuensial untuk menghitung sisa uang kembalian dari transaksi (input harga barang dan uang yang dibayarkan, output kembalian).
