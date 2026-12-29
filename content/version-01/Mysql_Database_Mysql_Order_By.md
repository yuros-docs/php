---
date: 2026-12-29T21:25:00+07:00
title: MySQL ORDER BY
group: mysql
sorts: 121
terms: programing
owner: Ammadhita Aurelia Putri
description: An explanation of how to use the ORDER BY clause to sort data from a MySQL table in either ascending or descending order using PHP.
---

## General

`ORDER BY` merupakan klausa SQL yang digunakan untuk mengurutkan hasil data yang diperoleh dari sebuah tabel database MySQL. Pengurutan data dapat dilakukan berdasarkan satu atau beberapa kolom sesuai kebutuhan.

Secara default, `ORDER BY` mengurutkan data dalam urutan menaik (*ascending*). Jika ingin mengurutkan data dari nilai terbesar ke terkecil atau dari urutan akhir ke awal, kita dapat menggunakan kata kunci `DESC`.

Terdapat dua jenis pengurutan yang dapat digunakan:

1. **ASC (Ascending)**: Mengurutkan data dari nilai terkecil ke terbesar atau berdasarkan urutan alfabet dari A sampai Z. Pengurutan ini merupakan pengaturan default sehingga kata kunci `ASC` dapat ditulis maupun tidak.
2. **DESC (Descending)**: Mengurutkan data dari nilai terbesar ke terkecil atau berdasarkan urutan alfabet dari Z sampai A.

### Sintaks ORDER BY

Bentuk dasar penulisan klausa `ORDER BY` adalah sebagai berikut:

```sql
SELECT column_name(s)
FROM table_name
ORDER BY column_name(s) ASC|DESC;
```

Keterangan:

- `SELECT` digunakan untuk menentukan kolom yang ingin ditampilkan.
- `FROM` menunjukkan tabel tempat data diambil.
- `ORDER BY` digunakan untuk menentukan kolom yang menjadi dasar pengurutan.
- `ASC` digunakan untuk pengurutan menaik.
- `DESC` digunakan untuk pengurutan menurun.

## Attribute

Dalam materi ini, bagian utama yang digunakan adalah klausa dan kata kunci SQL berikut:

| Komponen | Fungsi |
|---|---|
| `SELECT` | Memilih kolom yang ingin diambil dari tabel. |
| `FROM` | Menentukan tabel sumber data. |
| `ORDER BY` | Mengurutkan hasil data berdasarkan kolom tertentu. |
| `ASC` | Mengurutkan data secara menaik. |
| `DESC` | Mengurutkan data secara menurun. |

Pada PHP, perintah SQL tersebut dapat dijalankan menggunakan MySQLi dengan pendekatan berorientasi objek (*object-oriented*) maupun prosedural (*procedural*). Selain itu, PHP juga dapat menggunakan PDO untuk menjalankan query dan menampilkan hasilnya.

## Example

Untuk contoh berikut, digunakan tabel `MyGuests` dengan kolom `id`, `firstname`, dan `lastname`. Data contoh yang diasumsikan tersedia adalah:

| id | firstname | lastname |
|---|---|---|
| 1 | John | Doe |
| 2 | Jane | Smith |
| 3 | Peter | Jones |

### Code Snippet 1 – Mengurutkan Data Berdasarkan Nama Belakang

Contoh ini menggunakan `ORDER BY lastname` untuk mengurutkan data berdasarkan kolom nama belakang. Karena tidak mencantumkan `ASC` atau `DESC`, data secara otomatis diurutkan secara menaik.

```php
<?php
$conn = new mysqli("localhost", "username", "password", "myDB");

if ($conn->connect_error) {
    die("Connection failed: " . $conn->connect_error);
}

$sql = "SELECT id, firstname, lastname
        FROM MyGuests
        ORDER BY lastname";

$result = $conn->query($sql);

while ($row = $result->fetch_assoc()) {
    echo $row["firstname"] . " " . $row["lastname"] . "<br>";
}

$conn->close();
?>
```

**Output:**

```text
John Doe
Peter Jones
Jane Smith
```

### Code Snippet 2 – Mengurutkan Data Secara Menurun

Contoh ini menggunakan kata kunci `DESC` untuk mengurutkan nama belakang dari urutan alfabet akhir menuju awal.

```php
<?php
$conn = new mysqli("localhost", "username", "password", "myDB");

if ($conn->connect_error) {
    die("Connection failed: " . $conn->connect_error);
}

$sql = "SELECT id, firstname, lastname
        FROM MyGuests
        ORDER BY lastname DESC";

$result = $conn->query($sql);

while ($row = $result->fetch_assoc()) {
    echo $row["firstname"] . " " . $row["lastname"] . "<br>";
}

$conn->close();
?>
```

**Output:**

```text
Jane Smith
Peter Jones
John Doe
```

### Code Snippet 3 – Mengurutkan Data Secara Menaik dengan ASC

Contoh ini menggunakan `ASC` untuk mengurutkan nama belakang dari alfabet A sampai Z. Hasilnya sama seperti pengurutan default, tetapi kata kunci `ASC` ditulis secara langsung.

```php
<?php
$conn = new mysqli("localhost", "username", "password", "myDB");

if ($conn->connect_error) {
    die("Connection failed: " . $conn->connect_error);
}

$sql = "SELECT id, firstname, lastname
        FROM MyGuests
        ORDER BY lastname ASC";

$result = $conn->query($sql);

while ($row = $result->fetch_assoc()) {
    echo $row["lastname"] . "<br>";
}

$conn->close();
?>
```

**Output:**

```text
Doe
Jones
Smith
```

### Code Snippet 4 – Mengurutkan Data Menggunakan MySQLi Prosedural

Selain pendekatan berorientasi objek, pengurutan data juga dapat dilakukan menggunakan MySQLi prosedural. Contoh ini mengambil data dari tabel `MyGuests` dan mengurutkannya berdasarkan nama belakang.

```php
<?php
$conn = mysqli_connect("localhost", "username", "password", "myDB");

if (!$conn) {
    die("Connection failed: " . mysqli_connect_error());
}

$sql = "SELECT id, firstname, lastname
        FROM MyGuests
        ORDER BY lastname";

$result = mysqli_query($conn, $sql);

if (mysqli_num_rows($result) > 0) {
    while ($row = mysqli_fetch_assoc($result)) {
        echo $row["id"] . " - "
            . $row["firstname"] . " "
            . $row["lastname"] . "<br>";
    }
} else {
    echo "0 results";
}

mysqli_close($conn);
?>
```

**Output:**

```text
1 - John Doe
3 - Peter Jones
2 - Jane Smith
```

### Code Snippet 5 – Menampilkan Hasil Pengurutan dalam Tabel HTML Menggunakan PDO

Contoh ini menggunakan PDO untuk mengambil data dari tabel `MyGuests`. Data diurutkan berdasarkan nama belakang, kemudian ditampilkan dalam bentuk tabel HTML.

```php
<?php
$servername = "localhost";
$username = "username";
$password = "password";
$dbname = "myDB";

try {
    $conn = new PDO(
        "mysql:host=$servername;dbname=$dbname",
        $username,
        $password
    );

    $conn->setAttribute(
        PDO::ATTR_ERRMODE,
        PDO::ERRMODE_EXCEPTION
    );

    $sql = "SELECT id, firstname, lastname
            FROM MyGuests
            ORDER BY lastname";

    $result = $conn->query($sql);

    if ($result->rowCount() > 0) {
        echo "<table border='1'>";
        echo "<tr><th>ID</th><th>Firstname</th><th>Lastname</th></tr>";

        while ($row = $result->fetch()) {
            echo "<tr>";
            echo "<td>" . $row["id"] . "</td>";
            echo "<td>" . $row["firstname"] . "</td>";
            echo "<td>" . $row["lastname"] . "</td>";
            echo "</tr>";
        }

        echo "</table>";
    } else {
        echo "No records found.";
    }

} catch (PDOException $e) {
    echo "Error: " . $e->getMessage();
}

$conn = null;
?>
```

**Output:**

| ID | Firstname | Lastname |
|---|---|---|
| 1 | John | Doe |
| 3 | Peter | Jones |
| 2 | Jane | Smith |

## Security and Privacy

Dalam menjalankan query pengurutan data, informasi koneksi database seperti nama pengguna dan kata sandi perlu dijaga agar tidak diketahui oleh pihak yang tidak berwenang.

## Technical Summary

`ORDER BY` merupakan klausa SQL yang digunakan untuk mengurutkan hasil pengambilan data dari tabel MySQL. Pengurutan secara menaik menggunakan `ASC` dan menjadi pengaturan default, sedangkan pengurutan secara menurun menggunakan `DESC`. Dalam PHP, query tersebut dapat dijalankan melalui MySQLi berorientasi objek, MySQLi prosedural, maupun PDO. Hasil pengurutan dapat diproses dan ditampilkan dalam bentuk teks atau tabel HTML.

## Spesifications

| Keterangan | Penjelasan |
|---|---|
| Materi | MySQL ORDER BY |
| Bahasa pemrograman | PHP |
| Database | MySQL |
| Fungsi utama | Mengurutkan hasil data dari tabel |
| Pengurutan menaik | `ASC` |
| Pengurutan menurun | `DESC` |
| Pengaturan default | Ascending |
| Metode koneksi | MySQLi Object-oriented, MySQLi Procedural, dan PDO |
| Tampilan hasil | Teks atau tabel HTML |

## Compability

Klausa `ORDER BY` dapat digunakan dalam query SQL yang dijalankan melalui PHP dengan MySQLi maupun PDO. Kedua metode tersebut dapat digunakan untuk mengambil dan mengurutkan data dari database MySQL, kemudian menampilkan hasilnya kepada pengguna.

## Reference

W3Schools. (n.d.). *PHP MySQL Select Data With ORDER BY Clause*. https://www.w3schools.com/php/php_mysql_select_orderby.asp
