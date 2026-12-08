# Rancang Rumah Impian

Aplikasi untuk merancang rumah: denah 2D, tampilan 3D, mezanin, katalog perabot, ukuran tanah, ringkasan untuk tukang, serta unduh PNG/PDF. Bisa dipasang di HP seperti aplikasi biasa (PWA).

## Isi folder

| File | Fungsi |
|---|---|
| `index.html` | Aplikasinya (semua tampilan & fitur) |
| `manifest.webmanifest` | Nama, ikon dan warna saat dipasang di HP |
| `sw.js` | Supaya aplikasi bisa dibuka cepat dan tetap jalan saat offline |
| `icons/` | Ikon aplikasi |
| `.nojekyll` | Supaya GitHub Pages menyajikan file apa adanya |

## Cara memasang ke GitHub Pages (pakai GitHub Desktop)

1. Buka **GitHub Desktop**, masuk dengan akun GitHub.
2. Pilih **File → New repository…**. Isi Name: `rancang-rumah`, pilih lokasi folder, lalu **Create repository**.
3. Buka folder repository itu (**Repository → Show in Explorer / Show in Finder**), lalu salin **semua isi** folder ini ke sana (termasuk folder `icons` dan file `.nojekyll`).
4. Kembali ke GitHub Desktop. Di kolom **Summary** tulis misalnya `Versi pertama`, lalu klik **Commit to main**.
5. Klik **Publish repository**. **Hilangkan centang "Keep this code private"** (GitHub Pages gratis untuk repository publik), lalu **Publish repository**.
6. Di GitHub Desktop pilih **Repository → View on GitHub**. Di halaman web: **Settings → Pages**. Pada *Build and deployment*, pilih **Source: Deploy from a branch**, **Branch: main**, folder **/(root)**, lalu **Save**.
7. Tunggu 1–3 menit. Alamat aplikasimu: `https://NAMA-AKUN-GITHUB.github.io/rancang-rumah/`

## Memasang di HP

- **Android (Chrome):** buka alamat di atas → tombol **Pasang** di pojok kanan atas aplikasi, atau menu **⋮ → Instal aplikasi / Tambahkan ke layar utama**.
- **iPhone/iPad (Safari):** buka alamat di atas → tombol **Bagikan** → **Tambahkan ke Layar Utama**.
- **Laptop (Chrome/Edge):** ikon pasang di ujung kolom alamat.

## Cara memperbarui aplikasi

1. Ganti file `index.html` (atau file lain) di folder repository dengan versi baru.
2. (Disarankan) buka `sw.js`, ubah `const VERSI = 'v1';` menjadi `'v2'`, `'v3'`, dan seterusnya.
3. Di GitHub Desktop: tulis Summary (mis. `Tambah fitur X`) → **Commit to main** → **Push origin**.
4. Setelah 1–3 menit, buka aplikasinya saat ada internet. Jika muncul pesan "Versi baru tersedia", tutup lalu buka lagi aplikasinya.

## Tentang penyimpanan data

- Rancanganmu tersimpan otomatis **di perangkat yang sedang dipakai** (penyimpanan browser). Data di HP dan di laptop terpisah.
- Untuk memindahkan rancangan antar perangkat: buka **Ringkasan → Simpan file proyek (.json)**, kirim file itu ke perangkat lain (WhatsApp, Google Drive, email), lalu di sana pilih **Ringkasan → Buka file proyek**.
- Simpan file .json secara berkala sebagai cadangan, karena membersihkan data browser akan menghapus rancangan yang tersimpan di perangkat.
- Memperbarui aplikasi lewat GitHub **tidak** menghapus rancangan yang sudah tersimpan.
