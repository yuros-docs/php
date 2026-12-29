---
date: 2026-12-28T23:12:00+07:00
title: "PHP MySQL Insert Data"
group: "PHP & MySQL"
sorts: 118
terms: "programing"
owner: Aisha Kamila
description: "Comprehensive documentation on how to add new data to a MySQL table using PHP with the MySQLi object-oriented approach, the MySQLi procedural approach, and PDO."
---

## General
Setelah *database* dan tabel dibuat di MySQL, langkah berikutnya adalah menambahkan data (*records*) ke dalamnya. Perintah SQL **`INSERT INTO`** digunakan untuk menyisipkan baris data baru ke dalam sebuah tabel MySQL melalui skrip PHP[cite: 25]. Sintaks dasarnya adalah:

```sql
INSERT INTO table_name (column1, column2, column3, ...)
VALUES (value1, value2, value3, ...)
```

## Attribute
Berikut adalah aturan sintaks dan ketentuan penting saat menambahkan data ke MySQL menggunakan PHP:
- Kueri SQL harus diapit tanda kutip di dalam PHP.
- Nilai bertipe *string* di dalam kueri SQL wajib diapit tanda kutip.
- Nilai numerik tidak boleh diapit tanda kutip.
- Kata kunci `NULL` tidak boleh diapit tanda kutip.
- Kolom yang menggunakan `AUTO_INCREMENT` (seperti kolom `id`) atau `TIMESTAMP` dengan nilai bawaan `current_timestamp` (seperti kolom `reg_date`) tidak perlu dicantumkan dalam kueri SQL karena MySQL akan mengisinya secara otomatis[cite: 25].

## Example

### code snipet 1
**MySQLi Object-Oriented: Menambahkan Data ke Tabel**
```php
<?php
$servername = "localhost";
$username = "root";
$password = "";
$dbname = "myDB";

// Create connection
$conn = new mysqli($servername, $username, $password, $dbname);
// Check connection
if ($conn->connect_error) {
  die("Connection failed: " . $conn->connect_error);
}

$sql = "INSERT INTO Students (firstname, lastname, email)
VALUES ('Andi', 'Pratama', 'andi@example.com')";

if ($conn->query($sql) === TRUE) {
  echo "New record created successfully";
} else {
  echo "Error: " . $sql . "<br>" . $conn->error;
}

$conn->close();
?>
```

### code snipet 2
**MySQLi Procedural: Menambahkan Data ke Tabel**
```php
<?php
$servername = "localhost";
$username = "root";
$password = "";
$dbname = "myDB";

// Create connection
$conn = mysqli_connect($servername, $username, $password, $dbname);
// Check connection
if (!$conn) {
  die("Connection failed: " . mysqli_connect_error());
}

$sql = "INSERT INTO Products (name, price, stock)
VALUES ('Keyboard Mechanical', 350000, 15)";

if (mysqli_query($conn, $sql)) {
  echo "New record created successfully";
} else {
  echo "Error: " . $sql . "<br>" . mysqli_error($conn);
}

mysqli_close($conn);
?>
```

### code snipet 3
**PDO: Menambahkan Data dengan Penanganan *Exception***
```php
<?php
$servername = "localhost";
$username = "root";
$password = "";
$dbname = "myDB";

try {
  $conn = new PDO("mysql:host=$servername;dbname=$dbname", $username, $password);
  // set the PDO error mode to exception
  $conn->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
} catch(PDOException $e) {
  die("Could not connect. " . $e->getMessage());
}

try {
  $sql = "INSERT INTO Members (firstname, lastname, email)
  VALUES ('Siti', 'Rahma', 'siti@example.com')";
  $conn->exec($sql);
  echo "New record created successfully";
} catch(PDOException $e) {
  echo $sql . "<br>" . $e->getMessage();
}

$conn = null;
?>
```

### code snipet 4
**MySQLi Object-Oriented dengan Nilai `NULL` dan Numerik Tanpa Kutip**
```php
<?php
$conn = new mysqli("localhost", "root", "", "myDB");

if ($conn->connect_error) {
  die("Connection failed: " . $conn->connect_error);
}

$sql = "INSERT INTO Orders (customer_name, total_amount, notes)
VALUES ('Budi Santoso', 125000, NULL)";

if ($conn->query($sql) === TRUE) {
  echo "Order saved successfully";
} else {
  echo "Error: " . $conn->error;
}

$conn->close();
?>
```

### code snipet 5
**PDO: Menutup Koneksi Secara Eksplisit Setelah Menyisipkan Data**
```php
<?php
try {
  $conn = new PDO("mysql:host=localhost;dbname=myDB", "root", "");
  $conn->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);

  $sql = "INSERT INTO Logs (event_name, status_code)
  VALUES ('USER_LOGIN', 200)";
  $conn->exec($sql);
  echo "Log recorded successfully";
} catch(PDOException $e) {
  echo "Database error: " . $e->getMessage();
}

$conn = null;
?>
```

## Security and Privacy
- **Pencegahan SQL Injection**: Contoh dasar menggunakan nilai langsung di dalam string kueri cocok untuk pembelajaran, namun pada aplikasi produksi yang menerima input pengguna, selalu gunakan *Prepared Statements* agar terhindar dari serangan *SQL Injection*.
- **Kerahasiaan Kredensial**: Jangan menyimpan `$username` dan `$password` *database* secara terbuka di dalam repositori publik; gunakan variabel lingkungan (*environment variables*). - **Pesan Error**: Hindari menampilkan detail kueri `$sql` dan pesan error internal *database* (`$conn->error` atau `$e->getMessage()`) secara langsung kepada pengguna akhir di lingkungan produksi.

## Technical Summary
PHP mendukung tiga pendekatan utama untuk mengeksekusi perintah SQL `INSERT INTO` ke *database* MySQL:
1. **MySQLi Object-Oriented**: Menggunakan instance `new mysqli()`, metode `$conn->query()`, dan `$conn->close()`.
2. **MySQLi Procedural**: Menggunakan fungsi prosedural `mysqli_connect()`, `mysqli_query()`, dan `mysqli_close()`.
3. **PDO (PHP Data Objects)**: Menggunakan objek `new PDO()`, mode error `PDO::ERRMODE_EXCEPTION`, metode `$conn->exec()` untuk eksekusi kueri tanpa hasil kembalian set data, serta menutup koneksi dengan mengatur `$conn = null;`[cite: 25].

## Spesifications
- **Bahasa & Database**: PHP dan MySQL
- **Perintah SQL**: `INSERT INTO ... VALUES (...)`
- **Ekstensi Koneksi PHP**: MySQLi (Object-Oriented & Procedural) dan PDO
- **Aturan Tipe Nilai**: *String* berkutip, numerik dan `NULL` tanpa kutip
- **Pengisian Otomatis**: Kolom `AUTO_INCREMENT` dan `TIMESTAMP` dengan `current_timestamp`[cite: 25]

## Compability

| Metode Koneksi PHP | Tingkat Kompatibilitas Database | Keterangan |
| :--- | :--- | :--- |
| **MySQLi (Object-Oriented)** | Khusus MySQL / MariaDB | Menggunakan pendekatan kelas/objek; penutupan koneksi via `$conn->close()`. |
| **MySQLi (Procedural)** | Khusus MySQL / MariaDB | Menggunakan fungsi prosedural; penutupan koneksi via `mysqli_close($conn)`. \vert{} \vert{} **PDO (PHP Data Objects)** \vert{} Multi-Database (MySQL, PostgreSQL, SQLite, dll.) \vert{} Lebih fleksibel jika berpindah sistem *database*; penutupan koneksi via `$conn = null;`. |

## Reference
- PHP Group. (n.d.). *MySQLi & PDO - Manual*. PHP Documentation. https://www.php.net/manual/en/refs.database.php
- W3Schools. (n.d.). *PHP MySQL Insert Data*. W3Schools Online Web Tutorials. https://www.w3schools.com/php/php_mysql_insert.asp
