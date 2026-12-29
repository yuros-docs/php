---
date: 2026-12-29T04:36:00+07:00
title: "MySQL Select Data"
group: "PHP"
sorts: 123
terms: "programming"
owner: "lulu-nafisha-lauda"
description: "A complete guide on selecting data from a MySQL database using PHP (MySQLi and PDO), including SELECT queries, fetching associative arrays, and displaying results."
---

## General
**MySQL Select Data** adalah proses mengambil dan menampilkan data dari satu atau lebih tabel di dalam database **MySQL** menggunakan skrip **PHP**. Perintah SQL dasar yang digunakan adalah **`SELECT`**, yang kemudian dieksekusi dari PHP melalui ekstensi **MySQLi** (*Object-Oriented* maupun *Procedural*) atau **PDO** (*PHP Data Objects*).

## Attribute
Berikut adalah konsep utama dalam mengambil data MySQL menggunakan PHP:
1. **Query `SELECT`**
   Digunakan untuk memilih kolom tertentu (misalnya `SELECT id, codename FROM agents`) atau seluruh kolom menggunakan tanda bintang (`SELECT * FROM agents`).
2. **Eksekusi & Pengambilan Hasil (*Fetching*)**
   Setelah query dijalankan, hasil yang dikembalikan disimpan dalam objek hasil (*result set*). Fungsi seperti `fetch_assoc()` (MySQLi) atau `fetchAll()` (PDO) digunakan untuk membaca baris data satu per satu sebagai *associative array*.
3. **Pemeriksaan Jumlah Baris (`num_rows`)**
   Sebelum melakukan perulangan untuk mencetak data, biasanya dilakukan pengecekan apakah jumlah baris lebih dari nol (`$result->num_rows > 0`) agar tidak menampilkan hasil kosong atau error.

## Example
Berikut adalah 5 contoh kode **PHP MySQL Select Data** bertema GSGW beserta output-nya:

### code snipet 1
Mengambil data agen menggunakan **MySQLi Object-Oriented**:

```php
<?php
$conn = new mysqli("localhost", "root", "", "daydream_db");
$sql = "SELECT id, codename, team FROM agents";
$result = $conn->query($sql);

if ($result->num_rows > 0) {
  while($row = $result->fetch_assoc()) {
    echo "ID: " . $row["id"] . " - Agen: " . $row["codename"] . " (" . $row["team"] . ")\n";
  }
} else {
  echo "0 hasil ditemukan.";
}
$conn->close();
?>
```

**Output:**
```text
ID: 1 - Agen: Agent Grapes (Hyunmoo Team 1)
ID: 2 - Agen: Agent Choi (Hyunmoo Team 1)
```

### code snipet 2
Mengambil data misi menggunakan **MySQLi Procedural**:

```php
<?php
$conn = mysqli_connect("localhost", "root", "", "daydream_db");
$sql = "SELECT codename, status FROM missions";
$result = mysqli_query($conn, $sql);

if (mysqli_num_rows($result) > 0) {
  while($row = mysqli_fetch_assoc($result)) {
    echo "Misi: " . $row["codename"] . " - Status: " . $row["status"] . "\n";
  }
} else {
  echo "Tidak ada misi aktif.";
}
mysqli_close($conn);
?>
```

**Output:**
```text
Misi: Roe Deer - Status: Selesai
```

### code snipet 3
Mengambil data dengan filter kondisi menggunakan klausa **`WHERE`**:

```php
<?php
$conn = new mysqli("localhost", "root", "", "daydream_db");
$sql = "SELECT codename FROM agents WHERE team = 'Hyunmoo Team 1'";
$result = $conn->query($sql);

while($row = $result->fetch_assoc()) {
  echo $row["codename"] . "\n";
}
$conn->close();
?>
```

**Output:**
```text
Agent Grapes
Agent Choi
```

### code snipet 4
Mengambil data menggunakan **PDO** (*PHP Data Objects*) dengan *Prepared Statement*:
```php
<?php
$pdo = new PDO("mysql:host=localhost;dbname=daydream_db", "root", "");
$stmt = $pdo->prepare("SELECT id, codename, location FROM anomalies");
$stmt->execute();

$rows = $stmt->fetchAll(PDO::FETCH_ASSOC);
foreach ($rows as $row) {
  echo $row["id"] . ". " . $row["codename"] . " di " . $row["location"] . "\n";
}
?>
```

**Output:**
```text
1. A-01 di Lantai 3
```

### code snipet 5
Mengurutkan hasil query menggunakan **`ORDER BY`** dan membatasi jumlah data dengan **`LIMIT`**:

```php
<?php
$conn = new mysqli("localhost", "root", "", "daydream_db");
$sql = "SELECT codename, risk_level FROM anomalies ORDER BY risk_level DESC LIMIT 2";
$result = $conn->query($sql);

while($row = $result->fetch_assoc()) {
  echo $row["codename"] . " (Risk: " . $row["risk_level"] . ")\n";
}
$conn->close();
?>
```

**Output:**
```text
A-01 (Risk: 9)
B-02 (Risk: 7)
```

## Security and Privacy
Jangan pernah menggabungkan input pengguna secara langsung ke dalam string query SQL (misalnya `"SELECT * FROM users WHERE name = '$input'"`) karena sangat rentan terhadap serangan **SQL Injection**. Selalu gunakan **Prepared Statements** (`prepare()` dan `bind_param()` pada MySQLi atau `execute()` dengan parameter pada PDO) agar input pengguna diperlakukan murni sebagai data, bukan perintah SQL.

## Technical Summary
Ketika PHP menjalankan perintah `SELECT` ke server MySQL, server mem-parsing query, mengeksekusinya terhadap tabel yang diminta, lalu mengirimkan *result set* kembali melalui koneksi TCP atau *Unix socket*. Ekstensi **MySQLi** dirancang khusus untuk MySQL, sedangkan **PDO** menyediakan lapisan abstraksi database yang dapat digunakan untuk berbagai jenis DBMS (MySQL, PostgreSQL, SQLite, dll.).

## Spesifications
* **Sintaks SQL Dasar:** `SELECT kolom1, kolom2 FROM nama_tabel [WHERE kondisi] [ORDER BY kolom] [LIMIT jumlah]`.
* **MySQLi (OOP):** Menggunakan `$conn->query($sql)`, `$result->num_rows`, dan `$result->fetch_assoc()`.
* **MySQLi (Procedural):** Menggunakan `mysqli_query()`, `mysqli_num_rows()`, dan `mysqli_fetch_assoc()`.
* **PDO:** Menggunakan `$pdo->prepare()`, `$stmt->execute()`, dan `$stmt->fetchAll(PDO::FETCH_ASSOC)`.
* **Penutupan Koneksi:** `$conn->close()` atau `mysqli_close($conn)` pada MySQLi; `$pdo = null` pada PDO.

## Compability
* Didukung pada **PHP 7.4, PHP 8.0, 8.1, 8.2, 8.3, dan 8.4** dengan server **MySQL 5.7+ / 8.0+** atau **MariaDB 10+**.

## Reference
- W3Schools. (n.d.). *PHP MySQL Select Data*. Retrieved December 29, 2026, from https://www.w3schools.com/php/php_mysql_select.asp
- PHP Manual. (n.d.). *MySQLi and PDO*. Retrieved December 29, 2026, from https://www.php.net/manual/en/book.mysqli.php
