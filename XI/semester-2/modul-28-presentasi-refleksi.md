# Modul 28 — Presentasi Proyek & Refleksi Belajar Kelas XI

**Minggu ke:** 15 (Semester 2) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Mempresentasikan proyek akhir tahun dengan menjelaskan arsitektur aplikasi (alur data, keamanan, struktur file).
- Merefleksikan perkembangan kemampuan algoritma dan coding selama Kelas XI dibanding Kelas X.
- Menjelaskan pentingnya keamanan data dan tanggung jawab dalam membangun aplikasi yang menyimpan data pengguna.

## 2. Konsep Kunci

| Istilah | Arti singkat |
|---|---|
| Arsitektur aplikasi | Gambaran besar bagaimana bagian-bagian aplikasi (halaman, database, sistem login) saling terhubung |
| Refleksi lintas tahun | Membandingkan kemampuan/pemahaman saat ini dengan tahun sebelumnya untuk melihat perkembangan nyata |

## 3. Penjelasan

Modul penutup tahun ini menekankan dua hal yang lebih dalam dibanding Kelas X: **kompleksitas aplikasi yang dibangun sudah jauh lebih tinggi** (melibatkan basis data dan keamanan), dan siswa perlu mulai terbiasa menjelaskan **arsitektur**, bukan cuma alur logika satu fitur.

Presentasi kali ini idealnya mencakup gambaran menyeluruh: bagaimana halaman-halaman saling terhubung (diagram sederhana boleh digambar tangan), bagaimana data mengalir dari form ke database dan kembali ke tampilan, dan bagaimana sistem login melindungi data.

Bagian refleksi tahun ini juga penting membahas **keamanan** secara khusus (Modul 26) — siswa baru saja belajar bahwa kode yang "terlihat berfungsi" belum tentu aman (SQL Injection, password plain text). Ini kesempatan menanamkan kebiasaan berpikir kritis: "apakah kode ini rawan disalahgunakan?" — sikap yang penting dibawa ke Kelas XII dan dunia kerja.

## 4. Struktur Kegiatan

**Bagian 1 — Presentasi Proyek (±60 menit, disesuaikan jumlah siswa):**
Tiap siswa presentasi 4-5 menit mencakup:
1. Aplikasi apa yang dibangun, dan siapa "pengguna"-nya (siapa yang login, data apa yang dikelola)?
2. Bagaimana arsitekturnya (halaman apa saja, bagaimana terhubung ke database)?
3. Bagaimana keamanan diterapkan (prepared statement, password hashing)?
4. Demo langsung: login, tambah data, edit, hapus — tunjukkan aplikasi bekerja end-to-end.
5. Tantangan terbesar dan cara mengatasinya.

**Bagian 2 — Refleksi Belajar Kelas XI (±20 menit):**
Diskusi kelas atau tulisan singkat, menjawab:
- Apa perbedaan paling terasa antara kemampuan coding di awal Kelas XI (algoritma, rekursi, sorting) dan di akhir tahun (aplikasi CRUD dengan login)?
- Materi mana yang paling menantang: algoritma lanjutan (rekursi/sorting), JavaScript modern (async/fetch), atau PHP+database?
- Bagaimana rencana belajar untuk Kelas XII?

**Bagian 3 — Diskusi Keamanan & Tanggung Jawab Digital (±10 menit):**
Diskusi dipandu guru: mengapa aplikasi yang menyimpan data pengguna (nama, password, dll) punya tanggung jawab lebih besar dibanding aplikasi sederhana Kelas X, dan apa konsekuensi nyata jika sebuah aplikasi tidak aman (kebocoran data, penyalahgunaan akun).

## 5. Latihan/Tugas

**Di kelas:** Presentasi proyek (lihat struktur di atas).

**Tugas rumah (individu):**
Tulis refleksi singkat (1 halaman) berisi: perbandingan kemampuan diri di awal vs akhir Kelas XI, 1 konsep yang paling berkesan (boleh dari algoritma, JavaScript, atau PHP/database), dan 1 target belajar untuk Kelas XII.

## 6. Asesmen Formatif

- [ ] Presentasi menjelaskan arsitektur aplikasi secara menyeluruh, bukan hanya satu fitur
- [ ] Siswa dapat menjelaskan alasan penerapan prepared statement/password hashing pada proyeknya
- [ ] Refleksi tertulis menunjukkan kesadaran perkembangan kemampuan dari awal ke akhir tahun
- [ ] Siswa dapat menjelaskan minimal 1 risiko keamanan dan cara mengatasinya

## 7. Penutup Tahun Ajaran

Modul ini menutup roadmap kelas XI. Proyek CRUD dengan login yang sudah dibangun dapat menjadi portofolio penting siswa serta bahan evaluasi guru untuk menyesuaikan roadmap kelas XII (materi lanjutan yang lebih kompleks, misalnya pengembangan API, arsitektur MVC, atau proyek kolaboratif skala lebih besar).
