# CleanCV

**CleanCV** adalah alat berbasis web ringan (satu file HTML) untuk mengubah file CV berformat teks polos (`.txt`) menjadi dokumen **PDF ramah ATS (Applicant Tracking System)** secara otomatis dan instan. Seluruh proses berjalan langsung di browser (*client-side*), tanpa server, tanpa database, dan tanpa memerlukan API key.

## Fitur Utama

- **100% Client-Side & Offline-Capable**: Data CV Anda tidak pernah dikirim ke server mana pun—aman untuk privasi.
- **Drag & Drop / Upload `.TXT`**: Unggah file `.txt` secara langsung atau tempel (*paste*) teks CV ke dalam editor.
- **Live Preview A4**: Perubahan teks langsung terlihat secara *real-time* dalam tata letak kertas A4 yang bersih.
- **Parsing Struktur Otomatis**:
  - Blok di atas garis pemisah pertama otomatis menjadi **Header** (Nama, Headline, dan Kontak).
  - Garis pemisah (`-----`) mengapit **Judul Bagian** (mis. *PROFIL PROFESIONAL*, *PENGALAMAN KERJA*).
  - Baris dengan tanda pipe (`|`) otomatis merapikan **Instansi / Lokasi** (kiri) dan **Periode Tanggal** (kanan).
  - Awalan `- `, `• `, atau `* ` otomatis diubah menjadi daftar poin (*bullet list*), dengan label sebelum titik dua (`:`) dicetak tebal.
- **Kustomisasi Ringkas**: Pilih jenis huruf standar ATS (`Arial`, `Calibri`, atau `Times New Roman`) dan ukuran huruf (`9 pt`, `9.8 pt`, atau `10.5 pt`).
- **Ekspor PDF Bersih**: Optimasi `@media print` memastikan toolbar dan editor tersembunyi saat Anda menekan **Cetak / Simpan PDF**.

## Cara Menggunakan

1. Unduh atau *clone* repositori ini:
   ```bash
   git clone [https://github.com/](https://github.com/)<username-anda>/<nama-repo>.git
