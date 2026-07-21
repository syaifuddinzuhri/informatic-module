# Modul 5 — Struktur Algoritma Perulangan

**Minggu ke:** 6 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menjelaskan pengertian struktur perulangan (looping) dalam algoritma.
- Membedakan perulangan dengan jumlah pengulangan pasti dan tidak pasti.
- Menyusun algoritma perulangan sederhana (pseudocode + flowchart).

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| Perulangan | Struktur algoritma yang mengulang sekumpulan langkah selama/sebanyak kondisi tertentu |
| Perulangan pasti | Jumlah pengulangan sudah diketahui di awal (misal: "ulangi 10 kali") |
| Perulangan tidak pasti | Pengulangan berhenti berdasarkan kondisi, jumlahnya tidak diketahui di awal |
| Iterasi | Satu kali putaran/pengulangan dalam sebuah loop |

## 3. Penjelasan

Banyak masalah butuh langkah yang sama diulang berkali-kali — menulis 100 baris pseudocode untuk mencetak angka 1-100 jelas tidak efisien. Perulangan menyelesaikan ini dengan menyatakan **aturan pengulangan**, bukan menulis ulang langkahnya.

Dua jenis utama:
- **Perulangan pasti**: kita sudah tahu berapa kali harus diulang, misalnya "ULANGI 10 KALI" atau "UNTUK i DARI 1 SAMPAI 10".
- **Perulangan tidak pasti**: pengulangan bergantung pada kondisi yang bisa berubah, misalnya "SELAMA saldo > 0" — kita tidak tahu persis berapa kali sampai kondisi jadi salah.

Analogi: perulangan pasti seperti "push-up 20 kali" (jumlah sudah ditentukan). Perulangan tidak pasti seperti "push-up sampai capek" (berhenti berdasarkan kondisi, bukan hitungan tetap).

## 4. Contoh

**Kasus 1 — Perulangan pasti:** Mencetak angka 1 sampai 5.

```
MULAI
UNTUK i DARI 1 SAMPAI 5
    TULIS i
SELESAI
```

**Kasus 2 — Perulangan tidak pasti:** Menjumlahkan bilangan yang diinput sampai pengguna memasukkan angka 0.

```
MULAI
total <- 0
BACA angka
SELAMA angka TIDAK SAMA DENGAN 0
    total <- total + angka
    BACA angka
TULIS total
SELESAI
```

Diskusikan: mengapa `BACA angka` muncul dua kali (sebelum loop dan di dalam loop)? Ini pola umum "baca awal, lalu baca ulang di akhir setiap iterasi" agar kondisi bisa dicek ulang.

## 5. Latihan/Tugas

**Di kelas (individu, 25 menit):**
Buat pseudocode perulangan pasti untuk mencetak tabel perkalian dari sebuah bilangan (misal input 7, cetak 7×1 sampai 7×10).

**Tugas rumah:**
Buat pseudocode perulangan tidak pasti untuk menghitung berapa kali sebuah bilangan bisa dibagi 2 sampai hasilnya kurang dari 1 (simulasi sederhana algoritma pembagian berulang).

## 6. Asesmen Formatif

- [ ] Dapat membedakan kapan memakai perulangan pasti vs tidak pasti sesuai kasus
- [ ] Kondisi berhenti (batas akhir) pada perulangan tidak pasti jelas dan pasti tercapai (tidak infinite loop)
- [ ] Variabel yang berubah tiap iterasi (misal `total`, `i`) diperbarui dengan benar di dalam loop

## 7. Tantangan (opsional)

Buat pseudocode untuk mencari FPB (Faktor Persekutuan Terbesar) dua bilangan menggunakan perulangan.
