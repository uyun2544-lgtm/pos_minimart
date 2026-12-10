# POS Minimart

Aplikasi Point of Sale (POS) Minimart berbasis PHP Native dan MySQL/MariaDB. Repository ini menggunakan source code versi setelah perubahan yang diberikan. Source code aplikasi dipertahankan apa adanya; dokumentasi ini menjelaskan perubahan tampilan dan antarmuka yang terlihat dari perbandingan dengan arsip versi sebelumnya.

## Tentang Perubahan

Perubahan berfokus pada peningkatan tampilan, navigasi, responsivitas halaman, dan kemudahan penggunaan. Perubahan ini tidak dimaksudkan sebagai klaim bahwa seluruh bug logika atau keamanan aplikasi telah diperbaiki.

## Ringkasan Perubahan

| File | Keterangan perubahan |
|---|---|
| `assets/css/style.css` | Penyesuaian gaya tombol dan navigasi; penambahan gaya menu mobile, overlay sidebar, kartu dashboard, grid aktivitas, tabel responsif/compact, tombol aksi, dan form filter. |
| `sidebar.php` | Penentuan menu aktif berdasarkan halaman yang sedang dibuka serta dukungan tombol/overlay navigasi pada tampilan mobile. |
| `dashboard.php` | Kartu statistik dibuat dapat diarahkan ke halaman terkait dan bagian aktivitas disusun agar lebih responsif. |
| `barang.php` | Tabel barang dibungkus area responsif, menggunakan tampilan tabel lebih ringkas, dan beberapa kolom diberi pengaturan agar isi tidak mudah terpotong. |
| `customer.php` | Penyesuaian tampilan tabel pelanggan dan area tombol aksi agar lebih rapi pada lebar layar berbeda. |
| `kategori.php` | Penyesuaian struktur tabel dan area aksi agar lebih konsisten. |
| `vendor.php` | Tabel vendor dibuat lebih mudah ditampilkan pada layar sempit dan tombol aksi dirapikan. |
| `users.php` | Tabel pengguna dan tombol aksi dirapikan; lapisan modal dinaikkan agar tampil di atas elemen lain. |
| `stok.php` | Penyesuaian tampilan filter dan tabel stok agar lebih responsif. |
| `pembelian.php` | Penyesuaian tampilan data/form pembelian dan penambahan pengambilan detail pembelian melalui AJAX. |
| `penjualan.php` | Penyesuaian tata letak halaman POS dan tampilan pemilihan produk/keranjang. |
| `laporan_penjualan.php` | Penyesuaian tampilan filter dan tabel laporan. |
| `login.php` | URL stylesheet diberi parameter versi berdasarkan waktu perubahan file agar browser mengambil CSS terbaru. |
| `unauthorized.php` | URL stylesheet diberi parameter versi berdasarkan waktu perubahan file. |

## Penjelasan Warna Menu Aktif

Warna biru pada sidebar digunakan sebagai penanda menu yang sedang dibuka, bukan sebagai warna permanen semua menu. File `sidebar.php` menentukan halaman aktif, sedangkan `assets/css/style.css` mengatur tampilan visual class `.nav-link.active`. Dengan pemisahan ini, menu yang sedang dipilih dapat dibedakan dari menu lainnya. Jika menu Dashboard selalu biru saat halaman lain dibuka, penentuan class aktif pada sidebar perlu diperiksa agar tidak menetapkan class `active` secara tetap pada Dashboard.

## Penjelasan Dashboard

Kartu informasi pada Dashboard dibuat sebagai tautan menuju halaman yang berkaitan. Tujuannya agar pengguna dapat berpindah dari ringkasan informasi ke halaman detail dengan lebih cepat. Efek hover dan gaya kartu diatur melalui CSS.

## Penjelasan Tampilan Responsif

Kelas seperti `.table-responsive`, `.table-compact`, `.text-nowrap`, `.action-buttons`, dan `.filter-form` digunakan untuk membantu menjaga keterbacaan tabel, merapikan tombol, dan mengatur form filter. Pada layar kecil, sidebar dapat menggunakan tombol menu dan overlay sehingga area konten lebih leluasa.

## Teknologi

- PHP Native
- PDO
- MySQL/MariaDB
- HTML, CSS, dan JavaScript
- AJAX pada bagian detail pembelian

## Struktur Project

```text
pos_minimart/
├── assets/css/
├── config/
├── database/
├── models/
├── tutorial/
├── tests/ (jika tersedia pada source project)
├── dashboard.php
├── barang.php
├── customer.php
├── kategori.php
├── vendor.php
├── users.php
├── stok.php
├── pembelian.php
├── penjualan.php
├── laporan_penjualan.php
├── login.php
├── sidebar.php
└── README.md
```

## Catatan

Dokumentasi ini menjelaskan perbedaan source code sebelum dan sesudah perubahan berdasarkan dua file ZIP yang diberikan. Tidak ada hasil pengujian PASS/FAIL yang diklaim dalam README ini. Source code aplikasi tidak diubah saat penyusunan dokumentasi.
