# Modul 19 — Proyek Mini 2: To-Do List dengan JavaScript & DOM

**Minggu ke:** 5 (Semester 2) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Mengintegrasikan array, objek, DOM, dan event handling menjadi satu aplikasi web sederhana.
- Menambah dan menghapus data secara dinamis pada halaman web.
- Mempresentasikan hasil proyek dan menjelaskan alur kerja programnya.

## 2. Konsep Kunci

Modul ini adalah proyek integratif — menggabungkan Modul 15-18: array, objek, manipulasi DOM, dan penanganan form/event.

## 3. Penjelasan

To-Do List adalah proyek klasik pemula karena mencakup pola paling umum dalam aplikasi web: **CRUD sederhana** (Create — tambah, Read — tampilkan, Delete — hapus). Alur kerja aplikasi:

1. Menyimpan daftar tugas dalam sebuah **array**.
2. Menampilkan isi array ke halaman HTML (perulangan + DOM).
3. Menambah tugas baru dari input pengguna (`push()` ke array, lalu render ulang tampilan).
4. Menghapus tugas (misal lewat tombol "Hapus" pada tiap item).

## 4. Contoh Kerangka Program

```html
<!DOCTYPE html>
<html>
<body>
  <input type="text" id="inputTugas" placeholder="Tugas baru...">
  <button id="tombolTambah">Tambah</button>
  <ul id="daftarTugas"></ul>

  <script>
    let daftarTugas = ["Belajar Informatika", "Kerjakan PR Matematika"];

    function tampilkanTugas() {
      let ul = document.getElementById("daftarTugas");
      ul.innerHTML = ""; // kosongkan dulu sebelum digambar ulang

      for (let i = 0; i < daftarTugas.length; i++) {
        let li = document.createElement("li");
        li.textContent = daftarTugas[i];

        let tombolHapus = document.createElement("button");
        tombolHapus.textContent = "Hapus";
        tombolHapus.addEventListener("click", function () {
          daftarTugas.splice(i, 1); // menghapus 1 elemen di indeks i
          tampilkanTugas();          // gambar ulang daftar
        });

        li.appendChild(tombolHapus);
        ul.appendChild(li);
      }
    }

    document.getElementById("tombolTambah").addEventListener("click", function () {
      let input = document.getElementById("inputTugas");
      if (input.value !== "") {
        daftarTugas.push(input.value);
        input.value = "";
        tampilkanTugas();
      }
    });

    tampilkanTugas(); // tampilkan daftar awal saat halaman dibuka
  </script>
</body>
</html>
```

> Method baru `.splice(index, 1)` menghapus 1 elemen array pada posisi `index`. `document.createElement()` membuat elemen HTML baru lewat JavaScript.

## 5. Latihan/Tugas

**Di kelas + lanjutan di rumah (individu, boleh berpasangan untuk diskusi):**
1. Jalankan dan pahami kerangka program di atas terlebih dahulu — coba tambah dan hapus tugas, amati alurnya.
2. Kembangkan menjadi proyek sendiri dengan menambahkan minimal 1 fitur baru, pilih salah satu:
   - Tombol "Tandai Selesai" yang mencoret teks tugas (`.style.textDecoration = "line-through"`)
   - Menghitung dan menampilkan jumlah tugas yang tersisa
   - Validasi agar tidak bisa menambah tugas kosong (sudah ada dasar di atas, kembangkan pesannya)

## 6. Asesmen Formatif (Rubrik Proyek)

- [ ] **Fungsi tambah**: tugas baru berhasil ditambahkan ke array dan tampil di halaman
- [ ] **Fungsi hapus**: tugas yang dihapus benar-benar hilang dari array dan tampilan (bukan hanya visual)
- [ ] **Fitur tambahan**: minimal 1 fitur baru berhasil ditambahkan dan berfungsi
- [ ] **Presentasi**: siswa mampu menjelaskan alur data (array → tampilan → event → array lagi)

## 7. Tantangan (opsional)

Simpan daftar tugas menggunakan `localStorage` agar data tidak hilang saat halaman di-refresh (`localStorage.setItem`, `localStorage.getItem` dengan `JSON.stringify`/`JSON.parse`) — konsep pengayaan, boleh dijelaskan sebagai pengenalan saja jika waktu terbatas.
