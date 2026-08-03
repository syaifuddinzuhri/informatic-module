# Modul 6 — Proyek Mini 1: Pengelola Tugas via Console

**Minggu ke:** 7 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Mengintegrasikan variabel, fungsi, arrow function, dan array methods (Modul 4-5) dalam satu program utuh.
- Membangun program pengelola tugas (to-do) yang berjalan murni lewat logika JavaScript, tanpa tampilan HTML/CSS.
- Mempresentasikan program dan menjelaskan alur datanya.

## 2. Konsep Kunci

Modul ini adalah proyek integratif pertama Kelas XI — menggabungkan Modul 1-3 (algoritma) dan Modul 4-5 (variabel, fungsi, array methods) menjadi satu program yang utuh. Proyek ini menjadi **penanda tengah semester**.

## 3. Penjelasan

Proyek ini **sengaja hanya menggunakan `console.log`/`prompt`/`alert`**, tanpa HTML maupun CSS. Alasannya: mulai Modul 7 (setelah PTS), seluruh perhatian akan dicurahkan untuk membangun tampilan web sungguhan (HTML semantik, CSS, DOM) menuju proyek akhir semester — Website Portofolio Pribadi. Supaya perhatian tidak terpecah dua arah sekaligus, proyek tengah semester ini murni melatih **logika pengelolaan data**, bekal penting sebelum data itu nanti "ditampilkan" secara visual.

Program ini mengelola daftar tugas sebagai array berisi objek `{ teks, selesai }`, dengan beberapa fungsi:

1. `tambahTugas(teks)` — menambahkan tugas baru ke array.
2. `tandaiSelesai(index)` — mengubah status `selesai` sebuah tugas.
3. `hapusTugas(index)` — menghapus satu tugas dari array (`.filter()`, Modul 5).
4. `tampilkanTugas(status)` — menampilkan daftar tugas ke console, bisa disaring berdasarkan status ("semua"/"aktif"/"selesai") menggunakan `.filter()`.
5. `hitungSisa()` — menghitung jumlah tugas yang belum selesai (`.filter().length`, Modul 5).

## 4. Contoh Kerangka Program

```javascript
let daftarTugas = [];

const tambahTugas = (teks) => {
  daftarTugas.push({ teks: teks, selesai: false });
};

const tandaiSelesai = (index) => {
  if (daftarTugas[index]) {
    daftarTugas[index].selesai = !daftarTugas[index].selesai;
  }
};

const hapusTugas = (index) => {
  daftarTugas = daftarTugas.filter((tugas, i) => i !== index);
};

const tampilkanTugas = (status = "semua") => {
  let tugasTampil = daftarTugas.filter(t => {
    if (status === "aktif") return !t.selesai;
    if (status === "selesai") return t.selesai;
    return true;
  });

  console.log(`--- Daftar Tugas (${status}) ---`);
  tugasTampil.forEach((t, i) => {
    console.log(`${i}. [${t.selesai ? "x" : " "}] ${t.teks}`);
  });
};

const hitungSisa = () => daftarTugas.filter(t => !t.selesai).length;

// --- simulasi penggunaan ---
tambahTugas("Belajar Informatika");
tambahTugas("Kerjakan PR Matematika");
tambahTugas("Latihan soal Fisika");

tandaiSelesai(1); // "Kerjakan PR Matematika" jadi selesai

tampilkanTugas("semua");
tampilkanTugas("aktif");
console.log(`Sisa tugas: ${hitungSisa()}`);

hapusTugas(0); // hapus "Belajar Informatika"
tampilkanTugas("semua");
```

Perhatikan seluruh fungsi ditulis sebagai **arrow function** (Modul 4), dan setiap operasi pada array (`filter`, `forEach`, `filter().length`) memakai method yang baru dipelajari di Modul 4-5, bukan `for` manual.

## 5. Latihan/Tugas

**Di kelas + lanjutan di rumah jika perlu (individu):**
1. Jalankan dan pahami kerangka program di atas — coba tambah, tandai selesai, hapus, dan tampilkan dengan berbagai filter status.
2. Kembangkan menjadi proyek sendiri dengan menambahkan minimal 1 fitur baru, pilih salah satu:
   - `cariTugas(kataKunci)` — menggunakan `.find()` (Modul 5) untuk mencari tugas berdasarkan potongan teks
   - `adaTugasMendesak(daftarKataKunci)` — menggunakan `.some()` untuk mengecek apakah ada tugas yang mengandung kata seperti "penting"/"segera"
   - Validasi agar `tambahTugas()` menolak teks kosong

## 6. Asesmen Formatif (Rubrik Proyek)

- [ ] **Fungsi tambah, tandai selesai, hapus**: ketiganya berfungsi dengan benar mengubah array `daftarTugas`
- [ ] **Filter tampilan**: `tampilkanTugas()` menampilkan data yang sesuai untuk status "semua"/"aktif"/"selesai"
- [ ] **Gaya kode**: seluruh fungsi ditulis sebagai arrow function, memakai array methods (bukan `for` manual)
- [ ] **Presentasi**: siswa mampu menjelaskan alur data dari pemanggilan fungsi sampai perubahan pada array

## 7. Tantangan (opsional)

Cari tahu (searching singkat) method bawaan `Array.prototype.sort()` — coba urutkan `daftarTugas` berdasarkan status (tugas aktif tampil lebih dulu) sebelum ditampilkan. Method ini butuh sebuah "fungsi pembanding" — coba pahami cara kerjanya lewat dokumentasi/contoh sederhana.
