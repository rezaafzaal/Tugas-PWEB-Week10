Nama : Reza Afzaal Faizullah Taqy <br>
NRP  : 5025241051 <br>


Spesifikasi Proyek: Sistem Penerimaan Peserta Didik Baru (PPDB) Online
1. Nama Proyek
SISPENBARU (Sistem Pendaftaran Siswa Baru Terintegrasi).

2. Deskripsi Proyek
SISPENBARU adalah aplikasi berbasis web yang mendigitalkan seluruh proses penerimaan siswa baru. Aplikasi ini memungkinkan calon siswa untuk mendaftar, mengunggah dokumen, dan membayar biaya pendaftaran secara online. Bagi pihak sekolah (Admin), sistem ini berfungsi untuk memverifikasi berkas, memantau pembayaran, dan melakukan seleksi siswa secara otomatis berdasarkan kriteria nilai atau zonasi.

3. Tujuan
-> Efisiensi: Menggantikan formulir kertas manual dengan formulir digital.

-> Transparansi: Calon siswa dapat memantau status pendaftaran (Diterima/Ditolak/Verifikasi) secara real-time.

-> Otomatisasi: Mengotomatisasi verifikasi pembayaran biaya pendaftaran melalui Payment Gateway.

-> Sentralisasi Data: Menyimpan seluruh data calon siswa dan dokumen dalam satu database yang aman.

4. Fitur Utama
A. Fitur Front End (Sisi Calon Siswa & Admin)
Landing Page: Informasi jadwal, alur pendaftaran, dan persyaratan.

Formulir Pendaftaran Multi-step: Input data diri, data orang tua, data asal sekolah, dan nilai rapor.

Upload Dokumen: Fitur untuk mengunggah Scan KK, Akta Kelahiran, dan Rapor (PDF/JPG).

Halaman Pembayaran: Menampilkan QRIS atau Virtual Account untuk biaya pendaftaran.

Dashboard Calon Siswa: Melihat status kelulusan dan cetak kartu ujian/bukti daftar.

Dashboard Admin: Grafik pendaftar masuk, validasi berkas manual, dan ekspor data ke Excel/PDF.

B. Fitur Back End (Sisi Server)
REST API Management: Menangani request data dari Front End.

Validation Engine: Memeriksa kelengkapan dan format data yang masuk.

Payment Callback Handler: Menerima sinyal otomatis dari Bank/Payment Gateway saat siswa sudah membayar.

Selection Algorithm: Algoritma perangkingan otomatis berdasarkan nilai rata-rata.

5. Ruang Lingkup Proyek (Detail Teknis)

-> Pengelolaan Data (Data Management)

Fokus pada struktur database (MySQL/PostgreSQL) untuk menyimpan data kompleks.

Entitas Database Utama:

registrants: Data inti siswa (NISN, Nama, Alamat, Email).

parents: Data ayah/ibu dan penghasilan.

grades: Data nilai rapor (Matematika, IPA, B.Indo, B.Inggris) semester 1-5.

documents: Path lokasi file upload di server/cloud storage.

invoices: Data tagihan biaya pendaftaran dan status bayar.

