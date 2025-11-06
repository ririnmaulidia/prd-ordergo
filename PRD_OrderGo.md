# Product Requirements Document (PRD) - Revisi 1.1

**Judul Proyek:** Aplikasi Manajemen Pemesanan Pre-Order

**Versi:** 1.1 (Perubahan: Penambahan Batasan Kuota Pesanan Gratis)
**Tanggal:** 26 Mei 2024
**Penulis:** AI Assistant (berdasarkan masukan pengguna)

---

### **1. Pendahuluan**

Dokumen ini menguraikan persyaratan fungsional dan non-fungsional untuk Aplikasi Manajemen Pemesanan Pre-Order, yang akan dikembangkan menggunakan Flutter dengan arsitektur Clean Code. Tujuan utama aplikasi ini adalah untuk membantu individu dan bisnis kecil dalam mengelola pesanan pre-order mereka secara efisien, memastikan pengiriman tepat waktu, dan menyediakan laporan penjualan yang sederhana.

### **2. Visi & Tujuan Produk**

*   **Visi:** Menjadi solusi manajemen pesanan pre-order yang intuitif dan dapat diandalkan bagi UMKM dan penjual independen, membantu mereka mengoptimalkan operasi, mengurangi keterlambatan, dan meningkatkan kepuasan pelanggan, **sambil menawarkan model penggunaan yang fleksibel (gratis dengan batasan atau berbayar untuk kapasitas penuh)**.
*   **Tujuan:**
    *   Memfasilitasi pencatatan dan pelacakan pesanan pre-order yang akurat.
    *   Mengurangi insiden keterlambatan pengiriman melalui sistem notifikasi proaktif.
    *   Menyediakan laporan penjualan dasar untuk analisis performa.
    *   Meningkatkan efisiensi operasional bagi pengguna.
    *   **Menerapkan model freemium dengan batasan kuota pesanan harian dan opsi pembelian slot tambahan.**

### **3. Target Pengguna**

*   **Primer:**
    *   Penyedia makanan/minuman kustom (misalnya, penjual kue, catering rumahan, minuman artisan).
    *   Pengrajin/seniman (misalnya, penjual produk handmade, lukisan kustom).
    *   UMKM yang menjual produk dengan sistem pre-order atau membutuhkan waktu produksi.
*   **Karakteristik:** Seringkali pemilik tunggal atau tim kecil, membutuhkan alat yang ringan dan mudah digunakan di perangkat seluler, tidak memiliki sistem ERP yang kompleks. **Beberapa mungkin memiliki volume pesanan rendah (cukup dengan kuota gratis), sementara yang lain membutuhkan kapasitas lebih tinggi dan bersedia membayar.**

### **4. Fitur (Minimum Viable Product - MVP)**

Berikut adalah daftar fitur inti untuk rilis pertama aplikasi:

#### **4.1. Modul: Manajemen Pesanan (`Order Management`)**

*   **ID F-OM-001: Tambah Pesanan Baru**
    *   **Perubahan:** Sebelum menyimpan pesanan, sistem akan memeriksa kuota pesanan harian (lihat F-QT-001). Jika kuota harian telah tercapai, pengguna akan diminta untuk membeli slot catatan pesanan tambahan atau diberitahu bahwa mereka telah mencapai batas harian.
    *   **Input:** Nama Pelanggan, Nama Item/Produk, Kuantitas, Harga Satuan, Total Harga (otomatis kalkulasi), Tanggal Pesanan (default hari ini), Batas Waktu Pengiriman (dengan Date & Time Picker), Catatan (opsional).
    *   **Validasi:** Nama Pelanggan & Nama Item tidak boleh kosong; Kuantitas harus bilangan bulat positif; Harga Satuan harus bilangan positif; Batas Waktu Pengiriman harus di masa depan.
    *   **Kondisi Sukses:** Pesanan berhasil disimpan ke database dengan status `Processing` dan kuota harian terpakai.
    *   **Kondisi Gagal:** Pesan error ditampilkan jika validasi gagal, kuota habis, atau ada masalah penyimpanan.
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
    *   **Perubahan:** Penghapusan pesanan *tidak* mengembalikan kuota harian yang sudah terpakai.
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
        *   **Jumlah Pesanan Selesai:** Hitungan total pesanan dengan status `Completed` dalam rentang tanggal yang dipilih.

#### **4.4. Modul: Pengaturan (`Settings`)**

*   **ID F-ST-001: Konfigurasi Notifikasi**
    *   Pengguna dapat mengaktifkan/menonaktifkan (toggle) "Peringatan Deadline Mendekat".
    *   Jika diaktifkan, pengguna dapat memilih interval waktu peringatan: "24 Jam", "12 Jam", "6 Jam" sebelum deadline.
    *   Pengguna dapat mengaktifkan/menonaktifkan (toggle) "Peringatan Pesanan Terlambat".

#### **4.5. **MODUL BARU:** Manajemen Kuota (`Quota Management`)**

*   **ID F-QT-001: Pelacakan Kuota Pesanan Harian Gratis**
    *   **Deskripsi:** Sistem akan melacak jumlah pesanan baru yang dibuat oleh pengguna dalam satu hari.
    *   **Aturan:** Pengguna gratis dapat membuat hingga **20 pesanan baru per hari**.
    *   **Reset:** Kuota direset setiap hari pada tengah malam (00:00 waktu lokal perangkat).
    *   **Tampilan:** Menampilkan sisa kuota pesanan harian di antarmuka (misalnya, di layar daftar pesanan atau di halaman tambah pesanan).
*   **ID F-QT-002: Tampilan Status Kuota**
    *   **Deskripsi:** Menampilkan informasi mengenai kuota harian yang tersisa dan status berlangganan (gratis/premium).
    *   **Lokasi:** Dapat dilihat di halaman utama atau halaman khusus "Akun/Langganan".
*   **ID F-QT-003: Pemberitahuan Kuota Habis**
    *   **Deskripsi:** Jika pengguna mencoba menambah pesanan setelah kuota harian gratis habis, sistem akan menampilkan pesan peringatan.
    *   **Aksi yang disarankan:** Pesan ini akan menyertakan opsi untuk "Beli Slot Tambahan" atau "Pelajari Lebih Lanjut".
*   **ID F-QT-004: Pembelian Slot Tambahan (In-App Purchase)**
    *   **Deskripsi:** Pengguna memiliki opsi untuk membeli slot catatan pesanan tambahan secara permanen (atau berlangganan premium) melalui pembelian dalam aplikasi (In-App Purchase - IAP).
    *   **Mekanisme:** Integrasi dengan Google Play Billing (Android) dan Apple App Store (iOS).
    *   **Kondisi Sukses:** Setelah pembelian berhasil dikonfirmasi, batasan kuota harian akan dihapus atau ditingkatkan sesuai dengan pembelian.
    *   **Kondisi Gagal:** Pesan error ditampilkan jika pembelian gagal atau tidak dapat diverifikasi.

### **5. Alur Pengguna (User Flows)**

*   **PF-001: Membuat Pesanan Baru (dengan Kuota)**
    *   Home Screen -> Tap "Add Order" FAB -> Isi Form Pesanan -> Tap "Save" -> **Sistem Cek Kuota (F-QT-001).**
    *   **Jika Kuota Ada:** Pesanan disimpan -> Kembali ke Home Screen, kuota terpakai.
    *   **Jika Kuota Habis:** Notifikasi "Kuota Habis" (F-QT-003) -> Opsi "Beli Slot Tambahan" (F-QT-004) atau batal.
*   **PF-002: Mengubah Status Pesanan menjadi Selesai:** Home Screen -> Tap Pesanan -> Layar Detail Pesanan -> Tap "Mark as Completed" -> Kembali ke Home Screen.
*   **PF-003: Melihat Laporan Penjualan:** Home Screen -> Tap "Reports" (e.g., di Bottom Nav) -> Pilih Rentang Tanggal -> Lihat Laporan.
*   **PF-004: Notifikasi & Aksi:** Notifikasi Muncul -> Tap Notifikasi -> Aplikasi Terbuka ke Layar Detail Pesanan.
*   **PF-005: Membeli Slot Tambahan:** Home Screen / Kuota Habis Notifikasi -> Tap "Beli Slot Tambahan" -> Layar Pembelian IAP -> Selesaikan Pembelian -> Batasan kuota dihapus/ditingkatkan.

### **6. Persyaratan Non-Fungsional (NFRs)**

*   **Performa:**
    *   Aplikasi harus responsif dan cepat dalam menanggapi input pengguna (misalnya, navigasi antar layar < 500ms).
    *   Operasi database (tambah, edit, hapus, baca) harus cepat (< 200ms) bahkan dengan ribuan pesanan.
    *   Pemeriksaan kuota harus dilakukan secara efisien tanpa penundaan yang berarti.
*   **Keandalan:**
    *   Notifikasi harus dikirimkan secara konsisten dan tepat waktu, bahkan jika aplikasi tidak aktif di latar depan.
    *   Data harus disimpan secara persisten di perangkat dan tidak hilang akibat penutupan aplikasi atau restart perangkat.
    *   **IAP:** Proses pembelian dalam aplikasi harus andal dan transaksi harus tercatat dengan benar, bahkan jika ada gangguan jaringan. Status pembelian harus dapat dipulihkan.
*   **Keamanan:**
    *   Data sensitif (jika ada di masa depan, misal: data pribadi pelanggan) harus disimpan dengan aman secara lokal.
    *   **IAP:** Validasi pembelian IAP harus dilakukan dengan aman untuk mencegah kecurangan.
*   **Skalabilitas (Lokal):**
    *   Aplikasi harus mampu menangani ribuan catatan pesanan tanpa penurunan performa yang signifikan.
*   **Maintainability:**
    *   Kode harus bersih, terdokumentasi dengan baik, dan mengikuti prinsip Clean Code untuk memudahkan pengembangan dan pemeliharaan di masa mendatang.
*   **Usability:**
    *   Antarmuka pengguna harus intuitif dan mudah dipahami oleh target pengguna.
    *   Desain harus konsisten di seluruh aplikasi.
    *   **IAP:** Alur pembelian IAP harus jelas dan mudah diikuti.
*   **Kompatibilitas:**
    *   Aplikasi harus berjalan di perangkat Android (min. Android 7.0) dan iOS (min. iOS 12.0).
*   **Offline Support:**
    *   Fungsionalitas inti (CRUD pesanan, melihat daftar) harus berfungsi penuh tanpa koneksi internet.
    *   **IAP:** Pembelian IAP memerlukan koneksi internet untuk verifikasi.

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
*   **Penyimpanan Preferensi:** `shared_preferences`
*   **Pembelian Dalam Aplikasi:** `in_app_purchase` (atau library serupa)

### **8. Definisi "Selesai" (Definition of Done - DoD)**

*   Semua fitur MVP (Bagian 4, termasuk modul Manajemen Kuota) telah diimplementasikan dan diuji.
*   Semua Persyaratan Non-Fungsional (Bagian 6) yang relevan untuk MVP telah dipenuhi.
*   Kode telah melalui code review.
*   Unit tests dan widget tests yang memadai telah ditulis dan lulus.
*   Aplikasi stabil dan bebas dari bug kritis.
*   Dokumentasi teknis dasar telah diperbarui.