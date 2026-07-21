# Modul 11 — Fetch API: Mengambil Data dari API Publik

**Minggu ke:** 13 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menjelaskan apa itu API dan bagaimana web menggunakan API untuk bertukar data.
- Menggunakan `fetch()` untuk mengambil data JSON dari API publik.
- Menggunakan `.then()` untuk menangani data yang diterima dari `fetch()`.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| API (Application Programming Interface) | "Pintu" yang disediakan sebuah layanan agar programnya bisa diakses/dipakai program lain |
| `fetch(url)` | Fungsi bawaan JavaScript untuk mengirim permintaan (request) data ke sebuah alamat (biasanya API) |
| `Promise` | Objek yang mewakili "janji" hasil dari operasi asynchronous (Modul 10), bisa berhasil atau gagal |
| `.then()` | Method untuk menjalankan kode **setelah** Promise berhasil (data sudah diterima) |
| `.json()` | Method untuk mengubah respons mentah dari `fetch` menjadi data JavaScript (objek/array) |

## 3. Penjelasan

Modul 10 memperkenalkan asynchronous dengan simulasi `setTimeout`. Sekarang kita mempraktikkan kasus **asynchronous yang sungguhan**: mengambil data dari internet dengan `fetch()`.

`fetch()` mengembalikan sebuah **Promise** — bukan data secara langsung, melainkan "janji" bahwa data akan datang (karena butuh waktu, sama seperti alasan Modul 10 dibahas). Kita memakai `.then()` untuk menyatakan "kalau datanya sudah siap, lakukan ini":

```javascript
fetch("https://jsonplaceholder.typicode.com/users/1")
  .then(function (response) {
    return response.json(); // ubah respons jadi objek JavaScript
  })
  .then(function (data) {
    console.log(data); // objek user yang berhasil diambil
    console.log(data.name);
    console.log(data.email);
  })
  .catch(function (error) {
    console.log("Terjadi kesalahan:", error);
  });
```

Struktur `.then().then().catch()` disebut **Promise chain** — setiap `.then()` menerima hasil dari `.then()` sebelumnya, dan `.catch()` menangkap error bila terjadi kegagalan (misal tidak ada koneksi internet).

> Catatan untuk guru: gunakan API publik gratis dan aman untuk pembelajaran, misalnya **JSONPlaceholder** (`https://jsonplaceholder.typicode.com`) — API khusus untuk latihan, tidak memerlukan API key/pendaftaran.

## 4. Contoh

**Mengambil daftar (array) data, bukan hanya satu objek:**
```javascript
fetch("https://jsonplaceholder.typicode.com/users")
  .then(response => response.json())
  .then(data => {
    console.log(`Jumlah user: ${data.length}`);
    data.forEach(user => {
      console.log(`${user.name} - ${user.email}`);
    });
  })
  .catch(error => console.log("Gagal memuat data:", error));
```
Perhatikan penggunaan arrow function (Modul 8) membuat kode Fetch API lebih ringkas dan mudah dibaca — pola ini sangat umum di kode JavaScript modern.

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Gunakan `fetch()` untuk mengambil data dari `https://jsonplaceholder.typicode.com/posts/1`, tampilkan judul (`title`) dan isi (`body`) postingan tersebut di Console.

**Tugas rumah:**
Ambil seluruh data dari `https://jsonplaceholder.typicode.com/todos?userId=1` (daftar tugas milik user 1), gunakan `.filter()` (Modul 7) untuk menampilkan hanya tugas yang `completed: true`, tampilkan judul-judulnya di Console.

## 6. Asesmen Formatif

- [ ] Dapat menjelaskan mengapa `fetch()` bersifat asynchronous (menghubungkan ke Modul 10)
- [ ] `.then()` digunakan dengan benar untuk mengambil dan mengolah data hasil `fetch()`
- [ ] `.catch()` disertakan untuk menangani kemungkinan error (koneksi gagal, dsb)

## 7. Tantangan (opsional)

Cari tahu sintaks `async`/`await` (versi lebih modern dari `.then()`) dan coba tulis ulang salah satu contoh di atas menggunakannya. Bandingkan mana yang menurut siswa lebih mudah dibaca.
