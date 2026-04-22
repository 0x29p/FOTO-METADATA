# 🔍 OSINT Metadata & GPS Extractor

Sebuah tool *Command Line Interface* (CLI) berbasis Python yang dirancang untuk keperluan *Open-Source Intelligence* (OSINT) dan analisis forensik digital dasar. Skrip ini secara otomatis mengekstrak, mem-parsing, dan membersihkan data EXIF tersembunyi dari sebuah file gambar, termasuk mengubah koordinat mentah menjadi tautan Google Maps yang akurat.

⚠️ **DISCLAIMER:** *Tool ini dikembangkan murni untuk tujuan edukasi, analisis keamanan, dan demonstrasi kesadaran privasi (Privacy Awareness). Pengguna bertanggung jawab penuh atas file gambar yang dianalisis.*

---

## 🛠️ Fitur Utama
- **Device Fingerprinting:** Mengekstrak informasi perangkat keras (Merek & Tipe Kamera/Smartphone).
- **Timestamp Analysis:** Mengambil waktu asli (DateTimeOriginal) saat foto direkam, mem- *bypass* waktu modifikasi file.
- **GPS Extraction & Conversion:** Menemukan tag GPS tersembunyi dan mengonversi format *Degrees, Minutes, Seconds* (DMS) menjadi format Desimal untuk langsung diplot ke Google Maps.

---

## 💻 Tech Stack & Persyaratan Sistem
- **Environment:** Termux (Android) / Linux / Windows CMD
- **Bahasa:** Python 3.x
- **Library Utama:** `Pillow` (PIL) untuk pemrosesan gambar dan parsing data biner EXIF.

---

## 🚀 Cara Instalasi

1. **Perbarui sistem dan instal Python:**
   ```bash
   pkg update && pkg upgrade -y
   pkg install python -y
   ```

2. **Instal Library Pillow:**
   ```bash
   pip install Pillow
   ```

3. **Kloning Repository:**
   ```bash
   git clone 
   cd FOTO-METADATA
   ```

---

## 🎯 Cara Penggunaan

1. Siapkan file target berupa gambar (berformat `.jpg` atau `.jpeg`) dan letakkan di dalam direktori yang sama dengan file skrip.
2. Jalankan skrip melalui terminal:
   ```bash
   python osintapp.py
   ```
3. Saat diminta, masukkan nama file gambar tersebut (contoh: `target.jpg`).
4. Skrip akan langsung menganalisis file biner dan memuntahkan data metadata serta tautan Google Maps secara *real-time*.

---
*Dibuat dengan ☕ dan Terminal.*
