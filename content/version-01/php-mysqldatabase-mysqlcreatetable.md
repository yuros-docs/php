---
date: 2026-12-29 14:02:00 +0700
title: PHP MySQL Create Table
group: MySQL Database
sorts: 114
terms: programing
owner: Salma Talitha Hidayat
description: How to create a MySQL table with PHP using MySQLi and PDO
---

## General

### Membuat Tabel MySQL

Perintah SQL `CREATE TABLE` digunakan untuk membuat tabel di MySQL. Tabel basis data terdiri dari kolom dan baris.

Contoh pada materi membuat tabel `MyGuests` dengan lima kolom: `id`, `firstname`, `lastname`, `email`, dan `reg_date`.

### Tipe Data

Tipe data, seperti `INT(6)` dan `VARCHAR(30)`, menentukan jenis data yang dapat ditampung kolom. Setelah tipe data, dapat ditambahkan atribut opsional.

### Primary Key

Setiap tabel sebaiknya memiliki kolom *primary key*. Nilainya harus unik untuk setiap data.

Pembuatan tabel memerlukan hak akses (*privileges*) di MySQL.

## Attribute

| Atribut | Keterangan |
|---|---|
| `UNSIGNED` | Hanya angka positif dan nol |
| `AUTO_INCREMENT` | Nilai bertambah 1 otomatis pada data baru |
| `PRIMARY KEY` | Pengenal unik setiap baris |
| `NOT NULL` | Kolom wajib memiliki nilai |
| `DEFAULT` | Nilai bawaan jika tidak diisi |

## Example

### code snipet 1

Perintah SQL untuk membuat tabel.

```sql
CREATE TABLE MyGuests (
id INT(6) UNSIGNED AUTO_INCREMENT PRIMARY KEY,
firstname VARCHAR(30) NOT NULL,
lastname VARCHAR(30) NOT NULL,
email VARCHAR(50),
reg_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
)
```

### code snipet 2

Membuat koneksi ke database.

```php
<?php
$conn = new mysqli("localhost", "username", "password", "myDB");

if ($conn->connect_error) {
  die("Koneksi gagal: " . $conn->connect_error);
}
?>
```

### code snipet 3

MySQLi berorientasi objek.

```php
<?php
$servername = "localhost";
$username = "username";
$password = "password";
$dbname = "myDB";

// Membuat koneksi
$conn = new mysqli($servername, $username, $password, $dbname);

// Periksa koneksi
if ($conn->connect_error) {
  die("Koneksi gagal: " . $conn->connect_error);
}

// SQL untuk membuat tabel
$sql = "CREATE TABLE MyGuests (
id INT(6) UNSIGNED AUTO_INCREMENT PRIMARY KEY,
firstname VARCHAR(30) NOT NULL,
lastname VARCHAR(30) NOT NULL,
email VARCHAR(50),
reg_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
)";

if ($conn->query($sql) === TRUE) {
  echo "Tabel berhasil dibuat";
} else {
  echo "Error saat membuat tabel: " . $conn->error;
}

$conn->close();
?>
```

### code snipet 4

MySQLi prosedural.

```php
<?php
$conn = mysqli_connect("localhost", "username", "password", "myDB");

if (!$conn) {
  die("Koneksi gagal: " . mysqli_connect_error());
}

$sql = "CREATE TABLE MyGuests (
id INT(6) UNSIGNED AUTO_INCREMENT PRIMARY KEY,
firstname VARCHAR(30) NOT NULL,
lastname VARCHAR(30) NOT NULL,
email VARCHAR(50),
reg_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
)";

if (mysqli_query($conn, $sql)) {
  echo "Tabel berhasil dibuat";
} else {
  echo "Error saat membuat tabel: " . mysqli_error($conn);
}

mysqli_close($conn);
?>
```

### code snipet 5

Menggunakan PDO.

```php
<?php
try {
  $conn = new PDO("mysql:host=localhost;dbname=myDB", "username", "password");
  $conn->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);

  $sql = "CREATE TABLE MyGuests (
  id INT(6) UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  firstname VARCHAR(30) NOT NULL,
  lastname VARCHAR(30) NOT NULL,
  email VARCHAR(50),
  reg_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
  )";

  $conn->exec($sql);
  echo "Tabel berhasil dibuat";
} catch(PDOException $e) {
  echo "Error saat membuat tabel: " . $e->getMessage();
}

$conn = null;
?>
```

## Security and Privacy

- Jangan membagikan password database yang asli di dalam kode.
- Jangan menampilkan pesan error database secara rinci kepada pengguna di situs publik.
- Kolom seperti `email` berisi data pribadi, sehingga aksesnya perlu dibatasi.

## Technical Summary

PHP mengirim perintah `CREATE TABLE` ke MySQL melalui MySQLi atau PDO, lalu memeriksa apakah tabel berhasil dibuat.

## Spesifications

- Nama tabel: `MyGuests`
- Jumlah kolom: 5
- Ekstensi PHP: MySQLi atau PDO

## Compability

| Teknologi | Kompatibilitas |
|---|---|
| MySQL | Didukung melalui MySQLi dan PDO |
| PHP 8.1 ke atas | MySQLi melempar *exception* saat error secara default |
| MySQL 8.0.17 ke atas | Penulisan lebar seperti `INT(6)` sudah usang (*deprecated*) |

## Reference

- W3Schools. (n.d.). *PHP MySQL create table*. https://www.w3schools.com/php/php_mysql_create_table.asp
