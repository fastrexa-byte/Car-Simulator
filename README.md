# Indonesian Car Modification Simulator V3.0

## Acuan generasi kendaraan
- Toyota Avanza: 2022–sekarang
- Toyota Innova Zenix: 2023–sekarang
- Honda Brio: 2018–sekarang
- Honda Civic: 2022–sekarang
- Mitsubishi Xpander: 2022–sekarang

## V3.0
- Profil bodi berbeda per kategori dan model acuan.
- Komponen roda modular: pilihan desain velg, warna velg, profil ban, dan warna kaliper.
- Opsi headlamp, grille, spoiler, fender, dan spion.
- Warna cat, kaca, tulisan custom, simpan build, dan export PNG.
- Kamera rotasi dan zoom untuk garage mode.

## Deploy
Ganti `index.html` dan `README.md` pada root repository GitHub Pages yang sudah ada. Commit perubahan. URL website tetap sama.

Three.js diambil dari CDN jsDelivr; koneksi internet dibutuhkan.

## Batasan teknis yang transparan
V3.0 ini merupakan peningkatan geometri prosedural, bukan model OEM/CAD presisi. Siluet dan detail dibuat berbeda menurut kelas/model, tetapi tidak boleh dianggap sebagai replika akurat setiap panel kendaraan. Untuk target visual setara game komersial, perlu integrasi aset GLB/GLTF khusus yang legal/berlisensi, lalu pemetaan titik pemasangan komponen aftermarket per kendaraan. GLTFLoader akan ditambahkan bersama konfigurasi import map ketika integrasi aset GLB/GLTF dimulai. Tidak ada aset kendaraan eksternal yang dibundel dalam ZIP ini.
