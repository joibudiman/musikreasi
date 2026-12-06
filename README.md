# Lagu Kreator

Aplikasi web satu file (*single-file*) untuk membantu musisi dan penulis lagu merangkai lirik, progresi akord, struktur lagu, serta panduan aransemen instrumen.

Repositori: [github.com/joibudiman/musikreasi](https://github.com/joibudiman/musikreasi)

## Fitur Utama

- **Parameter Komposisi Lengkap**: Mendukung tipe lagu Vokal + Musik maupun Instrumental, pilihan genre, mood, tempo (BPM), serta bahasa lirik (Indonesia & Inggris).
- **Kustomisasi Vokal**: Pilihan jenis vokal (Male, Female, Duet, Anak Kecil Laki-laki, Anak Kecil Perempuan) dan karakter suara (Natural, Intimate, Serak, Berbisik, Keras).
- **Dua Pilihan Mesin AI**:
  - **Google Gemini**: Menggunakan API Cloud dengan pilihan model (`gemini-3.5-flash-lite`, `gemini-2.5-flash`, `gemini-2.5-pro`, `gemini-2.0-flash`).
  - **Ollama Lokal**: Berjalan sepenuhnya secara offline di perangkat Anda tanpa batas kuota API, dilengkapi deteksi otomatis model yang terinstal.
- **Panduan Ollama Terintegrasi**: Halaman khusus berisi langkah instalasi Ollama untuk Windows, Linux, macOS, dan Android (Termux), beserta rekomendasi model ringan.
- **Riwayat & Ekspor**: Hasil lagu tersimpan otomatis di `localStorage` browser dan dapat disalin atau diunduh dalam format `.txt`.
- **Mode Gelap & Error Log**: Mendukung tema terang/gelap serta pencatatan error (*error log*) untuk memudahkan pelacakan kendala API atau koneksi.

## Cara Menjalankan

Aplikasi ini tidak memerlukan proses *build* atau instalasi *dependency* tambahan.

1. Unduh atau *clone* repositori ini:
   ```bash
   git clone https://github.com/joibudiman/musikreasi.git
   ```
2. Buka file `lagu_kreator.html` (atau `index.html`) langsung menggunakan browser modern (Chrome, Firefox, Edge, Safari).

## Konfigurasi AI

### Menggunakan Google Gemini
1. Klik ikon **Pengaturan AI** (roda gigi) di pojok kanan atas.
2. Pilih **Google Gemini**.
3. Masukkan API Key yang didapatkan dari [Google AI Studio](https://aistudio.google.com/app/apikey), pilih model yang diinginkan, lalu simpan.

### Menggunakan Ollama (Lokal)
1. Pastikan Ollama sudah terpasang dan berjalan di perangkat Anda dengan mengizinkan akses CORS dari browser (`OLLAMA_ORIGINS="*"`).
2. Buka menu **Pengaturan AI**, pilih **Ollama Lokal**, lalu klik **Deteksi Ulang** untuk memuat daftar model yang tersedia di PC Anda.
3. Panduan lengkap per sistem operasi dapat dilihat langsung pada tab **Panduan Ollama** di dalam aplikasi.

## Catatan

Seluruh data API Key, riwayat lagu, dan log error disimpan secara lokal di browser pengguna (`localStorage`) dan tidak dikirim ke server pihak ketiga selain endpoint AI yang dipilih.

---
Lagu Kreator by Budijoi
