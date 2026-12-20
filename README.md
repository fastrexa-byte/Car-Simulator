# Indonesian Car Modification Simulator V2.0

## Model awal
- Toyota Avanza — MPV
- Toyota Innova Zenix — Large MPV
- Honda Brio — Hatchback
- Honda Civic — Sport Sedan
- Mitsubishi Xpander — Crossover MPV

Versi ini menggunakan geometri Three.js parametrik yang membedakan proporsi dan siluet tiap tipe mobil, serta opsi komponen visual yang dapat diganti.

## Fitur
- Rotasi 3D dan zoom
- Warna bodi dan kaca
- Model/warna velg dan warna kaliper
- Headlamp, grill, spoiler, fender
- Tulisan custom pada kaca depan dan bodi samping
- Simpan build di browser
- Export PNG

## Deploy GitHub Pages
Upload `index.html` dan `README.md` ke root repository. Di Settings > Pages pilih Deploy from a branch, branch `main`, folder `/(root)`, lalu Save.

Three.js dimuat dari CDN jsDelivr sehingga perlu koneksi internet.

## Batasan
Model adalah bentuk 3D parametrik buatan untuk prototipe, bukan replika CAD/OEM presisi tiap varian. Untuk detail realistis tingkat game komersial, tahap berikutnya membutuhkan aset kendaraan GLB/GLTF berlisensi dan komponen aftermarket yang dibuat/di-fit secara khusus.
