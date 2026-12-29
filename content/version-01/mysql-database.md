---
date: 2026-12-27T01:49:00+07:00
title: "PHP MySQL Database"
group: "php"
sorts: 89
terms: "programming"
owner: "Aylaffaiqa"
description: "Terjemahan materi PHP MySQL Database beserta contoh penerapan kode dan output-nya."
---

## General

**PHP MySQL Database** membahas integrasi PHP dengan sistem manajemen basis data relasional MySQL untuk menyimpan, mengkueri, dan mengelola data secara *server-side*. MySQL menggunakan standar SQL, bersifat lintas platform, dan dapat diakses dari PHP melalui ekstensi MySQLi (prosedural maupun *object-oriented*) atau PDO.

## Attribute

- **Judul Halaman:** PHP MySQL Database
- **Bahasa Pemrograman:** PHP / SQL (MySQL)
- **Topik Utama:** MySQLi prosedural, MySQLi OOP, PDO, DSN, kueri `SELECT`, skema tabel relasional
- **Penulis / Penguji:** Aylaffaiqa
- **Tanggal Pembaruan:** 2026-12-27
- **Format Keluaran:** Markdown (`.md`) dengan blok kode dan blok `**Output**`

## Example

### code snipet 1

Koneksi dasar ke basis data MySQL menggunakan MySQLi prosedural (basis data `toko_db` harus sudah ada):

```php
<?php
mysqli_report(MYSQLI_REPORT_ERROR | MYSQLI_REPORT_STRICT);

try {
    $conn = mysqli_connect("localhost", "root", "", "toko_db");
    echo "Koneksi MySQL berhasil";
} catch (mysqli_sql_exception $e) {
    echo "Koneksi gagal";
}
?>
```

**Output**

```text
Koneksi MySQL berhasil
```

### code snipet 2

Membuka koneksi menggunakan MySQLi *object-oriented* dan menangani error (basis data `perpus_db` harus sudah ada):

```php
<?php
mysqli_report(MYSQLI_REPORT_ERROR | MYSQLI_REPORT_STRICT);

try {
    $mysqli = new mysqli("localhost", "root", "", "perpus_db");
    echo "Terhubung ke perpus_db";
} catch (mysqli_sql_exception $e) {
    echo "Gagal";
}
?>
```

**Output**

```text
Terhubung ke perpus_db
```

### code snipet 3

Membuka koneksi PDO dengan DSN dan opsi *exception* (basis data `arsip_db` harus sudah ada):

```php
<?php
$dsn = "mysql:host=localhost;dbname=arsip_db;charset=utf8mb4";
$options = [PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION];

try {
    $pdo = new PDO($dsn, "root", "", $options);
    echo "Terhubung ke arsip_db";
} catch (PDOException $e) {
    echo "Koneksi gagal";
}
?>
```

**Output**

```text
Terhubung ke arsip_db
```

### code snipet 4

Menjalankan kueri `SELECT` kolom tertentu dan menampilkan hasilnya.

Siapkan data contoh terlebih dahulu:

```sql
CREATE DATABASE kantor_db;
USE kantor_db;

CREATE TABLE Employees (
    id INT AUTO_INCREMENT PRIMARY KEY,
    LastName VARCHAR(50) NOT NULL
);

INSERT INTO Employees (LastName) VALUES ('Pratama'), ('Wijaya'), ('Kusuma');
```

```php
<?php
$pdo = new PDO(
    "mysql:host=localhost;dbname=kantor_db;charset=utf8mb4",
    "root",
    "",
    [PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION]
);

$rows = $pdo->query("SELECT LastName FROM Employees ORDER BY id");

foreach ($rows as $row) {
    echo $row["LastName"] . "\n";
}
?>
```

**Output**

```text
Pratama
Wijaya
Kusuma
```

### code snipet 5

Memetakan struktur tabel relasional sederhana sebelum migrasi:

```php
<?php
$tables = [
    "Employees" => ["id", "FirstName", "LastName"],
    "Products"  => ["id", "name", "price"],
    "Orders"    => ["id", "employee_id", "product_id"]
];
echo count($tables) . " tabel siap dimigrasi: " . implode(", ", array_keys($tables));
?>
```

**Output**

```text
3 tabel siap dimigrasi: Employees, Products, Orders
```

## Security and Privacy

Hindari menulis kredensial basis data secara *hardcoded* di repositori kode; akun `root` tanpa kata sandi pada contoh hanya untuk latihan lokal. Gunakan variabel lingkungan, batasi hak akses akun MySQL sesuai kebutuhan (*least privilege*), dan pakai *prepared statements* (PDO/MySQLi) untuk kueri yang menerima input pengguna guna mencegah *SQL injection*. Nonaktifkan pencetakan detail error koneksi mentah di lingkungan produksi.

## Technical Summary

PHP berkomunikasi dengan server MySQL melalui protokol klien/server menggunakan driver ekstensi `mysqli` atau `pdo_mysql`. Menetapkan `charset=utf8mb4` pada DSN memastikan dukungan karakter Unicode penuh. Sejak PHP 8.1, MySQLi secara *default* melempar `mysqli_sql_exception` saat gagal, sedangkan `PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION` mengubah kegagalan kueri PDO menjadi *exception* terstruktur.

## Spesifications

* **Ekstensi Koneksi:** `mysqli` (Procedural & OOP), `PDO` (`mysql:` DSN)
* **Charset Rekomendasi:** `utf8mb4`
* **Bahasa Kueri:** SQL (`SELECT`, tabel baris & kolom)

## Compability

| Teknologi / Target | Tingkat Kompatibilitas | Catatan |
| --- | --- | --- |
| PHP 7.x / 8.x + MySQL 5.7 / 8.x | Penuh | Didukung luas pada server Linux, Windows, dan macOS |
| *Prepared Statements* (PDO / MySQLi) | Penuh | Direkomendasikan untuk seluruh kueri berparameter |
| MariaDB | Tinggi | Kompatibel dengan sebagian besar perintah SQL dan driver MySQL |

## Reference

* Oracle Corporation. (2025). *MySQL Reference Manual*. https://dev.mysql.com/doc/
* The PHP Group. (2025). *PDO MySQL Functions*. PHP Manual. https://www.php.net/manual/en/ref.pdo-mysql.php
* W3Schools. (2025). *PHP MySQL database*. W3Schools Online Web Tutorials. https://www.w3schools.com/php/php_mysql_intro.asp
