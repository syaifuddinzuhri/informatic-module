# Modul 12 — Studi Kasus: Menampilkan Data API ke Halaman Web

**Minggu ke:** 14 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Mengintegrasikan Fetch API (Modul 11) dengan manipulasi DOM (Kelas X, Modul 17).
- Menampilkan data dari API publik ke halaman web dalam bentuk daftar/kartu.
- Menangani kondisi "sedang memuat" dan "gagal memuat" di tampilan.

## 2. Konsep Kunci

Modul ini menggabungkan Modul 9 (JSON), Modul 11 (Fetch API), dan manipulasi DOM Kelas X (Modul 17) — inilah pola paling umum dalam pengembangan front-end web modern: **ambil data dari API, lalu tampilkan ke pengguna**.

## 3. Penjelasan

Alur kerja standar aplikasi web yang menampilkan data dari API:
1. Saat halaman dimuat, tampilkan pesan "Memuat data..." ke pengguna.
2. Panggil `fetch()` ke API.
3. Setelah data diterima, kosongkan pesan "memuat", lalu bangun tampilan HTML dari data tersebut (biasanya dengan `.map()` atau `forEach`).
4. Jika gagal (`.catch()`), tampilkan pesan error yang ramah ke pengguna (bukan membiarkan halaman kosong tanpa penjelasan).

## 4. Contoh

```html
<!DOCTYPE html>
<html>
<body>
  <h2>Daftar Pengguna</h2>
  <div id="status">Memuat data...</div>
  <div id="daftarUser"></div>

  <script>
    let statusEl = document.getElementById("status");
    let daftarEl = document.getElementById("daftarUser");

    fetch("https://jsonplaceholder.typicode.com/users")
      .then(response => response.json())
      .then(data => {
        statusEl.textContent = ""; // hilangkan pesan "memuat"

        let html = data.map(user => `
          <div style="border:1px solid #ccc; padding:8px; margin-bottom:8px;">
            <strong>${user.name}</strong><br>
            Email: ${user.email}<br>
            Kota: ${user.address.city}
          </div>
        `).join("");

        daftarEl.innerHTML = html;
      })
      .catch(error => {
        statusEl.textContent = "Gagal memuat data. Periksa koneksi internet.";
      });
  </script>
</body>
</html>
```

Perhatikan `user.address.city` — mengakses data JSON bersarang (Modul 9) langsung dari hasil `fetch()`, dan template literal (Kelas X, Modul 10) dipakai untuk membangun potongan HTML per pengguna.

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Jalankan dan pahami kerangka program di atas. Modifikasi agar juga menampilkan nomor telepon (`user.phone`) dan nama perusahaan (`user.company.name`) pada tiap kartu pengguna.

**Tugas rumah:**
Buat halaman baru yang menampilkan data dari `https://jsonplaceholder.typicode.com/posts` (ambil 10 data pertama saja menggunakan `.slice(0, 10)` setelah data diterima), tampilkan sebagai daftar judul postingan. Tambahkan penanganan pesan "Memuat..." dan pesan error seperti pada contoh.

## 6. Asesmen Formatif

- [ ] Pesan "memuat" tampil saat data belum siap, dan hilang setelah data berhasil ditampilkan
- [ ] Data dari API ditampilkan dengan struktur HTML yang rapi (bukan hanya teks mentah)
- [ ] Kondisi gagal memuat (`.catch()`) menampilkan pesan yang jelas ke pengguna, bukan halaman kosong tanpa keterangan

## 7. Tantangan (opsional)

Tambahkan fitur pencarian sederhana: sebuah `<input>` yang memfilter daftar pengguna/postingan yang sudah tampil berdasarkan kata kunci yang diketik (menggabungkan kembali `.filter()` dari Modul 7 dengan event `input` seperti pada Kelas X Modul 17-18).
