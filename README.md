# Indonesian Car Modification Simulator

Prototipe web 3D untuk simulasi modifikasi tampilan mobil.

## Menjalankan lokal
- Buka folder ini dengan VS Code.
- Jalankan `index.html` melalui ekstensi Live Server, atau unggah ke GitHub Pages.
- Koneksi internet diperlukan untuk memuat Three.js dari jsDelivr.

## Deploy ke GitHub Pages
1. Buat repository baru di GitHub.
2. Upload `index.html` dan `README.md` ke root repository.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/ (root)`, lalu Save.
6. Tunggu proses deployment. URL situs akan tampil di halaman Pages.

## Fitur prototipe
- Pilihan merek: Toyota, Honda, Mitsubishi, Hyundai, Kia, Mazda.
- Pilihan model dari katalog awal.
- Rotasi 3D dengan drag dan zoom dengan scroll.
- Pilihan warna bodi dan kaca.
- Velg, warna velg, kaliper, spoiler, fender, grill, dan headlamp.
- Tulisan custom kaca depan dan panel samping.
- Simpan konfigurasi di localStorage browser.
- Export PNG dari tampilan 3D saat ini.

## Catatan
Model kendaraan pada versi ini adalah bentuk 3D generik yang parameternya menyesuaikan kategori model. Belum merupakan replika 3D akurat setiap varian mobil. Aset model 3D spesifik dan komponen aftermarket detail dapat ditambahkan pada pengembangan berikutnya.
