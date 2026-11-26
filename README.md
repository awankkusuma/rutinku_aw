# RUTINKU
Aplikasi pengingat rutinitas & kontrol keuangan pribadi (Android, offline, tanpa hosting).

## Cara build APK
1. Buat repository baru di GitHub, upload semua isi folder ini (termasuk folder `.github`).
2. Buka tab **Actions** > **Build APK** > **Run workflow** (otomatis jalan juga tiap push ke `main`).
3. Setelah hijau, buka run tersebut, unduh **RUTINKU-apk** di bagian Artifacts, ekstrak zip, lalu pasang `app-debug.apk` di HP.

Data tersimpan di HP (offline). Gunakan menu Asisten > Cadangan data untuk menyalin cadangan.

## Foto & baca struk
Di menu Catat, lampirkan foto struk (kamera/galeri). Tombol **Baca otomatis** membaca struk langsung di HP (OCR Tesseract, tanpa internet dan tanpa kunci API) untuk mengisi total, toko, tanggal, dan kategori. Foto tersimpan sebagai lampiran catatan.
