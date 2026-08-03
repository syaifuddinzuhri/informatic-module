# Modul 1 — Efisiensi Algoritma: Pengantar Sederhana

**Minggu ke:** 2 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menjelaskan bahwa satu masalah bisa diselesaikan dengan lebih dari satu algoritma.
- Membandingkan dua algoritma sederhana berdasarkan jumlah langkah yang dibutuhkan.
- Menjelaskan secara sederhana mengapa efisiensi algoritma penting (tanpa notasi Big-O formal).

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| Efisiensi algoritma | Seberapa sedikit langkah/waktu/sumber daya yang dibutuhkan algoritma untuk menyelesaikan masalah |
| Kasus terbaik/terburuk | Situasi paling menguntungkan/merugikan yang bisa dialami sebuah algoritma |
| Trade-off | Situasi memilih satu keuntungan dengan mengorbankan keuntungan lain (misal: lebih cepat tapi lebih boros memori) |

## 3. Penjelasan

Di Kelas X, siswa fokus membuat algoritma yang **benar** — hasilnya sesuai harapan. Kelas XI menambahkan pertanyaan baru: apakah algoritma itu **efisien**? Dua algoritma bisa sama-sama benar, tapi satu jauh lebih cepat dari yang lain, terutama saat data yang diproses sangat banyak.

Analogi: mencari nama teman di buku telepon.
- **Cara 1 (tidak efisien):** buka dari halaman pertama, baca satu per satu sampai ketemu.
- **Cara 2 (efisien):** karena buku telepon terurut alfabetis, buka bagian tengah, tentukan nama yang dicari ada di sebelum atau sesudahnya, ulangi pada bagian yang relevan saja.

Cara 2 jauh lebih cepat terutama jika buku telepon punya ribuan halaman — inilah inti dari "efisiensi". Modul-modul berikutnya akan mempelajari algoritma nyata yang menerapkan ide "cara efisien vs cara langsung" ini: rekursi (Modul 2) dan pencarian (Modul 3), sebelum masuk ke pengolahan data array secara lebih dalam (Modul 4-5).

Penting ditekankan ke siswa: efisiensi **tidak selalu berarti tercepat dalam segala kondisi** — kadang algoritma sederhana sudah cukup baik untuk data kecil, dan algoritma yang lebih rumit baru terasa manfaatnya saat data sangat besar.

## 4. Contoh

**Kasus:** Mencari apakah angka 7 ada dalam daftar `[3, 8, 1, 7, 5, 9, 2]` (tidak terurut).

Karena data tidak terurut, satu-satunya cara adalah memeriksa **setiap elemen satu per satu** — tidak ada jalan pintas. Ini disebut pencarian sekuensial (akan dipelajari formal sebagai *linear search* di Modul 3).

**Kasus 2:** Data yang sama tapi sudah terurut: `[1, 2, 3, 5, 7, 8, 9]`. Mencari angka 7 bisa dilakukan lebih cepat dengan langsung "menebak" ke tengah, lalu mempersempit area pencarian (akan dipelajari formal sebagai *binary search* di Modul 3).

Diskusi kelas: berapa kali maksimal pengecekan dibutuhkan pada masing-masing kasus jika data berisi 100 elemen? (Linear: sampai 100 kali. Binary: sekitar 7 kali saja — karena tiap langkah membuang setengah data.)

## 5. Latihan/Tugas

**Di kelas (individu/diskusi kelompok, 30 menit):**
Diberikan daftar 20 angka (tidak terurut), simulasikan secara manual (di kertas) mencari sebuah angka menggunakan cara "periksa satu per satu". Hitung berapa kali pengecekan dilakukan sampai ketemu (atau sampai yakin tidak ada).

**Tugas rumah:**
Tuliskan (bukan kode, cukup narasi/poin) dua cara berbeda untuk menemukan buku tertentu di rak perpustakaan: satu cara yang lambat (semua buku diperiksa) dan satu cara yang lebih cepat (memanfaatkan bahwa buku disusun berdasarkan abjad/kategori). Jelaskan mengapa cara kedua lebih efisien.

## 6. Asesmen Formatif

- [ ] Dapat menjelaskan bahwa satu masalah bisa punya lebih dari satu algoritma penyelesaian
- [ ] Dapat membandingkan dua algoritma dari segi jumlah langkah yang dibutuhkan
- [ ] Memahami bahwa data terurut membuka peluang algoritma yang lebih efisien

## 7. Tantangan (opsional)

Diskusikan: mengapa "menebak ke tengah" (seperti pada kasus buku telepon terurut) tidak bisa dipakai pada data yang **belum terurut**? Apa yang harus dilakukan lebih dulu agar strategi itu bisa dipakai?
