# Modul 11 — Proyek Mini 2: Halaman "Tentang Saya"

**Minggu ke:** 13 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Mengintegrasikan HTML semantik (Modul 7), CSS & Flexbox (Modul 8-9), dan JavaScript/DOM (Modul 10) dalam satu halaman utuh.
- Membangun halaman profil pribadi yang rapi, terstruktur, dan sebagian kontennya dikendalikan dari data JavaScript.
- Mempresentasikan halaman dan menjelaskan pilihan desain/struktur yang diambil.

## 2. Konsep Kunci

Modul ini adalah proyek integratif kedua di Semester 1 — menggabungkan seluruh materi web (Modul 7-10) menjadi satu halaman nyata: **"Tentang Saya"**, bagian pertama dari Website Portofolio Pribadi yang akan disempurnakan di Modul 12-14.

## 3. Penjelasan

Halaman "Tentang Saya" biasanya berisi: foto/avatar (boleh placeholder), nama dan deskripsi singkat, daftar keahlian/skill, dan mungkin daftar hobi atau minat. Modul ini mendorong siswa merender sebagian konten (misalnya daftar skill) dari **array data JavaScript**, bukan menulis semuanya manual di HTML — melatih kembali pola Modul 10.

Struktur yang disarankan:
```html
<section id="tentang">
  <div class="profil">
    <img src="foto.jpg" alt="Foto profil" class="foto-profil">
    <div>
      <h2>Nama Saya</h2>
      <p>Deskripsi singkat tentang diri, minat, dan tujuan belajar coding.</p>
    </div>
  </div>

  <h3>Keahlian</h3>
  <div class="daftar-skill" id="daftarSkill"></div>
</section>
```
```css
.profil {
  display: flex;
  gap: 20px;
  align-items: center;
}

.foto-profil {
  width: 120px;
  height: 120px;
  border-radius: 50%; /* membuat gambar jadi bulat */
}

.daftar-skill {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.skill-tag {
  background-color: #eee;
  padding: 6px 12px;
  border-radius: 999px;
}
```
```javascript
const daftarSkill = ["HTML", "CSS", "JavaScript", "Logika Pemrograman"];

document.getElementById("daftarSkill").innerHTML = daftarSkill
  .map(skill => `<span class="skill-tag">${skill}</span>`)
  .join("");
```

## 4. Contoh

Kombinasi `border-radius: 50%` pada gambar persegi menghasilkan foto profil bulat — trik CSS sederhana yang sangat umum dipakai di halaman profil/portofolio. `.daftar-skill` memakai flexbox (Modul 9) dengan `flex-wrap` agar tag skill otomatis turun baris jika banyak.

## 5. Latihan/Tugas

**Di kelas + lanjutan di rumah (individu):**
1. Bangun halaman "Tentang Saya" sesuai struktur di atas, isi dengan data diri sendiri.
2. Render daftar skill dari array JavaScript (bukan ditulis manual), minimal 5 skill.
3. Styling menggunakan CSS (Modul 8) dan flexbox (Modul 9) agar rapi dan enak dipandang.

## 6. Asesmen Formatif (Rubrik Proyek)

- [ ] **Struktur HTML**: menggunakan elemen semantik yang sesuai (section, dst)
- [ ] **Styling**: box model dan flexbox diterapkan dengan rapi (profil sejajar, skill tag tersusun dan turun baris)
- [ ] **Data-driven**: daftar skill dirender dari array JavaScript, bukan ditulis manual
- [ ] **Presentasi**: siswa dapat menjelaskan struktur HTML dan bagaimana data skill ditampilkan

## 7. Tantangan (opsional)

Tambahkan efek `:hover` pada `.skill-tag` (misalnya berubah warna saat kursor diarahkan) menggunakan CSS pseudo-class `:hover`.
