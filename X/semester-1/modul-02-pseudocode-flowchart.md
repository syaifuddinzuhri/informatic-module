# Modul 2 — Menyusun Algoritma: Pseudocode & Flowchart

**Minggu ke:** 3 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Menjelaskan fungsi pseudocode dan flowchart sebagai alat bantu menyusun algoritma sebelum menulis kode.
- Menuliskan algoritma sederhana dalam bentuk pseudocode dengan kata kunci yang konsisten.
- Mengidentifikasi bentuk, fungsi, dan aturan pemakaian tiap simbol flowchart standar.
- Menggambar flowchart sederhana (alur sekuensial maupun dengan satu percabangan) menggunakan simbol yang benar.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| Pseudocode | Penulisan algoritma dengan bahasa semi-formal, mirip bahasa pemrograman tapi bebas aturan sintaks |
| Flowchart | Diagram alur yang menggambarkan algoritma menggunakan simbol-simbol standar, dihubungkan garis alir |
| Terminator (Oval) | Menandai **titik mulai** dan **titik selesai** sebuah proses/algoritma |
| Proses (Persegi Panjang) | Menandai satu aksi/langkah pengolahan, misalnya perhitungan atau pemberian nilai ke variabel |
| Input/Output (Jajar Genjang) | Menandai pembacaan data dari pengguna (input) atau penampilan hasil (output) |
| Keputusan/Decision (Belah Ketupat) | Menandai percabangan — titik di mana alur terbagi berdasarkan suatu kondisi (benar/salah) |
| Garis Alir (Connector/Panah) | Garis berpanah yang menghubungkan simbol satu ke simbol berikutnya, menunjukkan **urutan** dan **arah** eksekusi |

## 3. Penjelasan

Sebelum menulis kode, programmer profesional biasa merancang solusinya dulu di atas kertas — ini menghindari kesalahan logika yang mahal diperbaiki setelah kode ditulis panjang. Pseudocode dan flowchart adalah dua alat bantu paling umum untuk merancang solusi ini, dan keduanya menjawab pertanyaan yang sama: *"Apa langkah-langkah untuk menyelesaikan masalah ini?"* — hanya beda representasi (teks vs gambar).

### 3.1 Aturan Menulis Pseudocode

**Pseudocode** ditulis dengan kata kunci sederhana — tidak ada aturan baku bahasa pemrograman tertentu, tapi tetap perlu mengikuti konvensi agar mudah dibaca dan tidak ambigu:

- Selalu diawali kata kunci `MULAI` dan diakhiri `SELESAI` — menandai batas jelas awal dan akhir algoritma.
- Gunakan kata kunci standar secara konsisten sepanjang algoritma: `BACA` (menerima input), `TULIS` (menampilkan output), `JIKA ... MAKA ... JIKA TIDAK` (percabangan), `ULANGI`/`SELAMA` (perulangan).
- **Satu instruksi per baris** — jangan menggabungkan dua aksi berbeda dalam satu baris agar mudah ditelusuri.
- Gunakan **indentasi** (spasi menjorok ke kanan) untuk menandai instruksi yang berada "di dalam" sebuah percabangan atau perulangan — sama seperti nanti akan terlihat di kode JavaScript/PHP sungguhan (Modul 7 dan seterusnya).
- Nama variabel ditulis konsisten dari awal sampai akhir (jangan menulis `bilangan` di satu baris lalu `angka` di baris lain untuk maksud yang sama).

### 3.2 Aturan & Bentuk Simbol Flowchart

Flowchart menggambarkan alur yang sama secara visual. Setiap bentuk (simbol) punya **makna khusus** — memilih bentuk yang salah membuat flowchart menyesatkan untuk dibaca orang lain:

| Bentuk | Nama | Kapan dipakai |
|---|---|---|
| Oval/elips | Terminator | HANYA untuk "Mulai" (satu kali, di awal) dan "Selesai" (bisa lebih dari satu, di tiap ujung alur) |
| Persegi panjang | Proses | Untuk aksi pengolahan data, misalnya `luas <- panjang * lebar` |
| Jajar genjang | Input/Output | Untuk `BACA` (input) maupun `TULIS` (output) — perhatikan: bentuknya sama, konteks isi teksnya yang membedakan |
| Belah ketupat | Keputusan | Untuk titik pengecekan kondisi — **wajib** punya minimal 2 garis keluar berlabel jelas (misalnya "Ya"/"Tidak" atau "Benar"/"Salah") |
| Panah | Garis Alir | Menghubungkan simbol satu ke simbol berikutnya; arah panah menunjukkan urutan yang harus diikuti |

Aturan tambahan yang penting ditekankan ke siswa:
1. **Satu titik mulai** — flowchart hanya boleh punya **satu** simbol "Mulai", tapi boleh punya **lebih dari satu** simbol "Selesai" (misalnya bila ada beberapa kemungkinan hasil akhir dari percabangan).
2. **Arah alir konsisten** — umumnya digambar dari atas ke bawah, atau kiri ke kanan. Hindari garis yang menyilang/berputar tanpa arah jelas.
3. **Setiap belah ketupat wajib bercabang** — tidak ada gunanya menggambar simbol keputusan jika hanya punya satu garis keluar; itu tandanya seharusnya dipakai simbol Proses biasa.
4. **Semua jalur harus berakhir** — setiap cabang dari keputusan, pada akhirnya, harus menuju simbol "Selesai" (baik langsung maupun setelah melalui proses lain).

## 4. Contoh

Berikut 3 contoh kasus dengan kombinasi bentuk flowchart yang berbeda-beda, dari yang paling sederhana (tanpa percabangan) sampai yang memakai satu keputusan.

### Contoh 1 — Alur Sekuensial Murni (tanpa keputusan): Menghitung Luas & Keliling Persegi Panjang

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

**Flowchart:**
```mermaid
flowchart TD
    A([Mulai]) --> B[/Input panjang/]
    B --> C[/Input lebar/]
    C --> D[luas = panjang x lebar]
    D --> E[keliling = 2 x panjang + lebar]
    E --> F[/Tampilkan luas dan keliling/]
    F --> G([Selesai])
```

**Penjelasan bentuk:** Contoh ini hanya memakai 3 jenis simbol — **Terminator** (mulai/selesai), **Input/Output** (jajar genjang, untuk membaca `panjang`/`lebar` dan menampilkan hasil), dan **Proses** (persegi panjang, untuk menghitung `luas` dan `keliling`). Tidak ada simbol **Keputusan** karena alurnya murni berurutan — setiap langkah pasti dijalankan tepat satu kali, tanpa ada pilihan jalur.

### Contoh 2 — Satu Keputusan Sederhana: Menentukan Bilangan Genap atau Ganjil

**Pseudocode:**
```
MULAI
BACA bilangan
JIKA bilangan MOD 2 SAMA DENGAN 0 MAKA
    TULIS "Genap"
JIKA TIDAK
    TULIS "Ganjil"
SELESAI
```

**Flowchart:**
```mermaid
flowchart TD
    A([Mulai]) --> B[/Input bilangan/]
    B --> C{bilangan mod 2 == 0 ?}
    C -->|Ya| D[/Tampilkan Genap/]
    C -->|Tidak| E[/Tampilkan Ganjil/]
    D --> F([Selesai])
    E --> F
```

**Penjelasan bentuk:** Di sinilah simbol **Keputusan** (belah ketupat) pertama kali dipakai — berisi pertanyaan `bilangan mod 2 == 0 ?` yang hanya punya dua kemungkinan jawaban. Perhatikan **dua garis keluar** dari belah ketupat, masing-masing diberi label "Ya" dan "Tidak" — dua jalur ini menuju simbol Proses/Output yang berbeda, tapi akhirnya **bertemu kembali** di satu simbol "Selesai" yang sama (menerapkan aturan "semua jalur harus berakhir").

### Contoh 3 — Keputusan dengan Dua Input: Menentukan Bilangan Terbesar dari 2 Bilangan

**Pseudocode:**
```
MULAI
BACA a
BACA b
JIKA a > b MAKA
    TULIS "Bilangan terbesar adalah a"
JIKA TIDAK
    TULIS "Bilangan terbesar adalah b"
SELESAI
```

**Flowchart:**
```mermaid
flowchart TD
    A([Mulai]) --> B[/Input a dan b/]
    B --> C{a > b ?}
    C -->|Ya| D[/Tampilkan a sebagai terbesar/]
    C -->|Tidak| E[/Tampilkan b sebagai terbesar/]
    D --> F([Selesai])
    E --> F
```

**Penjelasan bentuk:** Strukturnya mirip Contoh 2 (satu belah ketupat, dua cabang "Ya"/"Tidak"), tapi kali ini ada **dua** simbol Input/Output di awal (`BACA a` dan `BACA b`) sebelum masuk ke Keputusan — menunjukkan bahwa jajar genjang bisa dipakai berulang kali sesuai jumlah data yang perlu dibaca. Contoh ini juga menjadi jembatan menuju Tantangan di bagian akhir modul (menentukan bilangan terbesar dari **3** bilangan), yang akan membutuhkan lebih dari satu belah ketupat sekaligus (percabangan bertingkat, dibahas formal di Modul 4).

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Buat pseudocode DAN flowchart untuk menentukan kelulusan siswa: jika nilai ≥ 75 maka "Lulus", jika tidak maka "Tidak Lulus". Gunakan Contoh 2 di atas sebagai acuan bentuk (satu belah ketupat, dua cabang menuju satu "Selesai").

**Tugas rumah:**
Buat pseudocode dan flowchart untuk mengonversi suhu Celsius ke Fahrenheit (rumus: F = C × 9/5 + 32). Gambar flowchart boleh manual di kertas (difoto) atau menggunakan aplikasi (draw.io, Canva, dsb) — acuan bentuk: alur sekuensial murni seperti Contoh 1 (tanpa keputusan).

## 6. Asesmen Formatif

- [ ] Pseudocode ditulis berurutan dengan kata kunci yang konsisten (MULAI/BACA/TULIS/SELESAI)
- [ ] Flowchart menggunakan simbol yang sesuai fungsinya (bukan asal bentuk)
- [ ] Setiap belah ketupat (jika ada) memiliki minimal 2 garis keluar berlabel jelas
- [ ] Alur flowchart logis dari satu "Mulai" sampai ke "Selesai" tanpa langkah yang hilang atau garis yang menggantung
- [ ] Siswa dapat menjelaskan alasan pemilihan tiap bentuk simbol yang dipakai dalam flowchart buatannya sendiri

## 7. Tantangan (opsional)

Buat pseudocode dan flowchart untuk menentukan bilangan terbesar dari 3 bilangan yang diinput pengguna. Petunjuk: kasus ini butuh lebih dari satu belah ketupat — coba rancang dulu di atas kertas, bagian mana yang perlu dicek lebih dulu agar tidak ada kemungkinan yang terlewat.
