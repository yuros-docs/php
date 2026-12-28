---
date: 2026-12-28T09:00:00+07:00
title: "PHP MySQL Prepared Statements"
group: "MySQL Database"
sorts: 122
terms: "programing"
owner: Leon Razan Armani
description: "Complete guide to PHP MySQL prepared statements in MySQLi and PDO (question mark and named placeholders) for SQL injection prevention, plus 5 verified PHP code examples."
---

## General

**PHP MySQL Prepared Statements** digunakan terutama untuk **mencegah serangan SQL injection** sekaligus **meningkatkan performa** eksekusi kueri dengan cara **memisahkan data dari perintah SQL**.

Cara kerjanya terbagi menjadi dua tahap:
1. **Prepare (Persiapan):** Templat kueri SQL berisi *placeholder* (seperti `INSERT INTO MyGuests VALUES(?, ?, ?)`) dikirim ke server tanpa nilai datanya; server mengurai (*parse*), mengompilasi, dan mengoptimalkan templat kueri tersebut.
2. **Execute (Eksekusi):** Aplikasi mengikat (*bind*) nilai data ke parameter dan basis data menjalankan kuerinya. Templat yang sama dapat dieksekusi berkali-kali dengan nilai berbeda.

Empat keunggulan utama *prepared statements*:
- **Mengurangi waktu *parsing*:** Persiapan kueri cukup dilakukan satu kali meski dieksekusi berulang kali.
- **Meminimalkan *bandwidth*:** Cukup mengirim nilai parameter di setiap eksekusi, bukan seluruh string SQL.
- **Keamanan:** Melindungi dari *SQL injection* karena nilai parameter dikirim lewat protokol terpisah dari struktur perintah SQL.
- **Kode lebih bersih:** Data terpisah rapi dari sintaks SQL.

### Prepared Statements di MySQLi

```php
<?php
$conn = new mysqli("localhost", "username", "password", "myDB");
if ($conn->connect_error) {
  die("Connection failed: " . $conn->connect_error);
}

$sql = "INSERT INTO MyGuests (firstname, lastname, email) VALUES (?, ?, ?)";
if ($stmt = $conn->prepare($sql)) {
  $stmt->bind_param("sss", $firstname, $lastname, $email);

  $firstname = "John"; $lastname = "Doe"; $email = "john@example.com";
  $stmt->execute();

  $firstname = "Mary"; $lastname = "Moe"; $email = "mary@example.com";
  $stmt->execute();

  $firstname = "Julie"; $lastname = "Dooley"; $email = "julie@example.com";
  $stmt->execute();
  echo "New records created successfully";
} else {
  echo "Error: " . $sql . "<br>" . $conn->error;
}

$stmt->close();
$conn->close();
?>
```

Tanda tanya (`?`) menjadi *placeholder*, sedangkan `"sss"` pada `bind_param()` menentukan tipe data masing-masing parameter (tiga buah *string*).

### Prepared Statements di PDO (Argumen `?` dan *Named Arguments*)

Pada **PDO**, *placeholder* dapat berupa tanda tanya (`?`) dengan nilai dikirim langsung ke `$stmt->execute([...])`, atau argumen bernama (`:firstname`, `:lastname`, `:email`) dengan `bindParam()`:

```php
<?php
$conn = new PDO("mysql:host=localhost;dbname=myDB", "username", "password");
$conn->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);

// Gaya 1: Question mark (?)
$stmt = $conn->prepare("INSERT INTO MyGuests (firstname, lastname, email) VALUES (?, ?, ?)");
$stmt->execute(['John', 'Doe', 'john@example.com']);

// Gaya 2: Named arguments (:firstname, :lastname, :email)
$stmt2 = $conn->prepare("INSERT INTO MyGuests (firstname, lastname, email) VALUES (:firstname, :lastname, :email)");
$stmt2->bindParam(':firstname', $firstname, PDO::PARAM_STR);
$stmt2->bindParam(':lastname', $lastname, PDO::PARAM_STR);
$stmt2->bindParam(':email', $email, PDO::PARAM_STR);
$firstname = "Mary"; $lastname = "Moe"; $email = "mary@example.com";
$stmt2->execute();
?>
```

## Attribute

### Kode Tipe Parameter pada `mysqli_stmt::bind_param()`

| Kode Tipe | Tipe Data | Keterangan |
| :--- | :--- | :--- |
| `i` | Integer | Bilangan bulat |
| `d` | Double | Bilangan desimal (*floating point*) |
| `s` | String | Teks |
| `b` | Blob / Binary | Data biner (gambar, PDF, dll.) |

### Konstanta & Metode Utama MySQLi vs PDO

| API | Metode Persiapan & Pengikatan | Gaya Placeholder |
| :--- | :--- | :--- |
| **MySQLi** | `$conn->prepare()`, `$stmt->bind_param()`, `$stmt->execute()`, `$stmt->get_result()`, `$stmt->close()` | Tanda tanya posisional (`?`) |
| **PDO** | `$conn->prepare()`, `$stmt->bindParam()`, `$stmt->execute()`, `$stmt->rowCount()`, `PDO::PARAM_STR`, `PDO::PARAM_INT` | Tanda tanya (`?`) atau argumen bernama (`:nama`) |

## Example

### code snipet 1

**`INSERT` Multi-Tipe Data (`s`, `i`, `d`) dengan MySQLi Prepared Statement**

```php
<?php
$conn = new mysqli("localhost", "root", "", "toko_db");
if ($conn->connect_error) {
  die("Koneksi gagal: " . $conn->connect_error);
}

$sql = "INSERT INTO produk (nama, stok, harga) VALUES (?, ?, ?)";
$stmt = $conn->prepare($sql);
// s = string, i = integer, d = double
$stmt->bind_param("sid", $nama, $stok, $harga);

$nama = "Mouse Wireless"; $stok = 25; $harga = 149500.50;
$stmt->execute();

$nama = "Keyboard Mekanikal"; $stok = 10; $harga = 450000.00;
$stmt->execute();

echo "2 produk berhasil ditambahkan.\n";
$stmt->close();
$conn->close();
?>
```

Output:
```text
2 produk berhasil ditambahkan.
```

### code snipet 2

**`SELECT` Aman Anti-SQL Injection dengan MySQLi**

```php
<?php
$conn = new mysqli("localhost", "root", "", "kampus_db");
if ($conn->connect_error) {
  die("Koneksi gagal: " . $conn->connect_error);
}

// Simulasi input mencurigakan (percobaan SQL Injection)
$cariNim = "' OR '1'='1";

$stmt = $conn->prepare("SELECT nim, nama FROM mahasiswa WHERE nim = ?");
$stmt->bind_param("s", $cariNim);
$stmt->execute();
$result = $stmt->get_result();

if ($result->num_rows > 0) {
  while ($row = $result->fetch_assoc()) {
    echo $row["nim"] . " - " . $row["nama"] . "\n";
  }
} else {
  echo "Data tidak ditemukan (SQL Injection berhasil dicegah).\n";
}

$stmt->close();
$conn->close();
?>
```

Output:
```text
Data tidak ditemukan (SQL Injection berhasil dicegah).
```

### code snipet 3

**`INSERT` Berulang dengan PDO dan Argumen Tanda Tanya (`?`)**

```php
<?php
try {
  $conn = new PDO("mysql:host=localhost;dbname=kampus_db", "root", "");
  $conn->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);

  $stmt = $conn->prepare("INSERT INTO mahasiswa (nim, nama, semester) VALUES (?, ?, ?)");
  $stmt->execute(["240101", "Leon Razan", 4]);
  $stmt->execute(["240102", "Ayu Kamila", 4]);

  echo "Data mahasiswa berhasil disimpan: 2 baris.\n";
} catch (PDOException $e) {
  echo "Error: " . $e->getMessage();
}
$stmt = null;
$conn = null;
?>
```

Output:
```text
Data mahasiswa berhasil disimpan: 2 baris.
```

### code snipet 4

**`UPDATE` Data dengan PDO Named Parameters (`:semester`, `:nim`) dan `bindParam()`**

```php
<?php
try {
  $conn = new PDO("mysql:host=localhost;dbname=kampus_db", "root", "");
  $conn->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);

  $sql = "UPDATE mahasiswa SET semester = :semester WHERE nim = :nim";
  $stmt = $conn->prepare($sql);
  $stmt->bindParam(':semester', $semester, PDO::PARAM_INT);
  $stmt->bindParam(':nim', $nim, PDO::PARAM_STR);

  $nim = "240101";
  $semester = 5;
  $stmt->execute();

  echo "Berhasil memperbarui " . $stmt->rowCount() . " baris untuk NIM $nim.\n";
} catch (PDOException $e) {
  echo "Error: " . $e->getMessage();
}
$stmt = null;
$conn = null;
?>
```

Output:
```text
Berhasil memperbarui 1 baris untuk NIM 240101.
```

### code snipet 5

**`DELETE` Data Secara Aman dengan PDO Named Parameters**

```php
<?php
try {
  $conn = new PDO("mysql:host=localhost;dbname=kampus_db", "root", "");
  $conn->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);

  $stmt = $conn->prepare("DELETE FROM mahasiswa WHERE nim = :nim");
  $stmt->execute([':nim' => '240102']);

  echo "Jumlah data yang dihapus: " . $stmt->rowCount() . " baris.\n";
} catch (PDOException $e) {
  echo "Error: " . $e->getMessage();
}
$stmt = null;
$conn = null;
?>
```

Output:
```text
Jumlah data yang dihapus: 1 baris.
```

## Security and Privacy

- **Pertahanan utama terhadap SQL Injection:** Pastikan templat SQL selalu berupa string statis yang ditulis pengembang—jangan pernah menyambungkan input pengguna ke nama tabel/kolom atau klausa `ORDER BY` tanpa *allowlist*.
- **Tetap lakukan validasi & sanitasi input:** Seperti ditekankan pada catatan materi, data eksternal tetap wajib divalidasi format serta batasannya sebelum dimasukkan ke basis data.
- **Nonaktifkan emulasi PDO & sembunyikan pesan error DB:** Pada produksi, aktifkan *native prepared statements* di PDO (`PDO::ATTR_EMULATE_PREPARES => false`), simpan kredensial DB di *environment variable* (bukan *hardcoded*), dan catat `$e->getMessage()` ke log internal tanpa menampilkannya ke pengguna.

## Technical Summary

*Prepared statements* bekerja melalui protokol biner klien-server MySQL di mana fase kompilasi SQL terpisah dari pengiriman nilai parameter. MySQLi menawarkan performa spesifik MySQL dengan `bind_param()`, sementara PDO menawarkan antarmuka seragam lintas berbagai RDBMS (MySQL, PostgreSQL, SQLite) lengkap dengan *named parameters* dan penanganan error berbasis `PDOException`.

## Spesifications

- **Ekstensi PHP:** `mysqli` (MySQL Improved Extension) dan `PDO` (*PHP Data Objects*) beserta driver `pdo_mysql` / `mysqlnd`.
- **Protokol Basis Data:** MySQL Server Prepared Statements Protocol (`COM_STMT_PREPARE` & `COM_STMT_EXECUTE`).

## Compability

| Teknologi / Database | Dukungan MySQLi Prepared | Dukungan PDO Prepared |
| :--- | :--- | :--- |
| MySQL 5.7+ / 8.x & MariaDB | Penuh | Penuh |
| PostgreSQL / SQLite / SQL Server | Tidak didukung (khusus MySQL) | Penuh (cukup ganti DSN) |
| PHP 7.4 / 8.0 – 8.4+ | Penuh (`mysqli`) | Penuh (`PDO` & `pdo_mysql`) |

## Reference

- W3Schools. (n.d.). *PHP MySQL Prepared Statements*. W3Schools Online Web Tutorials. https://www.w3schools.com/php/php_mysql_prepared_statements.asp
