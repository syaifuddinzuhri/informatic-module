# Modul 13 — Form Kontak & Validasi Interaktif

**Minggu ke:** 15 (Semester 1) | **Alokasi:** 2 JP (90 menit)

---

## 1. Tujuan Pembelajaran

- Membangun form kontak (nama, email, pesan) menggunakan HTML dan styling CSS.
- Menerapkan validasi dasar dengan JavaScript (field kosong, format email sederhana).
- Menampilkan pesan sukses/error yang jelas tanpa reload halaman.

## 2. Konsep Kunci

Modul ini menghubungkan kembali materi form dan validasi JavaScript dari Kelas X (Modul 18) dengan gaya HTML semantik dan CSS yang sudah dipelajari di Semester 1 Kelas XI (Modul 7-9) — menjadi bagian "Kontak" dari Website Portofolio Pribadi.

## 3. Penjelasan

Form kontak adalah bagian standar hampir semua website portofolio/personal. Alur validasi yang dipelajari di Kelas X (`event.preventDefault()`, mengambil `.value`, mengecek kondisi) dipakai kembali, kali ini pada form dengan tampilan yang lebih rapi.

```html
<section id="kontak">
  <h2>Hubungi Saya</h2>
  <form id="formKontak">
    <input type="text" id="nama" placeholder="Nama">
    <input type="email" id="email" placeholder="Email">
    <textarea id="pesan" placeholder="Pesan Anda"></textarea>
    <button type="submit">Kirim</button>
  </form>
  <p id="hasilKontak"></p>
</section>
```

```javascript
const form = document.getElementById("formKontak");
const hasil = document.getElementById("hasilKontak");

form.addEventListener("submit", (event) => {
  event.preventDefault();

  const nama = document.getElementById("nama").value.trim();
  const email = document.getElementById("email").value.trim();
  const pesan = document.getElementById("pesan").value.trim();

  if (nama === "" || email === "" || pesan === "") {
    hasil.textContent = "Semua field wajib diisi!";
    hasil.style.color = "red";
    return;
  }

  if (!email.includes("@")) {
    hasil.textContent = "Format email tidak valid!";
    hasil.style.color = "red";
    return;
  }

  hasil.textContent = `Terima kasih, ${nama}! Pesanmu sudah "terkirim" (simulasi).`;
  hasil.style.color = "green";
  form.reset();
});
```

```css
#formKontak {
  display: flex;
  flex-direction: column;
  gap: 12px;
  max-width: 400px;
}

#formKontak input,
#formKontak textarea {
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 6px;
  font-family: inherit;
}

#formKontak button {
  padding: 10px;
  border: none;
  border-radius: 6px;
  background-color: #2c3e50;
  color: white;
  cursor: pointer;
}
```

> Catatan: pengecekan `!email.includes("@")` adalah validasi **sangat sederhana**, cukup untuk latihan tingkat SMA. Validasi email yang lebih ketat (menggunakan *regular expression*) bisa diperkenalkan sebagai pengayaan di kelas berikutnya bila relevan.

## 4. Contoh

Perhatikan `flex-direction: column` pada `#formKontak` (Modul 9) — dipakai di sini karena form perlu disusun **vertikal** (satu input per baris), berbeda dari navigasi/galeri yang disusun horizontal.

## 5. Latihan/Tugas

**Di kelas (individu, 30 menit):**
Bangun form kontak seperti contoh di atas, terapkan validasi field kosong dan format email dasar. Uji dengan data valid, data kosong, dan email tanpa "@".

**Tugas rumah:**
Tambahkan validasi tambahan: pesan minimal 10 karakter (`pesan.length >= 10`), dan tampilkan pesan error yang spesifik untuk kondisi ini (berbeda dari pesan "field kosong").

## 6. Asesmen Formatif

- [ ] `event.preventDefault()` digunakan agar halaman tidak reload saat submit
- [ ] Validasi field kosong dan format email dasar bekerja dengan benar
- [ ] Pesan sukses/error ditampilkan dengan jelas dan berbeda warna
- [ ] Form dan tampilannya konsisten dengan gaya CSS bagian lain website (Modul 8-9)

## 7. Tantangan (opsional)

Tambahkan penghitung karakter otomatis di bawah `<textarea>` pesan (misalnya "45/200 karakter") yang diperbarui setiap kali pengguna mengetik, menggunakan event `input`.
