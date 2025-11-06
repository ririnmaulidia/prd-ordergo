# Product Requirements Document (PRD)

**Judul Proyek:** Aplikasi Manajemen Pemesanan Pre-Order

**Versi:** 1.0
**Tanggal:** 26 Mei 2024
**Penulis:** AI Assistant (berdasarkan masukan pengguna)

---

### **1. Pendahuluan**

Dokumen ini menguraikan persyaratan fungsional dan non-fungsional untuk Aplikasi Manajemen Pemesanan Pre-Order, yang akan dikembangkan menggunakan Flutter dengan arsitektur Clean Code. Tujuan utama aplikasi ini adalah untuk membantu individu dan bisnis kecil dalam mengelola pesanan pre-order mereka secara efisien, memastikan pengiriman tepat waktu, dan menyediakan laporan penjualan yang sederhana.

### **2. Visi & Tujuan Produk**

*   **Visi:** Menjadi solusi manajemen pesanan pre-order yang intuitif dan dapat diandalkan bagi UMKM dan penjual independen, membantu mereka mengoptimalkan operasi, mengurangi keterlambatan, dan meningkatkan kepuasan pelanggan.
*   **Tujuan:**
    *   Memfasilitasi pencatatan dan pelacakan pesanan pre-order yang akurat.
    *   Mengurangi insiden keterlambatan pengiriman melalui sistem notifikasi proaktif.
    *   Menyediakan laporan penjualan dasar untuk analisis performa.
    *   Meningkatkan efisiensi operasional bagi pengguna.

### **3. Target Pengguna**

*   **Primer:**
    *   Penyedia makanan/minuman kustom (misalnya, penjual kue, catering rumahan, minuman artisan).
    *   Pengrajin/seniman (misalnya, penjual produk handmade, lukisan kustom).
    *   UMKM yang menjual produk dengan sistem pre-order atau membutuhkan waktu produksi.
*   **Karakteristik:** Seringkali pemilik tunggal atau tim kecil, membutuhkan alat yang ringan dan mudah digunakan di perangkat seluler, tidak memiliki sistem ERP yang kompleks.

### **4. Fitur (Minimum Viable Product - MVP)**

Berikut adalah daftar fitur inti untuk rilis pertama aplikasi:

#### **4.1. Modul: Manajemen Pesanan (`Order Management`)**

*   **ID F-OM-001: Tambah Pesanan Baru**
    *   Pengguna dapat menginput data pesanan: Nama Pelanggan, Nama Item/Produk, Kuantitas, Harga Satuan, Total Harga (otomatis kalkulasi), Tanggal Pesanan (default hari ini), Batas Waktu Pengiriman (dengan Date & Time Picker), Catatan (opsional).
    *   **Validasi:** Nama Pelanggan & Nama Item tidak boleh kosong; Kuantitas harus bilangan bulat positif; Harga Satuan harus bilangan positif; Batas Waktu Pengiriman harus di masa depan.
    *   **Kondisi Sukses:** Pesanan berhasil disimpan ke database dengan status `Processing`.
    *   **Kondisi Gagal:** Pesan error ditampilkan jika validasi gagal atau ada masalah penyimpanan.
*   **ID F-OM-002: Lihat Daftar Pesanan**
    *   Menampilkan daftar semua pesanan dalam format kartu atau list.
    *   Setiap item daftar menampilkan informasi kunci: Nama Pelanggan, Nama Item, Batas Waktu Pengiriman, dan Status.
    *   **Filter:** Pengguna dapat memfilter daftar berdasarkan status (`Semua`, `Proses`, `Selesai`, `Dibatalkan`, `Terlambat`).
    *   **Urutkan:** Pengguna dapat mengurutkan daftar berdasarkan Batas Waktu Pengiriman (mendekat/menjauh), Tanggal Pesanan (terbaru/terlama), Nama Pelanggan (A-Z).
    *   **Pencarian:** Pengguna dapat mencari pesanan berdasarkan Nama Pelanggan atau Nama Item.
*   **ID F-OM-003: Lihat Detail Pesanan**
    *   Mengklik item di Daftar Pesanan akan menampilkan layar detail lengkap.
    *   Menampilkan semua informasi pesanan, termasuk status saat ini.
*   **ID F-OM-004: Edit Pesanan**
    *   Dari layar Detail Pesanan, pengguna dapat mengedit semua data pesanan kecuali ID.
    *   Pengguna dapat mengubah status pesanan secara manual ke `Completed` atau `Cancelled`.
    *   **Validasi:** Sama seperti F-OM-001.
    *   **Kondisi Sukses:** Perubahan disimpan dan daftar pesanan diperbarui.
*   **ID F-OM-005: Hapus Pesanan**
    *   Dari layar Detail Pesanan, pengguna dapat menghapus pesanan (dengan konfirmasi).
    *   **Kondisi Sukses:** Pesanan dihapus dari database.

#### **4.2. Modul: Status & Notifikasi (`Status & Notifications`)**

*   **ID F-SN-001: Otomatisasi Status 'Terlambat' (Late)**
    *   Sistem secara otomatis mengubah status pesanan menjadi `Late` jika `deliveryDeadline` telah terlewati dan status pesanan masih `Processing`.
    *   Perubahan status ini akan memicu notifikasi `F-SN-003`.
*   **ID F-SN-002: Notifikasi Peringatan Deadline Mendekat**
    *   Aplikasi akan mengirimkan notifikasi lokal ke perangkat pengguna jika ada pesanan yang `deliveryDeadline`-nya akan tiba dalam rentang waktu yang ditentukan (lihat F-ST-001) dan statusnya masih `Processing`.
    *   Notifikasi akan menyertakan Nama Pelanggan dan Nama Item pesanan yang bersangkutan.
    *   Mengklik notifikasi akan membuka aplikasi ke layar detail pesanan terkait.
*   **ID F-SN-003: Notifikasi Peringatan Pesanan Terlambat**
    *   Aplikasi akan mengirimkan notifikasi lokal segera setelah status pesanan berubah menjadi `Late`.
    *   Notifikasi akan menyertakan Nama Pelanggan dan Nama Item pesanan yang bersangkutan.
    *   Mengklik notifikasi akan membuka aplikasi ke layar detail pesanan terkait.
*   **ID F-SN-004: Eksekusi Background Task untuk Notifikasi**
    *   Aplikasi harus memiliki mekanisme (misalnya, `workmanager` untuk Android, `background_fetch` untuk iOS) untuk menjalankan pemeriksaan deadline secara berkala di latar belakang, bahkan ketika aplikasi ditutup, untuk memicu notifikasi F-SN-001, F-SN-002, dan F-SN-003.

#### **4.3. Modul: Laporan Penjualan (`Reporting`)**

*   **ID F-RP-001: Laporan Penjualan per Periode**
    *   Pengguna dapat memilih rentang tanggal (Start Date & End Date) melalui pemilih tanggal.
    *   Aplikasi akan menampilkan:
        *   **Total Pendapatan:** Jumlah `total_price` dari semua pesanan dengan status `Completed` dalam rentang tanggal yang dipilih.
        *   **Jumlah Pesanan Selesai:** Total hitungan pesanan dengan status `Completed` dalam rentang tanggal yang dipilih.

#### **4.4. Modul: Pengaturan (`Settings`)**

*   **ID F-ST-001: Konfigurasi Notifikasi**
    *   Pengguna dapat mengaktifkan/menonaktifkan (toggle) "Peringatan Deadline Mendekat".
    *   Jika diaktifkan, pengguna dapat memilih interval waktu peringatan: "24 Jam", "12 Jam", "6 Jam" sebelum deadline.
    *   Pengguna dapat mengaktifkan/menonaktifkan (toggle) "Peringatan Pesanan Terlambat".

### **5. Alur Pengguna (User Flows)**

*   **PF-001: Membuat Pesanan Baru:** Home Screen -> Tap "Add Order" FAB -> Isi Form Pesanan -> Tap "Save" -> Kembali ke Home Screen.
*   **PF-002: Mengubah Status Pesanan menjadi Selesai:** Home Screen -> Tap Pesanan -> Layar Detail Pesanan -> Tap "Mark as Completed" -> Kembali ke Home Screen.
*   **PF-003: Melihat Laporan Penjualan:** Home Screen -> Tap "Reports" (e.g., di Bottom Nav) -> Pilih Rentang Tanggal -> Lihat Laporan.
*   **PF-004: Notifikasi & Aksi:** Notifikasi Muncul -> Tap Notifikasi -> Aplikasi Terbuka ke Layar Detail Pesanan.

### **6. Persyaratan Non-Fungsional (NFRs)**

*   **Performa:**
    *   Aplikasi harus responsif dan cepat dalam menanggapi input pengguna (misalnya, navigasi antar layar < 500ms).
    *   Operasi database (tambah, edit, hapus, baca) harus cepat (< 200ms) bahkan dengan ratusan pesanan.
*   **Keandalan:**
    *   Notifikasi harus dikirimkan secara konsisten dan tepat waktu, bahkan jika aplikasi tidak aktif di latar depan.
    *   Data harus disimpan secara persisten di perangkat dan tidak hilang akibat penutupan aplikasi atau restart perangkat.
*   **Keamanan:**
    *   Data sensitif (jika ada di masa depan, misal: data pribadi pelanggan) harus disimpan dengan aman secara lokal. (Untuk MVP, ini mungkin tidak terlalu prioritas tinggi, tetapi prinsipnya harus ada).
*   **Skalabilitas (Lokal):**
    *   Aplikasi harus mampu menangani ribuan catatan pesanan tanpa penurunan performa yang signifikan.
*   **Maintainability:**
    *   Kode harus bersih, terdokumentasi dengan baik, dan mengikuti prinsip Clean Code untuk memudahkan pengembangan dan pemeliharaan di masa mendatang.
*   **Usability:**
    *   Antarmuka pengguna harus intuitif dan mudah dipahami oleh target pengguna.
    *   Desain harus konsisten di seluruh aplikasi.
*   **Kompatibilitas:**
    *   Aplikasi harus berjalan di perangkat Android (min. Android 7.0) dan iOS (min. iOS 12.0).
*   **Offline Support:**
    *   Fungsionalitas inti (CRUD pesanan, melihat daftar) harus berfungsi penuh tanpa koneksi internet.

### **7. Lingkungan Teknis**

*   **Framework:** Flutter
*   **Bahasa Pemrograman:** Dart
*   **State Management:** Riverpod Generator
*   **Model Data:** Freezed
*   **Routing:** GoRouter
*   **Database:** Drift (SQLite)
*   **Functional Programming Utilities:** fpdart
*   **Logging:** Logger
*   **Notifikasi Lokal:** `flutter_local_notifications`
*   **Background Tasks:** `workmanager` (Android), `background_fetch` (iOS)

### **8. Definisi "Selesai" (Definition of Done - DoD)**

*   Semua fitur MVP (Bagian 4) telah diimplementasikan dan diuji.
*   Semua Persyaratan Non-Fungsional (Bagian 6) yang relevan untuk MVP telah dipenuhi.
*   Kode telah melalui code review.
*   Unit tests dan widget tests yang memadai telah ditulis dan lulus.
*   Aplikasi stabil dan bebas dari bug kritis.
*   Dokumentasi teknis dasar telah diperbarui.