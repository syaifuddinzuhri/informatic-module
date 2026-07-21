# Modul 10 — Asynchronous JavaScript Dasar: Callback & setTimeout

**Minggu ke:** 12 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menjelaskan perbedaan kode synchronous (berurutan) dan asynchronous (tidak menunggu).
- Menggunakan `setTimeout()` untuk menjalankan kode setelah jeda waktu tertentu.
- Menjelaskan konsep callback function dalam konteks operasi asynchronous.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| Synchronous | Kode dijalankan berurutan, baris berikutnya menunggu baris sebelumnya selesai |
| Asynchronous | Kode yang "dijadwalkan" berjalan nanti, sementara baris berikutnya tetap lanjut dieksekusi tanpa menunggu |
| `setTimeout(fungsi, waktu)` | Menjalankan `fungsi` setelah jeda `waktu` (dalam milidetik) |
| Callback | Fungsi yang dijalankan **setelah** suatu proses selesai (sering dipakai untuk kode asynchronous) |

## 3. Penjelasan

Semua kode yang dipelajari sejauh ini bersifat **synchronous** — dijalankan baris demi baris secara berurutan, saling menunggu. Tapi bayangkan aplikasi yang harus mengambil data dari internet (Modul 11) — proses ini butuh waktu (bisa 1 detik, bisa 5 detik tergantung koneksi). Jika program "menunggu" secara synchronous, seluruh halaman web akan macet/freeze selama proses itu berlangsung.

**Asynchronous** menyelesaikan masalah ini: program "menjadwalkan" suatu proses, lalu **lanjut mengerjakan baris berikutnya** tanpa menunggu, dan proses yang dijadwalkan tadi akan "melapor balik" (lewat callback) begitu selesai.

```javascript
console.log("1. Mulai program");

setTimeout(function () {
  console.log("3. Ini dijalankan setelah 2 detik");
}, 2000);

console.log("2. Baris ini langsung jalan, TIDAK menunggu setTimeout");
```

Perhatikan urutan output: `1`, lalu `2`, baru `3` muncul 2 detik kemudian — meskipun `setTimeout` ditulis sebelum baris `"2. ..."`. Ini adalah bukti nyata sifat asynchronous: JavaScript tidak "berhenti" menunggu `setTimeout` selesai.

Fungsi yang diberikan ke `setTimeout` (yang berisi `console.log("3. ...")`) disebut **callback** — dipanggil nanti, setelah jeda waktu berakhir. Konsep callback ini sama dengan yang sudah dikenal di Modul 7 (fungsi diberikan sebagai argumen), hanya sekarang dipakai untuk operasi yang butuh waktu.

## 4. Contoh

**Simulasi "memuat data" yang butuh waktu (mempersiapkan konsep Fetch API di Modul 11):**
```javascript
function ambilDataSimulasi(callback) {
  console.log("Sedang memuat data...");
  setTimeout(function () {
    let data = { nama: "Budi", umur: 17 };
    callback(data); // panggil callback setelah "data siap"
  }, 1500);
}

ambilDataSimulasi(function (hasil) {
  console.log("Data diterima:", hasil);
});

console.log("Baris ini tetap jalan duluan, sebelum data siap");
```

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Buat program dengan 3 `setTimeout` bertingkat waktu berbeda (1 detik, 2 detik, 3 detik), masing-masing menampilkan pesan berbeda. Amati dan catat urutan pesan yang benar-benar muncul di Console.

**Tugas rumah:**
Kembangkan contoh `ambilDataSimulasi` di atas: buat fungsi serupa untuk mensimulasikan "mengambil daftar 3 siswa" (array of objects) setelah jeda 2 detik, lalu tampilkan daftar nama siswanya menggunakan `.map()` (Modul 7) di dalam callback.

## 6. Asesmen Formatif

- [ ] Dapat menjelaskan perbedaan synchronous dan asynchronous dengan kalimat sendiri
- [ ] Memahami bahwa kode setelah `setTimeout` tetap berjalan tanpa menunggu jeda waktu selesai
- [ ] Dapat menulis dan menggunakan callback function dengan benar

## 7. Tantangan (opsional)

Buat program "hitung mundur" dari 5 ke 1 menggunakan `setTimeout` berantai (tiap angka muncul dengan jeda 1 detik dari angka sebelumnya, bukan semuanya dijadwalkan sekaligus di awal) — petunjuk: panggil `setTimeout` berikutnya dari dalam callback `setTimeout` sebelumnya.
