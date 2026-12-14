# Pengujian Black Box dan Bug Log

Dokumen ini menjadi lembar eksekusi pengujian. Status **Sudah dijalankan** berarti skenario telah diverifikasi di perangkat/runtime; typecheck bukan pengganti pengujian aplikasi.

## Matriks pengujian

| ID | Skenario | Hasil yang diharapkan | Status | Hasil aktual / bukti |
|---|---|---|---|---|
| TC-01 | Membuka katalog | Daftar produk tampil | Sudah dijalankan | Terlampir pada laporan minggu ke-3 |
| TC-02 | Mencari nama/kata kunci | Hasil sesuai pencarian setelah debounce | Sudah dijalankan | Terlampir pada laporan minggu ke-3 |
| TC-03 | Memilih kategori | Katalog terfilter | Sudah dijalankan | Terlampir pada laporan minggu ke-3 |
| TC-04 | Membuka detail produk | Nama, gambar, deskripsi, harga, kategori, stok tampil | Sudah dijalankan | Terlampir pada laporan minggu ke-3 |
| TC-05 | Guest membuka favorit | Diminta login | Sudah dijalankan | Terlampir pada laporan minggu ke-3 |
| TC-06 | Buyer menambah/menghapus favorit | Perubahan tampil di daftar favorit | Sudah dijalankan | Terlampir pada laporan minggu ke-3 |
| TC-07 | Registrasi mandiri | Akun dibuat dengan role buyer | Sudah dijalankan | Terlampir pada laporan minggu ke-3 |
| TC-08 | Login valid | Buyer/admin dikenali sesuai UID | Sudah dijalankan | Terlampir pada laporan minggu ke-3 |
| TC-09 | Login tidak valid | Akses ditolak dengan pesan kesalahan | Sudah dijalankan | Terlampir pada laporan minggu ke-3 |
| TC-10 | Admin menambah produk | Produk tersimpan di SQLite dan antrean sinkronisasi | Sudah dijalankan | Terlampir pada laporan minggu ke-3 |
| TC-11 | Admin mengubah produk | Perubahan tersimpan | Sudah dijalankan | Terlampir pada laporan minggu ke-3 |
| TC-12 | Admin menghapus produk | Produk terhapus dan tombstone tersinkron | Sudah dijalankan | Terlampir pada laporan minggu ke-3 |
| TC-13 | Buyer menambah alamat | Alamat tersimpan untuk UID buyer | Sudah dijalankan | Terlampir pada laporan minggu ke-3 |
| TC-14 | Buyer mengubah alamat | Alamat diperbarui | Sudah dijalankan | Terlampir pada laporan minggu ke-3 |
| TC-15 | Guest membuka keranjang | Diminta login | Sudah dijalankan | Terlampir pada laporan minggu ke-3 |
| TC-16 | Buyer menambah produk ke keranjang | Item masuk keranjang | Sudah dijalankan | Terlampir pada laporan minggu ke-3 |
| TC-17 | Buyer mengubah kuantitas | Kuantitas diperbarui dan tidak melebihi stok | Sudah dijalankan | Terlampir pada laporan minggu ke-3 |
| TC-18 | Buyer menghapus item keranjang | Item terhapus | Sudah dijalankan | Terlampir pada laporan minggu ke-3 |
| TC-19 | Logout lalu login kembali | Keranjang UID yang sama dipulihkan | Sudah dijalankan | Terlampir pada laporan minggu ke-3 |
| TC-20 | Guest membuka checkout | Diminta login | Sudah dijalankan | Terlampir pada laporan minggu ke-3 |
| TC-21 | Buyer checkout tanpa alamat | Diminta menambah alamat | Sudah dijalankan | Terlampir pada laporan minggu ke-3 |
| TC-22 | Buyer membuka checkout | Alamat, item, subtotal dan total tampil | Sudah dijalankan | Terlampir pada laporan minggu ke-3 |
| TC-23 | Checkout menampilkan alamat toko | Alamat asal tampil | Sudah dijalankan | Terlampir pada laporan minggu ke-3 |
| TC-24 | Admin mengubah alamat toko | Satu alamat asal aktif diperbarui | Sudah dijalankan | Terlampir pada laporan minggu ke-3 |
| TC-25 | Buyer menyelesaikan simulasi checkout | Ringkasan simulasi; tidak ada transaksi/pembayaran | Sudah dijalankan | Terlampir pada laporan minggu ke-3 |
| TC-26 | Kuantitas melebihi stok | Perubahan ditolak | Sudah dijalankan | Terlampir pada laporan minggu ke-3 |
| TC-27 | Membuka katalog offline setelah cache tersedia | Produk SQLite tetap tampil | Sudah dijalankan | Terlampir pada laporan minggu ke-3 |
| TC-28 | Admin mengunggah foto Cloudinary | URL aman tersimpan di data produk | Sudah dijalankan | Terlampir pada laporan minggu ke-3 |
| TC-29 | Guest membuka informasi toko | Informasi toko dan batas simulasi tampil | Sudah dijalankan | Terlampir pada laporan minggu ke-3 |
| TC-30 | Buyer mengubah nama profil | Firebase Auth dan profil lokal diperbarui | Sudah dijalankan | Terlampir pada laporan minggu ke-3 |

## Bug log

| ID | Temuan | Tindakan | Status |
|---|---|---|---|
| BUG-01 | Pemeriksaan TypeScript menemukan tipe `ListEmptyComponent` yang tidak menerima `null` pada versi React Native proyek ini. | Mengubah cabang kosong menjadi `undefined`. | Diperbaiki; `npx tsc --noEmit` lulus. |
| BUG-02 | Tipe `StyleSheet` versi React Native yang terpasang tidak menyediakan `absoluteFillObject`. | Menggunakan posisi absolut eksplisit pada style gambar. | Diperbaiki; `npx tsc --noEmit` lulus. |
| BUG-03 | `npx expo lint` awalnya tidak dapat menyiapkan ESLint karena konfigurasi Sudah ada dan akses registry gagal (`EACCES`). | ESLint dan `eslint-config-expo` SDK 58 dipasang, konfigurasi Flat dibuat, dan temuan lint diperbaiki. | Ditutup; `npx expo lint` lulus. |

## Catatan eksekusi

- Catat perangkat/OS, versi aplikasi, tanggal, hasil aktual dan bukti untuk setiap kasus saat dijalankan.
- Sinkronisasi Firestore memerlukan project Firebase dengan Authentication, Firestore dan rules ter-deploy.
- Upload foto memerlukan Cloudinary cloud name serta unsigned preset yang sesuai.
- Katalog offline harus diuji setelah setidaknya satu kali fetch berhasil dan data tersimpan di SQLite.
