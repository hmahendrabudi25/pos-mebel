# 📖 Panduan Penggunaan Sistem POS Sumber Rejeki 26 Meubel

## 🚀 Cara Menjalankan Program

### Metode 1: Buka Langsung di Browser
1. Buka file `index.html` dengan browser (Chrome, Firefox, Edge, dll)
2. Klik kanan pada file `index.html` → **Open With** → Pilih browser favorit Anda
3. Atau drag & drop file `index.html` ke jendela browser

### Metode 2: Menggunakan Live Server (Recommended)
Jika Anda menggunakan VS Code:
1. Install extension **Live Server**
2. Klik kanan pada `index.html` → **Open with Live Server**
3. Program akan otomatis terbuka di browser

---

## 🔐 Login ke Sistem

### Akun Default
Setelah setup database Supabase, Anda perlu membuat akun user terlebih dahulu:

**Cara Membuat User:**
1. Buka dashboard Supabase Anda
2. Pergi ke **Authentication** → **Users**
3. Klik **Add User** → **Create new user**
4. Masukkan email dan password
5. Setelah user dibuat, pergi ke **Table Editor** → **profiles**
6. Edit role user menjadi:
   - `admin` - Akses penuh (kasir + kelola stok)
   - `staff` - Hanya kasir
   - `owner` - Akses penuh + laporan

**Login:**
- Masukkan **Email** dan **Password** yang sudah dibuat
- Klik tombol **Login**

---

## 📱 Fitur-Fitur Utama

### 1. 🛒 Kasir (POS)
**Fungsi:** Melakukan transaksi penjualan

**Cara Menggunakan:**
1. **Pilih Produk:**
   - Lihat daftar produk yang tersedia
   - Gunakan kotak pencarian untuk mencari barang
   - Klik tombol **Tambah** pada produk yang ingin dijual

2. **Kelola Keranjang:**
   - Produk yang dipilih akan masuk ke keranjang (panel kanan)
   - Klik tombol **+** untuk menambah jumlah
   - Klik tombol **-** untuk mengurangi jumlah
   - Klik ikon **🗑️ (tempat sampah)** untuk menghapus item

3. **Proses Transaksi:**
   - Isi nama pelanggan (opsional)
   - Cek total pembayaran
   - Klik **Proses Transaksi**
   - Nota akan muncul otomatis

4. **Cetak Nota:**
   - Setelah transaksi selesai, nota akan muncul
   - Klik **Cetak** untuk mencetak nota
   - Klik **Tutup** untuk kembali ke kasir

---

### 2. 📦 Data Stok
**Fungsi:** Mengelola data barang (hanya untuk Admin/Owner)

**Menambah Barang Baru:**
1. Klik tombol **Tambah Barang Baru**
2. Isi form:
   - **Nama Barang:** Contoh: "Kursi Kayu Jati"
   - **Jumlah Stok:** Contoh: 50
   - **Harga Satuan:** Contoh: 500000
   - **Foto Barang:** Upload gambar (opsional)
3. Klik **Simpan**

**Mengedit Barang:**
1. Klik tombol **Edit** pada barang yang ingin diubah
2. Ubah data yang diperlukan
3. Klik **Simpan**

**Menghapus Barang:**
1. Klik tombol **Hapus** pada barang yang ingin dihapus
2. Konfirmasi penghapusan
3. Barang akan terhapus dari database

---

### 3. 📊 Riwayat Penjualan
**Fungsi:** Melihat histori transaksi yang sudah dilakukan

**Cara Menggunakan:**
1. Klik menu **Riwayat Penjualan** di sidebar
2. Lihat daftar transaksi dengan informasi:
   - ID Nota
   - Tanggal & Waktu
   - Nama Pelanggan
   - Total Pembayaran
3. Klik **Lihat Nota** untuk melihat detail transaksi
4. Anda bisa mencetak ulang nota dari sini

---

## 🔧 Setup Database Supabase

### Langkah 1: Buat Proyek Supabase
1. Buka [https://supabase.com](https://supabase.com)
2. Daftar/Login
3. Klik **New Project**
4. Isi nama proyek dan password database
5. Tunggu hingga proyek selesai dibuat

### Langkah 2: Jalankan SQL Script
1. Buka **SQL Editor** di dashboard Supabase
2. Copy script SQL yang ada di dalam file `index.html` (bagian komentar)
3. Paste dan jalankan script tersebut
4. Script akan membuat tabel: `products`, `sales`, `profiles`

### Langkah 3: Setup Storage untuk Gambar
1. Buka menu **Storage**
2. Klik **Create a new bucket**
3. Nama bucket: `product-images`
4. Centang **Public bucket**
5. Klik **Create bucket**

### Langkah 4: Konfigurasi di File HTML
1. Buka file `index.html`
2. Cari bagian **KONFIGURASI SUPABASE** (sekitar baris 500-an)
3. Ganti dengan kredensial Anda:
   ```javascript
   const SUPABASE_URL = 'https://xxxxx.supabase.co'; // URL proyek Anda
   const SUPABASE_ANON_KEY = 'eyJhbGc...'; // Anon key Anda
   ```
4. Cara mendapatkan URL dan Key:
   - Buka **Settings** → **API**
   - Copy **Project URL** dan **anon public key**

---

## 👥 Perbedaan Role User

| Fitur | Staff | Admin | Owner |
|-------|-------|-------|-------|
| Kasir (POS) | ✅ | ✅ | ✅ |
| Data Stok | ❌ | ✅ | ✅ |
| Riwayat Penjualan | ✅ | ✅ | ✅ |
| Tambah/Edit/Hapus Barang | ❌ | ✅ | ✅ |

---

## 💡 Tips Penggunaan

### Untuk Kasir:
- Gunakan fitur **pencarian** untuk menemukan barang dengan cepat
- Pastikan stok tersedia sebelum menambahkan ke keranjang
- Isi nama pelanggan untuk memudahkan tracking

### Untuk Admin:
- Update stok secara berkala
- Upload foto produk untuk memudahkan identifikasi
- Cek riwayat penjualan untuk monitoring

### Troubleshooting:
- **Tidak bisa login?** 
  - Pastikan user sudah dibuat di Supabase Authentication
  - Cek email dan password
  
- **Gambar tidak muncul?**
  - Pastikan bucket `product-images` sudah dibuat
  - Pastikan bucket bersifat public
  
- **Error saat transaksi?**
  - Cek koneksi internet
  - Pastikan konfigurasi Supabase sudah benar

---

## 📞 Bantuan Lebih Lanjut

Jika mengalami kendala:
1. Cek console browser (F12) untuk melihat error
2. Pastikan semua konfigurasi Supabase sudah benar
3. Pastikan SQL script sudah dijalankan dengan sukses

---

## 🎯 Fitur Utama:
✅ Sistem kasir real-time  
✅ Manajemen stok barang  
✅ Upload foto produk  
✅ Riwayat penjualan lengkap  
✅ Cetak nota transaksi  
✅ Multi-user dengan role berbeda  
✅ Responsive design  
✅ Pencarian produk  

---

**Selamat menggunakan Sistem POS Sumber Rejeki 26 Meubel! 🎉**
