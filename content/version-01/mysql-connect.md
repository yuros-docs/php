---
date: 2026-12-27T16:00:00+07:00
title: "PHP MySQL Connect"
group: "PHP"
sorts: 112
terms: "Programing"
owner: "Labib Agus Priambodo"
description: "Guide to connecting PHP with MySQL databases, managing tables, and executing SQL queries using mysqli."
---

## General
PHP dapat terhubung ke database dan memanipulasi datanya. **MySQL** adalah sistem manajemen database yang paling populer untuk web dan sering dipadukan dengan PHP. MySQL bersifat *cross-platform*, cepat, andal, mendukung SQL standar, dan gratis untuk digunakan.

Data di MySQL disimpan dalam **tabel** yang tersusun atas kolom (*columns*) dan baris (*rows*). Tabel berguna untuk menyimpan informasi secara terkelompok berdasarkan kategori (misalnya tabel karyawan, produk, pelanggan, pesanan).

*Query* adalah permintaan ke database untuk mengambil atau memanipulasi data, misalnya `SELECT LastName FROM Employees` untuk mengambil seluruh nilai kolom `LastName` dari tabel `Employees`. Interaksi PHP dengan MySQL umumnya dilakukan menggunakan ekstensi `mysqli` (MySQL Improved).

## Attribute
Atribut, fungsi, dan perintah SQL yang umum digunakan dalam integrasi PHP + MySQL:

- **`mysqli_connect($host, $user, $pass, $db)`**: Membuka koneksi ke server MySQL.
- **`mysqli_connect_error()`**: Mengembalikan pesan error jika koneksi gagal.
- **`mysqli_query($koneksi, $sql)`**: Menjalankan query SQL (SELECT, INSERT, UPDATE, DELETE, CREATE).
- **`mysqli_fetch_assoc($hasil)`**: Mengambil baris hasil query sebagai array asosiatif.
- **`mysqli_affected_rows($koneksi)`**: Jumlah baris yang terpengaruh oleh query INSERT/UPDATE/DELETE.
- **`mysqli_error($koneksi)`**: Pesan error dari query terakhir.
- **Perintah SQL Dasar**: `CREATE TABLE`, `INSERT`, `SELECT ... WHERE`, `UPDATE`, `DELETE`.

## Example

###  code snipet 1

```php
<?php
$host = "localhost";
$user = "admin_toko";
$pass = "rahasia123";
$db   = "db_inventaris";

$koneksi = mysqli_connect($host, $user, $pass, $db);

if (!$koneksi) {
    die("Koneksi gagal: " . mysqli_connect_error());
}
echo "Berhasil terhubung ke database $db.";
?>
```

Output:

```text
Berhasil terhubung ke database db_inventaris.
```

###  code snipet 2

```php
<?php
$sql = "CREATE TABLE Buku (
    id INT AUTO_INCREMENT PRIMARY KEY,
    judul VARCHAR(100) NOT NULL,
    penulis VARCHAR(50),
    tahun_terbit INT
)";

if (mysqli_query($koneksi, $sql)) {
    echo "Tabel 'Buku' berhasil dibuat.";
} else {
    echo "Gagal membuat tabel: " . mysqli_error($koneksi);
}
?>
```

Output:

```text
Tabel 'Buku' berhasil dibuat.
```

###  code snipet 3

```php
<?php
$sql = "INSERT INTO Buku (judul, penulis, tahun_terbit)
        VALUES ('Dasar Pemrograman PHP', 'Bambang Wijaya', 2024)";

if (mysqli_query($koneksi, $sql)) {
    echo "Data buku baru berhasil disimpan.";
} else {
    echo "Gagal menyimpan data: " . mysqli_error($koneksi);
}
?>
```

Output:

```text
Data buku baru berhasil disimpan.
```

###  code snipet 4

```php
<?php
$sql = "SELECT judul, penulis FROM Buku WHERE tahun_terbit >= 2020";
$hasil = mysqli_query($koneksi, $sql);

while ($baris = mysqli_fetch_assoc($hasil)) {
    echo $baris["judul"] . " - " . $baris["penulis"] . "<br>";
}
?>
```

Output:

```text
Dasar Pemrograman PHP - Bambang Wijaya
```

###  code snipet 5

```php
<?php
$sql = "UPDATE Buku SET tahun_terbit = 2025 WHERE penulis = 'Bambang Wijaya'";

if (mysqli_query($koneksi, $sql)) {
    $terdampak = mysqli_affected_rows($koneksi);
    echo "Berhasil memperbarui data. Baris terdampak: $terdampak";
} else {
    echo "Gagal memperbarui data: " . mysqli_error($koneksi);
}
?>
```

Output:

```text
Berhasil memperbarui data. Baris terdampak: 1
```

## Security and Privacy
- **SQL Injection**: Jangan menyisipkan variabel pengguna langsung ke string query. Gunakan *prepared statements* (`mysqli_prepare` + `bind_param` atau PDO).
- **Kredensial Database**: Simpan konfigurasi koneksi (`user`, `pass`) di berkas environment atau di luar direktori publik (`htdocs`/`www`).
- **Hak Akses Minimal**: Buat pengguna MySQL dengan hak akses seminimal mungkin (mis. hanya `SELECT`, `INSERT`, `UPDATE` pada database tertentu).
- **Penanganan Error**: Jangan tampilkan `mysqli_error()` secara langsung ke pengguna di lingkungan produksi karena dapat membocorkan struktur tabel.
- **Koneksi Aman**: Gunakan SSL/TLS untuk koneksi jarak jauh ke server MySQL dan tutup koneksi (`mysqli_close`) setelah selesai.

## Technical Summary
- Ekstensi `mysqli` mendukung gaya prosedural maupun berorientasi objek (`new mysqli(...)`).
- `mysqli_connect()` membuka koneksi; koneksi tertutup otomatis saat skrip selesai atau lewat `mysqli_close()`.
- Query `SELECT` mengembalikan objek hasil (`mysqli_result`) yang perlu diiterasi dengan `mysqli_fetch_assoc()`, `mysqli_fetch_row()`, atau `mysqli_fetch_array()`.
- Query `INSERT`/`UPDATE`/`DELETE` mengembalikan `true`/`false`; jumlah baris terdampak diambil dengan `mysqli_affected_rows()`.
- MySQL menyimpan data dalam tabel; operasi dasar mencakup CRUD (Create, Read, Update, Delete).

## Spesifications
- **Bahasa**: PHP 8.x dengan ekstensi `mysqli` (atau `PDO_MySQL`).
- **DBMS**: MySQL 5.7 / 8.x (atau MariaDB).
- **Ekstensi PHP**: `mysqli` (MySQL Improved), aktif secara default pada build modern.
- **Port Default**: `3306`.
- **Karakter Set Disarankan**: `utf8mb4` untuk dukungan Unicode penuh (termasuk emoji).
- **Mesin Penyimpanan**: InnoDB (default modern, mendukung transaksi dan foreign key).

## Compability

| Fitur / Komponen | Dukungan | Catatan Kompatibilitas |
|---|---|---|
| Ekstensi `mysqli` | PHP 5.x–8.x | Ekstensi lama `mysql_*` dihapus sejak PHP 7.0. |
| `PDO` | PHP 5.x–8.x | Lebih fleksibel untuk berbagai DBMS (MySQL, PostgreSQL, SQLite). |
| Prepared Statements | `mysqli` & `PDO` | Wajib untuk mencegah SQL Injection. |
| MySQL 8 / MariaDB | Didukung | Perbedaan kecil pada fungsi window dan JSON. |
| `utf8mb4` | MySQL 5.5.3+ | Mendukung karakter 4-byte seperti emoji. |
| Aplikasi PHP + MySQL lintas OS | Didukung | Dapat dikembangkan di Windows dan dijalankan di server Linux/Unix. |

## Reference

- W3Schools. (n.d.). *PHP MySQL database*. W3Schools. https://www.w3schools.com/php/php_mysql_intro.asp
