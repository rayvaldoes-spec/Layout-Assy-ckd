# IndusCAD 3D — Platform CAD Rekayasa Industri (Bahasa Indonesia)

Aplikasi CAD 3D & 2D berbasis web (PWA & siap build ke aplikasi Desktop Electron) untuk rekayasa industri, manufaktur, Kaizen, 5P, material handling, dan otomasi Karakuri.

## Fitur Utama
- **Antarmuka 100% Bahasa Indonesia** dengan 20 menu utama, Tema Gelap Lembut (*Soft Graphite*) & Tema Terang Lembut (*Matte Stone*) rendah kontras.
- **Viewport 3D Interaktif ala AutoCAD**: Zoom-to-Cursor, Orbit mengikuti titik part, klik ganda Zoom Object / Zoom Extents, grid lantai dinamis, dan mode **Layar Luas (`Tab`)**.
- **Manipulasi 3D Lengkap**: Gizmo X/Y/Z ramping, Putar, Skala 6 sisi, Snap Magnetik, **Gabungkan** (berlaku penuh untuk Geser, Rotasi kaku, Skala, Duplikat, Hapus, Cermin, Sejajar, Kunci, & Warna), **Pisahkan** (termasuk pecah sub-komponen Roller/Caster/Kaki), dan **Undo/Redo**.
- **Katalog & Template Industri Lengkap**: Roller Conveyor, Meja Kerja, Troli 3-Tingkat, Rak Material 4-Tingkat + Box Kontainer, Pallet Industri, Stasiun QC, Shadow Board 5P, Stasiun Limbah 3-Bin 5P, Karakuri Gravity Feeder, Pagar Pengaman, Panel Listrik, Motor + Gearbox, Pegas Heliks, Engsel, Sensor, Profil Hollow/T-Slot/Siku/C-Channel, Baut/Mur, Bearing, dan Gear.
- **Simulasi Universal & Hubungan Antar Part**: Semua part bisa diberi gerak (putar/geser/ayun) dan dihubungkan antar part (*Parent-Child*, *Roda Gigi Berlawanan*, *Sabuk Searah*, *Tuas*, *Putar ke Geser*).
- **Auto-Simpan Otomatis**: Hasil edit disimpan otomatis di penyimpanan lokal browser sehingga tidak kembali ke awal saat halaman ditutup atau dimuat ulang.
- **Sketsa 2D (Ekstrusi ke 3D), Gambar Teknik 2D Otomatis, Image-to-CAD, Asisten AI Bahasa Indonesia, & Ekspor STL/OBJ/DXF/SVG/PNG/BOM CSV/JSON**.

## Cara Deploy ke GitHub Pages (Langsung Jadi Aplikasi Web / PWA)
1. Buat repository baru di GitHub (misalnya `induscad-3d`).
2. Ekstrak file zip ini dan push ke branch `main`:
   ```bash
   git init
   git add .
   git commit -m "Initial commit IndusCAD 3D"
   git branch -M main
   git remote add origin https://github.com/USERNAME/induscad-3d.git
   git push -u origin main
   ```
3. Buka **Settings → Pages → Build and deployment → Source: GitHub Actions**.
4. Setelah workflow selesai, buka URL GitHub Pages Anda lalu klik tombol **Install App** di address bar Chrome/Edge untuk memasangnya sebagai aplikasi mandiri (PWA).

## Cara Build Menjadi Aplikasi Desktop (.exe / .dmg / .AppImage)
```bash
npm install
npm run desktop      # Jalankan langsung sebagai aplikasi desktop
npm run build:win    # Build installer Windows (.exe)
```
