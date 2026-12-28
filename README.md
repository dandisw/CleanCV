# CleanCV

**CleanCV** adalah alat berbasis web ringan (satu file HTML) untuk mengubah CV dari format **`.txt`**, **`.pdf`**, maupun **`.docx`** menjadi dokumen **PDF ramah ATS (Applicant Tracking System)** secara otomatis dan instan. Seluruh proses berjalan 100% di sisi browser (*client-side*), tanpa server, tanpa database, dan tanpa memerlukan API key.

## Fitur Utama

- **100% Client-Side & Privasi Aman**: Data CV diproses langsung di browser Anda dan tidak pernah dikirim ke server mana pun.
- **Upload Multi-Format (`.TXT`, `.PDF`, `.DOCX`)**:
  - Mendukung tombol **Choose File** yang eksplisit di navigasi atas dan kotak upload.
  - Mendukung fitur **Drag & Drop** langsung ke area upload.
  - Menggunakan **PDF.js** (ekstraksi teks PDF) dan **Mammoth.js** (ekstraksi teks Word `.docx`).
- **Auto-Format ATS Otomatis**:
  - Otomatis mendeteksi heading standar (Bahasa Indonesia & Inggris) seperti *Profil*, *Pengalaman Kerja*, *Pendidikan*, *Keahlian*, dan *Sertifikasi*.
  - Menyeragamkan berbagai simbol *bullet point* menjadi format terstruktur `- `.
  - Tersedia tombol **Auto-Format ATS** untuk merapikan teks mentah hasil *copy-paste*.
- **Panel Kustomisasi Real-Time**:
  - **Tipografi**: Pilihan font standar ATS (`Arial`, `Calibri / Segoe UI`, `Times New Roman`, `Georgia`), slider ukuran huruf (`8.5pt–11.5pt`), dan spasi baris (`1.15–1.65`).
  - **Tata Letak & Margin**: Posisi header (*Center* atau *Left*), margin atas/bawah (`8–22mm`), margin kiri/kanan (`10–24mm`), serta jarak antar bagian (`6–20px`).
  - **Warna Aksen (ATS-Safe)**: Pilihan warna judul dan garis pemisah (*Hitam Tegas*, *Navy*, *Teal Gelap*, *Slate*) dilengkapi tombol **Reset Kustomisasi**.
- **UI/UX Tajam & Minimalis**: Antarmuka *crisp* dengan garis solid berkontras tinggi serta *live preview* kertas A4 yang akurat.
- **Ekspor Ganda**:
  - **Unduh `.TXT`** untuk menyimpan hasil teks yang sudah terstruktur.
  - **Cetak / Simpan PDF** dengan optimasi `@media print` agar toolbar dan editor tersembunyi otomatis saat diekspor ke PDF.

## Cara Menggunakan

1. Unduh atau *clone* repositori ini:
   ```bash
   git clone https://github.com/<username-anda>/<nama-repo>.git
   ```
2. Buka file `index.html` langsung di browser modern (Chrome, Edge, Firefox, atau Safari).
3. Klik tombol **Choose File** untuk mengunggah file `.txt`, `.pdf`, atau `.docx` (atau tarik file ke kotak upload).
   > *Catatan:* Ekstraksi file `.pdf` dan `.docx` membutuhkan koneksi internet saat pertama kali memuat library PDF.js dan Mammoth.js dari CDN. Format `.txt` tetap berjalan penuh secara offline.
4. Periksa dan rapikan teks di tab **Editor & Upload** (gunakan tombol **Auto-Format ATS** jika diperlukan).
5. Buka tab **Kustomisasi** untuk mengatur font, ukuran huruf, spasi, margin, dan warna aksen.
6. Klik **Cetak / Simpan PDF**, pilih tujuan **Save as PDF**, ukuran kertas **A4**, dan **matikan opsi *Headers and footers*** agar hasil PDF benar-benar bersih untuk sistem ATS.

## Format File `.TXT` yang Didukung

Jika Anda membuat atau mengedit file `.txt` secara manual, gunakan struktur berikut:

```text
NAMA LENGKAP
Posisi / Bidang Keahlian
Kota, Negara
Nomor HP | email@contoh.com
LinkedIn: linkedin.com/in/username

------------------------------------------------------------
PROFIL PROFESIONAL
------------------------------------------------------------
Ringkasan singkat mengenai latar belakang dan keahlian utama Anda.

------------------------------------------------------------
PENGALAMAN KERJA
------------------------------------------------------------
Nama Jabatan
Nama Perusahaan | Kota, Negara | Bulan Tahun – Sekarang
- Poin pencapaian atau tanggung jawab pertama.
- Poin pencapaian atau tanggung jawab kedua.

------------------------------------------------------------
KEAHLIAN TEKNIS
------------------------------------------------------------
- Kategori Keahlian: Skill A, Skill B, Skill C.
```

## Lisensi

Proyek ini dirilis dengan lisensi **MIT**—bebas digunakan, dimodifikasi, dan dibagikan untuk kebutuhan pribadi maupun pengembangan lebih lanjut.
