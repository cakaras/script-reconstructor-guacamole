# Guacamole Protocol Screen Reconstructor (v3)

Alat bantu analisis forensik dan triage untuk merekonstruksi tampilan layar *Virtual Machine* secara real-time dari *traffic* protokol Apache Guacamole. Skrip ini dikembangkan khusus dengan teknik *reverse-engineering* terhadap implementasi protokol yang digunakan pada platform analisis malware (tria.ge).

## 🚀 Fitur Utama

- **Full Fidelity Reconstruction**: Mendukung rendering berbasis layer (off-screen layers) sesuai spesifikasi protokol Guacamole.
- **Real-time HUD**: Menampilkan status koneksi, resolusi VM, jumlah tile yang diterima, frame rate, dan akumulasi data (bandwidth).
- **Layer Composition**: Menangani instruksi `copy`, `move`, dan `cfill` untuk penggabungan layer yang akurat.
- **Export Capability**: Dilengkapi tombol 💾 **Save** untuk menangkap tampilan layar saat ini menjadi file PNG.
- **Unauthenticated Monitoring**: Dirancang untuk berjalan di lingkungan browser tanpa memerlukan sesi autentikasi aktif selama URL WebSocket valid tersedia.

## 🛠️ Cara Penggunaan

1. **Dapatkan URL WebSocket**:
   - Buka DevTools (F12) pada browser saat memantau sesi di tria.ge.
   - Cari koneksi WebSocket di tab *Network*.
   - Salin URL-nya (biasanya diawali dengan `wss://tria.ge/live/...`).

2. **Konfigurasi Skrip**:
   - Buka file `payload_reconstructor_guacamole.js`.
   - Ganti nilai variabel `WS_URL` dengan URL yang baru saja Anda salin:
     ```javascript
     const WS_URL = "wss://tria.ge/live/ID-SAMPEL-ANDA...";
     ```

3. **Eksekusi**:
   - Buka tab baru dengan alamat `about:blank` (disarankan mode Incognito/Private).
   - Buka Console DevTools.
   - Tempel (*paste*) seluruh isi skrip dan tekan **Enter**.

## 📊 Perintah Konsol

Setelah skrip berjalan, Anda dapat memanggil fungsi-fungsi berikut langsung dari konsol:

- `saveCapture()`: Mengunduh screenshot layar saat ini.
- `wsStats()`: Menampilkan tabel statistik transmisi data.
- `wsLayers()`: Melihat daftar layer aktif dan dimensinya.
- `wsClose()`: Memutuskan koneksi WebSocket secara manual.

## ⚙️ Detail Teknis

Skrip ini mengimplementasikan parser kustom untuk format instruksi Guacamole: `LENGTH.VALUE,LENGTH.VALUE,...;`. 

Instruksi yang didukung:
- `size`: Mengatur dimensi canvas utama dan layer.
- `img` & `blob` & `end`: Menangani transmisi data gambar (JPEG/PNG) secara chunked (Base64).
- `copy`: Melakukan blitting antar layer.
- `rect` & `cfill`: Menggambar elemen UI geometris dan warna solid.
- `sync`: Sinkronisasi frame untuk komposisi akhir ke display utama.

## ⚠️ Disclaimer

Proyek ini dibuat untuk tujuan edukasi dan analisis keamanan. Pastikan Anda memiliki izin yang sah sebelum melakukan pemantauan atau rekonstruksi traffic pada sistem pihak ketiga.

---
*Reverse-engineered from actual tria.ge protocol capture.*
