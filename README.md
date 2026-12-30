# Nota SPBU Pertamina (Web App)

Aplikasi web sederhana untuk mengedit, melihat preview, mencetak lewat browser, serta mencetak langsung ke **printer thermal Bluetooth 58mm (ESC/POS)** dengan logo Pertamina (raster bitmap).

## Fitur
- Pilihan dropdown **Shift** (1, 2, 3) dan **Pulau / Pompa** (1, 2, 3).
- Pemilih **Tanggal & Waktu** (`datetime-local` dengan dukungan detik) otomatis terformat ke `DD/MM/YYYY HH:mm:ss`.
- Kolom input **No. Plat Kendaraan** dan **Odometer**.
- Logo vektor **SVG Pertamina** yang ikut tercetak tajam baik lewat **Print Nota** maupun **Print via Bluetooth** (ukuran `160x32` px di tengah atas `4458115`).
- Font **Roboto Condensed** (`tabular-nums`) menyerupai cetakan printer thermal asli.

## Cara Mengunggah ke GitHub Pages
1. Buat repository baru di GitHub.
2. Upload file `index.html` dan `README.md` dari arsip zip ini ke repository tersebut.
3. Buka **Settings** → **Pages**.
4. Pada bagian **Build and deployment**, pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
5. Buka URL GitHub Pages Anda (otomatis menggunakan HTTPS agar fitur **Web Bluetooth** dapat digunakan di Google Chrome / Microsoft Edge).
