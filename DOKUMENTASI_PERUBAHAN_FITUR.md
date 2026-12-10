# Catatan Perubahan Fitur POS Minimart

Dokumen ini menjelaskan perubahan antara arsip setelah perubahan (`pos_minimart(1).zip`) dan arsip sebelum perubahan (`pos_minimart(2).zip`).

## 1. Navigasi Sidebar

**File:** `sidebar.php`, `assets/css/style.css`

Penentuan menu aktif berkaitan dengan class `active` pada tautan navigasi. CSS `.nav-link.active` memberikan gaya khusus pada tautan tersebut. Karena itu, warna biru hanya dimaksudkan untuk menunjukkan halaman yang sedang dipilih. Menu lain tetap memakai gaya normal. Jika Dashboard terus berwarna biru pada semua halaman, penyebab yang perlu diperiksa adalah class `active` yang ditetapkan secara tetap atau logika penentuan halaman aktif yang tidak sesuai.

## 2. Dashboard

**File:** `dashboard.php`, `assets/css/style.css`

Kartu statistik diberi perilaku tautan sehingga dapat membawa pengguna ke halaman yang berhubungan dengan informasi kartu. CSS menambahkan gaya hover, perubahan border/latar, dan pengaturan grid untuk bagian aktivitas terbaru.

## 3. Tampilan Tabel dan Tombol Aksi

**File:** `barang.php`, `customer.php`, `kategori.php`, `vendor.php`, `users.php`, `stok.php`, `laporan_penjualan.php`

Beberapa tabel dibungkus dengan `.table-responsive`, dan sebagian menggunakan `.table-compact`, `.text-nowrap`, atau `.action-buttons`. Tujuannya mengurangi tampilan tabel yang berantakan, menjaga kolom penting tetap terbaca, serta merapikan posisi tombol aksi.

## 4. Pembelian dan Penjualan

**File:** `pembelian.php`, `penjualan.php`

Tampilan halaman POS dan area keranjang disesuaikan. Pada halaman pembelian terdapat penyesuaian tampilan form/daftar dan pengambilan informasi detail pembelian menggunakan AJAX.

## 5. Tampilan Mobile

**File:** `assets/css/style.css`, `sidebar.php`

Ditambahkan gaya tombol menu mobile, overlay sidebar, status sidebar terbuka, serta aturan media query. Perubahan ini membantu navigasi pada layar berukuran kecil.

## 6. Pemanggilan CSS

**File:** `barang.php`, `customer.php`, `dashboard.php`, `kategori.php`, `laporan_penjualan.php`, `login.php`, `pembelian.php`, `penjualan.php`, `sidebar.php`, `stok.php`, `unauthorized.php`, `users.php`, `vendor.php`

Pemanggilan stylesheet menggunakan parameter `?v=` yang nilainya diambil dari `filemtime()`. Tujuannya mengurangi masalah cache browser setelah file CSS diperbarui.

## Daftar File yang Berubah

- `assets/css/style.css`
- `barang.php`
- `customer.php`
- `dashboard.php`
- `kategori.php`
- `laporan_penjualan.php`
- `login.php`
- `pembelian.php`
- `penjualan.php`
- `sidebar.php`
- `stok.php`
- `unauthorized.php`
- `users.php`
- `vendor.php`

Catatan: dokumen ini merupakan penjelasan perubahan kode/tampilan, bukan laporan hasil pengujian.
