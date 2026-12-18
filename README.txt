ANDIKA BOX CUSTOME — WEBSITE TOKO ONLINE

CARA MENJALANKAN
1. Ekstrak ZIP.
2. Buka index.html di browser untuk melihat website.

PENTING SEBELUM DIPUBLIKASIKAN
1. Buka website, klik Admin.
2. Password awal: admin123 (segera ganti di panel admin).
3. Masukkan nomor WhatsApp admin dengan format 62..., contoh 6281234567890.
4. Isi instruksi pembayaran: nama bank, nomor rekening, nama pemilik, atau cara pembayaran QRIS.
5. Tambah/edit/hapus produk. Tambahkan URL gambar produk bila ada.

PUBLIKASI GRATIS DENGAN GITHUB PAGES
1. Buat akun di https://github.com jika belum punya.
2. Buat repository baru, misalnya andika-box-custome.
3. Pilih Public, lalu Create repository.
4. Upload file index.html (dan README.txt bila mau) ke repository.
5. Buka Settings > Pages.
6. Pada Build and deployment, pilih Deploy from a branch.
7. Branch: main, folder: /(root), lalu Save.
8. Tunggu beberapa menit. Alamat website akan muncul di halaman Pages, biasanya:
   https://USERNAME.github.io/andika-box-custome/

BATASAN VERSI GRATIS TANPA SERVER/DATABASE
- Produk, keranjang, dan pengaturan admin disimpan di localStorage browser/perangkat yang digunakan admin.
- Perubahan produk oleh admin tidak otomatis tampil di perangkat pengunjung lain. Untuk katalog bersama lintas perangkat dibutuhkan database/backend online (bisa memakai layanan gratis seperti Firebase/Supabase dengan konfigurasi tambahan).
- Checkout mengirim detail pesanan ke WhatsApp. Pembayaran transfer/QRIS adalah konfirmasi manual; website ini tidak memproses atau memverifikasi pembayaran otomatis.
- Jangan memasukkan data rahasia pelanggan ke perangkat publik.
- Nomor WhatsApp dan rekening belum diisi karena perlu data milik pemilik toko.
