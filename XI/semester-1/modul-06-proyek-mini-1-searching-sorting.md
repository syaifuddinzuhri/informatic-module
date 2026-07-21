# Modul 6 — Proyek Mini 1: Visualisasi Searching & Sorting

**Minggu ke:** 7 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Mengintegrasikan algoritma searching dan sorting (Modul 2-5) dengan manipulasi DOM (materi Kelas X).
- Membangun halaman web sederhana yang menampilkan proses algoritma secara visual/bertahap.
- Mempresentasikan hasil proyek dan menjelaskan cara kerja algoritma yang dipilih.

## 2. Konsep Kunci

Modul ini adalah proyek integratif — menggabungkan Modul 2-5 (rekursi, searching, sorting) dengan kemampuan manipulasi DOM yang sudah dipelajari di Kelas X (Modul 17).

## 3. Penjelasan

Proyek ini membuat algoritma yang sejauh ini hanya terlihat di `console.log` menjadi **terlihat langsung di halaman web** — langkah penting untuk memahami algoritma secara lebih konkret sekaligus melatih kembali kemampuan DOM.

Pendekatan yang disarankan (tanpa animasi kompleks, cukup log bertahap):
1. Buat array angka yang ditampilkan sebagai daftar (`<ul>`/`<li>`) atau teks di halaman.
2. Jalankan algoritma pilihan (searching atau sorting), tapi setiap langkah penting (perbandingan, penukaran) dicatat ke sebuah array "log langkah".
3. Tampilkan log langkah tersebut ke halaman secara berurutan (misal daftar teks: "Langkah 1: bandingkan 5 dan 2, tukar → [2,5,8,1]").

## 4. Contoh Kerangka Program

```html
<!DOCTYPE html>
<html>
<body>
  <h2>Visualisasi Bubble Sort</h2>
  <div id="hasil"></div>

  <script>
    function bubbleSortVisual(arr) {
      let langkahLog = [];
      let n = arr.length;
      for (let i = 0; i < n - 1; i++) {
        for (let j = 0; j < n - 1 - i; j++) {
          if (arr[j] > arr[j + 1]) {
            let temp = arr[j];
            arr[j] = arr[j + 1];
            arr[j + 1] = temp;
            langkahLog.push(`Tukar posisi ${j} & ${j + 1} → [${arr.join(", ")}]`);
          }
        }
      }
      return langkahLog;
    }

    let data = [5, 2, 8, 1, 9, 3];
    let log = bubbleSortVisual(data);

    let html = "<ol>";
    for (let i = 0; i < log.length; i++) {
      html += `<li>${log[i]}</li>`;
    }
    html += "</ol>";
    html += `<p>Hasil akhir: [${data.join(", ")}]</p>`;

    document.getElementById("hasil").innerHTML = html;
  </script>
</body>
</html>
```

## 5. Pilihan Studi Kasus

1. **Visualisasi Bubble/Selection/Insertion Sort** — tampilkan setiap langkah penukaran/penyisipan seperti contoh di atas.
2. **Visualisasi Linear vs Binary Search** — tampilkan setiap elemen yang diperiksa sampai target ditemukan, untuk kedua algoritma, lalu bandingkan jumlah langkahnya di halaman yang sama.
3. **Kalkulator Rekursi** — halaman dengan input angka, tombol untuk menghitung faktorial/Fibonacci (rekursif), tampilkan hasil beserta "jejak pemanggilan" sederhana (opsional, lebih menantang).

## 6. Asesmen Formatif (Rubrik Proyek)

- [ ] **Kebenaran algoritma**: hasil akhir (data terurut/ditemukan) benar
- [ ] **Kejelasan visualisasi**: log/langkah ditampilkan berurutan dan mudah diikuti di halaman web
- [ ] **Integrasi DOM**: data ditampilkan lewat manipulasi DOM (bukan hanya `console.log`/`alert`)
- [ ] **Presentasi**: siswa mampu menjelaskan alur algoritma sambil menunjukkan hasil visualisasinya

## 7. Tantangan (opsional)

Tambahkan input dari pengguna (lewat `<input>` dan tombol) agar array yang divisualisasikan bisa diganti-ganti tanpa mengubah kode, menghubungkan kembali ke Modul 18 Kelas X (form handling).
