# Project-Kelompok-1-PANEN-
Kelas TMD-CCIT 3A
Platform digital B2B yang menghubungkan hasil panen petani/pemasok langsung ke warung dan pengecer UMKM pangan agar rantai pasok dari hulu ke hilir lebih transparan, efisien, dan terjangkau.

## 📌 Latar Belakang Masalah
Rantai pasok pangan tradisional di Indonesia masih panjang dan tidak efisien, yang berdampak langsung pada pedagang kecil:
* **Asimetri Informasi Harga:** 68% pengecer UMKM mematok harga jual tanpa acuan data pasar yang pasti.
* **Inefisiensi Margin:** Pengecer UMKM kehilangan potensi margin keuntungan sebesar 24–45%.
* **Eksklusi Keuangan:** 68% pengecer kesulitan mengakses kredit formal dari bank karena tidak memiliki rekam jejak transaksi usaha.
* **Beban Modal Pembelian:** Kewajiban membeli dalam partai besar dari agen membebani arus kas warung harian.

## 🎯 Tujuan Usaha & Sasaran Pengguna

### Tujuan Utama
1. Mempermudah proses belanja stok barang (*Panen*) bagi pemilik warung secara digital.
2. Meningkatkan efisiensi dan transparansi harga komoditas pangan.
3. Membantu UMKM naik kelas melalui laporan catatan keuangan usaha yang rapi dan siap pakai.

### Sasaran Pengguna
* **Warung / Pengecer UMKM:** Pemilik warung sembako atau kelontong yang berbelanja stok pangan dan mengelola pembukuan usaha.
* **Pemasok / Agen:** Pihak penyedia komoditas pangan yang menawarkan produknya di dalam katalog platform.

### Sasaran Pengguna
* **Warung / Pengecer UMKM:** Pemilik warung sembako atau kelontong yang berbelanja stok pangan dan mengelola pembukuan usaha.
* **Pemasok / Agen:** Pihak penyedia komoditas pangan yang menawarkan produknya di dalam katalog platform.

### Arsitektur Dual-Interface (Pengguna Sasaran)
* **Warung / Pengecer UMKM (via Aplikasi Web/Mobile PANEN):** Membandingkan harga, melakukan pembelian kolektif, memantau stok, dan mencatat pembukuan harian secara ringan di *smartphone*.
* **Agen / Admin:** Mengelola ketersediaan stok, memvalidasi muatan penjemputan, dan memproses pencairan dana.

## 🚀 Fitur Utama (Functional Requirements)
**Pencatatan Usaha Multimoda & Monitoring Stok**
   * Pencatatan pemasukan dan pengeluaran harian melalui input **Manual**, **Suara (*Voice-to-Bookkeeping*)**, dan **Foto (*Scan Nota*)**.
   * Dilengkapi fitur monitoring stok warung dan rapor penjualan berkala.
**Sistem Pembayaran Escrow & Riwayat Transaksi**
   * Dana pembayaran warung ditahan sementara secara aman (*escrow*) dan otomatis cair ke petani setelah truk penjemput memvalidasi muatan.
   * Otomatis membentuk rekam jejak transaksi digital yang dapat diunduh sebagai bukti kelayakan pengajuan kredit bank.

## 🚫 Batasan Ruang Lingkup (Out of Scope)
* **Manajemen Armada Logistik Internal:** Tidak membangun pelacakan GPS mandiri (menggunakan integrasi API mitra logistik kargo pihak ketiga).
* **Penyaluran Pinjaman Langsung:** Platform hanya menyediakan laporan keuangan untuk syarat pengajuan kredit ke bank, bukan bertindak sebagai pemberi pinjaman.
* **Fitur Tambahan Lain:** Pengiriman gabungan komunitas dan sistem *badge & quality grading*.

