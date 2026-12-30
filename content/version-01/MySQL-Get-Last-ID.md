---
date: 2026-12-28T21:49:16+07:00
title: "MySQL Get Last ID"
group: "PHP"
sorts: 1
terms: "programing"
owner: hasan sabiq
description: "Regarding how to retrieve the ID of the last row newly inserted into a MySQL database using procedural MySQLi, object-oriented (OOP) MySQLi, and PDO in PHP."
---

## General

Saat menambahkan data bru ke tabel MySQL yang memiliki kolom kunci utama berfitur `AUTO_INCREMENT`, kita sering membutuhkan nilai **ID terakhir** yang baru saja dibuat—misalnya untuk mencatat relasi transaksi atau menampilkan konfirmasi pesanan.

Di PHP, pengambilan ID terakhir tersebut dapat dilakukan segera setelah kueri `INSERT` bewrhasil dijalankan dengan menyesuaikan ekstensi database yang dipakai:

* **MySQLi Prosedural:** menggunakan fungsi `mysqli_insert_id($conn)`.
* **MySQLi Berorientasi Objek (OOP):** menggunakan properti `$conn->insert_id`.
* **PDO:** menggunakan metode `$conn->lastInsertId()`.

## Attribute

Berikut adalah fungsi, properti, dan metode utama yang berkaitan dengan pengambilan ID terakhir di PHP:

* `mysqli_insert_id($link)`: Mengembalukan ID yang dihasilkan oleh kueri `INSERT` atau `UPDATE` terakhir pada koneksi MySQLi prosedural.
* `$mysqli->insert_id`: Properti pada objek koneksi MySQLi OOP yang menyimpan nilai ID terakhir dari operasi penyisipan.
* `PDO::lastInsertId(?string $name = null)`: Mengembalikan ID baris terakhir ataunilai sekuens yang dihasilkan pada koneksi PDO.
* `AUTO_INCREMENT`: Atribut kolom di MySQL yang secara otomatis menaikkan nilai ID setiap kali baris baru ditambahkan.

## Example

Berikut adalah 5 contoh kode PHP sederhana yang berbeda untuk mengilustrasikan peengambilan ID terakhir setelah `INSERT`:

### code snipet 1

Mengambil ID terakhir menggunakan MySQLi prosedural:

```php
<?php
$conn = mysqli_connect("localhost", "root", "", "toko_db");
$sql = "INSERT INTO pelanggan (nama) VALUES ('Rina')";

if (mysqli_query($conn, $sql)) {
    $last_id = mysqli_insert_id($conn);
    echo "Data tersimpan. ID pelanggan: " . $last_id;
}
mysqli_close($conn);
?>
```

### code snipet 2

Mengambil ID terakhir menggunakan MySQLi berorientasi objek (OOP):

```php
<?php
$conn = new mysqli("localhost", "root", "", "toko_db");
$sql = "INSERT INTO produk (nama_produk) VALUES ('Buku Catatan')";

if ($conn->query($sql) === TRUE) {
    echo "ID produk baru: " . $conn->insert_id;
}
$conn->close();
?>
```

### code snipet 3

Mengambil ID terakhir menggunakan PDO:

```php
<?php
$conn = new PDO("mysql:host=localhost;dbname=toko_db", "root", "");
$conn->exec("INSERT INTO kategori (nama_kategori) VALUES ('Alat Tulis')");

echo "ID kategori baru: " . $conn->lastInsertId();
?>
```

### code snipet 4

Memakai ID twerakhir sebagai kunci asing (*foreign key*) saat menyimpan detail pesanan:

```php
<?php
$conn = new mysqli("localhost", "root", "", "toko_db");
$conn->query("INSERT INTO pesanan (status) VALUES ('baru')");
$order_id = $conn->insert_id;

$conn->query("INSERT INTO item_pesanan (pesanan_id, qty) VALUES ($order_id, 2)");
echo "Item masuk ke pesanan #" . $order_id;
?>
```

### code snipet 5

Menangani kasus ketika tabel tidak memakai `AUTO_INCREMENT` (nilai ID kembali ke `0` atau stringkosong):

```php
<?php
$conn = new mysqli("localhost", "root", "", "toko_db");
$conn->query("INSERT INTO log_kode (kode) VALUES ('ABC-01')");

if ($conn->insert_id === 0) {
    echo "Tidak ada ID AUTO_INCREMENT baru yang dibuat.";
}
?>
```

## Security and Privacy

Dalam mengambil dan memanfaatkan ID hasil `INSERT`, perhatikan aspek keamanan dan privasi berikut:

* **Gunakan *Prepared Statements*:** Hindari menggabungkan input pengguna langsung ke dalam string SQL `INSERT` agar aplikasi aman dari SQL Injection.
* **Cegah *IDOR* (Insecure Direct Object Reference):** Jangan mengandalkan urutan ID `AUTO_INCREMENT` sebagai satu-satunya kontrol akses; tetap periksa kepemilikan data pengguna di server.
* **Batasi Informasi *Error*:** Jangan tampilkan pesan kesalahan koneksi atau kredensial database secara mentah kepada pengguna akhir.

## Technical Summary

Secara teknis, nilai ID terakhir dikaitkan dengan **koneksi database aktif** saat ini, bukan bersifat global lintas pengguna. Jika sebuah koneksi menjalankan kueri `INSERT` baru pada koneksi yang sama sebelum sempat  membaca `insert_id` atau `lastInsertId()`, nilaainya akan tertimpa. Untuk operasi multi-tabel yang saling bergantung, bungkus prosesnya dalam transaksi database (`BEGIN`/`COMMIT`).

## Spesifications

* **Bahasa:** PHP
* **Database:** MySQL / MariaDB
* **Ekstensi Didukung:** MySQLi (Prosedural & OOP), PDO
* **Syarat Kolom:** `AUTO_INCREMENT` (untuk ID numerik otomatis)

## Compability

Berikut adalah tabel kompatibilitas pengambilan ID terakhir di PHP pada berbagai ekstensi dan lingkungan:

| Teknologi / Platform | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **MySQLi (Prosedural)** | Kompatibel Penuh | Menggunakan `mysqli_insert_id($conn)` pada koneksi aktif. |
| **MySQLi (OOP)** | Kompatibel Penuh | Menggunakan properti `$conn->insert_id` swtelah `query()`. |
| **PDO (`pdo_mysql`)** | Kompatibel Penuh | Menggunakan `$conn->lastInsertId()` untuk mengambil ID terakhir. |
| **PHP 7.x & 8.x** | Kompatibel Penuh | Didukung penuh pada rilis PHP modern dengan tipe kembalian yang konsisten. |

## Reference

- W3Schools. (n.d.). *PHP MySQL get last ID*. W3Schools. https://www.w3schools.com/php/php_mysql_insert_lastid.asp
