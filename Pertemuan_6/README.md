# Tugas 6 - Pengolahan Data Mahasiswa dengan PHP dan MySQL

## 1. Pembuatan Aplikasi Pengolahan Data Mahasiswa

Praktikum ini menggunakan PHP dan MySQL melalui ekstensi MySQLi untuk mengelola data mahasiswa pada database `akademik_pertemuan6`. Data yang diolah meliputi NIM, nama, email, program studi, angkatan, dan IPK.

Alur CRUD menggunakan `index.php` sebagai halaman tabel, `create.php` dan `store.php` untuk menambahkan mahasiswa, `edit.php` dan `update.php` untuk mengubah data, serta `delete.php` untuk menghapus data. Tampilan CRUD menggunakan Tailwind CSS melalui CDN. File latihan dasar `form.php`, `simpan.php`, dan `data.php` juga tersedia di dalam folder proyek.

File `koneksi.php` menyediakan koneksi database dan pengaturan karakter `utf8mb4`. Operasi CRUD dalam aplikasi berfokus pada tabel `mahasiswa`.

## 2. Penjelasan 5 Bagian Kode Paling Penting

1. **Koneksi database pada `koneksi.php`.** `mysqli_connect()` menghubungkan PHP dengan database `akademik_pertemuan6`. Kegagalan koneksi menghasilkan status HTTP 500 dan pesan kesalahan. `mysqli_set_charset()` mengatur koneksi menggunakan `utf8mb4`.
2. **Pembacaan dan penampilan data pada `index.php` dan `data.php`.** Query `SELECT * FROM mahasiswa` mengambil data, kemudian `mysqli_fetch_assoc()` membaca setiap baris. `index.php` menampilkannya dalam tabel dengan tautan Edit dan Hapus, sedangkan `data.php` menampilkan NIM dan nama. `htmlspecialchars(..., ENT_QUOTES, 'UTF-8')` digunakan untuk mengamankan output karakter khusus HTML.
3. **Validasi dan penambahan data pada `simpan.php` dan `store.php`.** Kedua file menerima metode POST, memeriksa kolom wajib, memangkas spasi, serta memvalidasi email, angka angkatan, dan IPK 0–4. Query `INSERT INTO mahasiswa (...) VALUES (?, ?, ?, ?, ?, ?)` menggunakan prepared statement dan `mysqli_stmt_bind_param()`.
4. **Pengambilan dan perubahan data pada `edit.php` dan `update.php`.** `edit.php` mengambil mahasiswa berdasarkan parameter NIM menggunakan `WHERE nim = ?`, lalu mengisi form dengan NIM sebagai input readonly. Setelah validasi, `update.php` memperbarui nama, email, prodi, angkatan, dan IPK.
5. **Konfirmasi dan penghapusan pada `index.php` dan `delete.php`.** Tautan Hapus menjalankan dialog konfirmasi `confirm()` sebelum membuka `delete.php?nim=...`. Query `DELETE FROM mahasiswa WHERE nim = ?` menghapus data berdasarkan NIM dan `mysqli_stmt_affected_rows()` memeriksa keberhasilannya.

## 3. Screenshot Hasil Praktikum

### 1. Struktur Tabel Mahasiswa
Tabel `mahasiswa` memiliki kolom `id` (primary key, AUTO_INCREMENT), `nim` (UNIQUE), `nama`, `email` (UNIQUE), `prodi`, `angkatan`, dan `ipk`.

![Struktur tabel mahasiswa](screenshoot/1_struktur_mahasiswa.png)

### 2. Hasil Tambah dan Tampil Data (`index.php`)
Menampilkan halaman utama tabel data mahasiswa setelah berhasil menambahkan data melalui form CRUD.

![Hasil tambah data mahasiswa](screenshoot/2_hasil_tambah.png)

### 3. Hasil Edit / Hapus Data (`index.php`)
Menampilkan pembaruan tabel setelah proses perubahan (edit) atau penghapusan (delete) data mahasiswa berhasil dilakukan.

![Hasil edit atau hapus data mahasiswa](screenshoot/3_hasil_edit_hapus.png)