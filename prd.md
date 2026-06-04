# Product Requirements Document (PRD) - KasirCafe

## 1. Ringkasan Proyek
**Nama Proyek:** KasirCafe
**Platform:** Windows Desktop (VB.NET, Windows Forms)
**Database:** MySQL
**Tujuan:** Membangun sistem Point of Sale (POS) khusus untuk kedai kopi (coffee shop) dengan antarmuka yang interaktif, modern (terinspirasi dari Accurate POS), dan mendukung kustomisasi pesanan (seperti pemilihan add-on ala McDonald's kiosk).

## 2. Aktor / Peran Pengguna (Roles)
Sistem memiliki 2 jenis hak akses utama:
1. **Owner (Pemilik):** Memiliki hak akses penuh ke seluruh sistem, termasuk manajemen menu, laporan penjualan, dan manajemen pengguna (kasir).
2. **Kasir:** Memiliki akses terbatas, fokus pada operasional harian yaitu melayani pesanan, mengelola keranjang belanja, dan memproses pembayaran.

## 3. Fitur Utama
### 3.1. Modul Autentikasi (Login)
* Form login untuk memasukkan Username dan Password.
* Sistem mendeteksi role pengguna setelah login berhasil dan mengarahkan ke dashboard yang sesuai (Dashboard Owner atau Layar Transaksi Kasir).

### 3.2. Modul Kasir (Point of Sale) - *UI Interaktif 3 Panel*
* **Desain Tata Letak (Layout):** Layar kasir dibagi menjadi 3 kolom/panel utama agar mulus tanpa gangguan pop-up:
  * **Panel Kiri (Filter & Kategori):** Menampilkan daftar kategori (Kopi, Non-Kopi, Makanan) dan filter pencarian.
  * **Panel Tengah (Grid Menu):** Menampilkan item menu berdasarkan kategori yang dipilih dalam bentuk *grid/card* (berisi gambar, nama, dan harga).
  * **Panel Kanan (Dinamis: Detail Produk / Keranjang):** Panel ini akan berubah fungsi sesuai konteks. Jika tidak ada menu yang diklik, menampilkan "Keranjang Belanja (Cart)". Jika sebuah menu diklik, panel ini berubah menjadi "Panel Kustomisasi (Add-on)".
* **Fitur Kustomisasi Menu (Add-on):** Saat kasir memilih suatu menu (misal: Ice Cafe Latte), Panel Kanan akan menampilkan:
  * Gambar besar dari produk, nama, dan harga.
  * Pilihan add-on bergaya *button/icon* (misal: Ukuran, Gula, Es, Extra Shot).
  * Pengatur jumlah (Quantity: + / -).
  * Total Harga yang terakumulasi secara real-time.
  * Tombol "Tambahkan ke Pesanan (Add to Order)".
* **Keranjang Belanja (Cart):** Setelah produk ditambahkan dari Panel Kustomisasi, Panel Kanan akan kembali menampilkan daftar pesanan (rincian item, detail add-on yang dipilih, kuantitas, subtotal, pajak, diskon, total akhir).

### 3.3. Modul Pembayaran (Checkout)
* Pilihan metode pembayaran: Tunai (Cash), Kartu Debit/Kredit, dan QRIS/e-Wallet.
* Kalkulator kembalian otomatis untuk pembayaran tunai.
* Cetak struk (Receipt) ke printer thermal (format teks/struk kasir).

### 3.4. Modul Manajemen (Khusus Owner)
* **Kelola Menu & Add-on:** Tambah, edit, hapus menu, mengatur harga dasar, dan mengatur harga/opsi untuk setiap add-on.
* **Laporan Penjualan:** Melihat rekapitulasi penjualan harian.
* **Manajemen Pengguna:** Menambah atau menghapus akun staf (kasir).

## 4. Alur Kerja (User Flow) & Logika
### 4.1. Alur Transaksi Kasir (Core Flow)
1. **Pilih Kategori (Panel Kiri):** Kasir menekan kategori "Coffee".
2. **Pilih Produk (Panel Tengah):** Kasir menekan item "Cappuccino".
3. **Logika Add-on (Panel Kanan):** 
   * Panel Kanan secara otomatis berubah dari mode "Keranjang" menjadi mode "Detail Produk".
   * Sistem memuat opsi kustomisasi (add-on) untuk "Cappuccino" dari database.
   * Kasir memilih add-on dengan menekan tombol/ikon (misal: Ukuran Large, Extra Shot, Less Sugar).
   * Harga otomatis diakumulasi secara real-time berdasarkan *Quantity* dan Add-on yang dipilih.
   * Kasir menekan tombol besar "Tambahkan ke Pesanan".
4. **Masuk Keranjang (Panel Kanan):** Item beserta deskripsi add-on masuk ke dalam daftar keranjang belanja, dan Panel Kanan kembali ke mode "Keranjang".
5. **Checkout:** Kasir menekan tombol "Bayar / Order Now".
6. **Pembayaran:** Muncul jendela pembayaran, pilih metode pembayaran, masukkan nominal uang yang diterima (jika tunai), lalu konfirmasi.
7. **Selesai:** Sistem menyimpan data pesanan secara utuh ke database (Tabel Transaksi & Detail Transaksi), kemudian mencetak struk. Keranjang dibersihkan untuk pesanan berikutnya.

## 5. Struktur Database (Rancangan Awal)
Agar logika *Add-on* berjalan lancar, database dirancang secara relasional:
* **`users`**: `id`, `username`, `password`, `role` (owner/kasir).
* **`categories`**: `id`, `name`.
* **`products`**: `id`, `category_id`, `name`, `base_price`, `image_path` (opsional untuk gambar UI).
* **`addon_categories`**: `id`, `name` (misal: "Ukuran", "Gula", "Topping").
* **`addons`**: `id`, `addon_category_id`, `name`, `additional_price`.
* **`product_addon_mapping`**: `product_id`, `addon_category_id` (Menentukan produk mana yang punya add-on apa, misal: Kopi punya opsi Gula, Makanan tidak).
* **`transactions`**: `id`, `user_id`, `total_amount`, `payment_method`, `created_at`.
* **`transaction_details`**: `id`, `transaction_id`, `product_id`, `quantity`, `subtotal`.
* **`transaction_addons`**: `id`, `transaction_detail_id`, `addon_id`, `price` (Mencatat add-on apa saja yang dipilih pada item tersebut).

## 6. Spesifikasi Teknis UI (Visual Studio 2010 - WinForms)
* **Skema Warna (Color Palette):**
  * **Warna Primer:** Putih (`#FFFFFF`) - Digunakan sebagai warna dominan latar belakang (background) panel, area grid menu, dan area konten utama untuk memberikan kesan bersih dan modern.
  * **Warna Sekunder:** Kuning/Emas (`#FFC72B`) - Digunakan sebagai aksen utama untuk elemen yang membutuhkan perhatian, seperti: tombol "Order Now / Bayar", ikon keranjang, state tombol saat aktif/terpilih (misal saat memilih kategori atau add-on), dan border highlight.
  * **Teks:** Hitam / Abu-abu Gelap (untuk kontras yang baik di atas background putih).
* Gunakan **TableLayoutPanel** atau **SplitContainer** untuk membagi Form utama menjadi 3 area secara responsif (Kiri, Tengah, Kanan).
* Gunakan kontrol **FlowLayoutPanel** untuk Panel Kiri (menampilkan tombol kategori/filter) dan Panel Tengah (merender produk dalam bentuk kotak/kartu dinamis dari database).
* Gunakan **Panel / UserControl Dinamis** pada Panel Kanan. Saat mode keranjang, muat `UserControl` Keranjang (menggunakan DataGridView). Saat item diklik, *Hide* keranjang dan *Show* `UserControl` Kustomisasi Menu (menampilkan PictureBox besar, RadioButton/Checkbox bergaya tombol untuk add-on, dan label Total Harga).
