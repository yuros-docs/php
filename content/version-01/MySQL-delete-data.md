---
date: 2026-12-28T20:12:00+07:00
title: "Basis Data PHP MySQL (PHP MySQL Database)"
group: "PHP"
sorts: 5
terms: "PHP, MySQL, database, basis data, MySQLi, SQL, SELECT, INSERT, koneksi database"
owner: "Maulana Malik Ibrahim"
description: "Dokumentasi dasar penggunaan MySQL bersama PHP, mulai dari konsep basis data relasional, koneksi menggunakan MySQLi, menjalankan kueri SQL, membaca hasil, hingga menutup koneksi."
---

# Basis Data PHP MySQL (*PHP MySQL Database*)

MySQL adalah sistem manajemen basis data relasional (*Relational Database Management System* atau RDBMS) yang menggunakan bahasa SQL (*Structured Query Language*) untuk mengelola data.

MySQL sering digunakan bersama PHP untuk membangun aplikasi web yang membutuhkan penyimpanan dan pengolahan data. Contohnya adalah aplikasi toko online, sistem perpustakaan, sistem informasi mahasiswa, dan aplikasi administrasi.

Data dalam MySQL disimpan dalam tabel yang terdiri dari baris (*rows*) dan kolom (*columns*). Contoh tabel yang sering digunakan antara lain `Employees`, `Products`, `Customers`, dan `Orders`.

PHP dapat berkomunikasi dengan MySQL menggunakan beberapa pilihan, seperti MySQLi dan PDO.

## General

### 1. Mengenal MySQL

MySQL merupakan sistem basis data relasional yang mengatur informasi dalam bentuk tabel. Setiap tabel memiliki kolom untuk menentukan jenis informasi dan baris untuk menyimpan setiap data.

Contoh tabel `Employees`:

| EmployeeID | FirstName | LastName | Department |
|---|---|---|---|
| 1 | Andi | Wijaya | IT |
| 2 | Rina | Putri | Finance |
| 3 | Budi | Santoso | HR |

Pada tabel tersebut:
- Kolom `EmployeeID` menyimpan identitas karyawan.
- Kolom `FirstName` menyimpan nama depan.
- Kolom `LastName` menyimpan nama belakang.
- Kolom `Department` menyimpan bagian atau departemen.
- Setiap baris mewakili satu data karyawan.

MySQL menggunakan SQL untuk melakukan operasi terhadap data, seperti menambahkan, membaca, mengubah, dan menghapus informasi.

### 2. Menghubungkan PHP dengan MySQL

PHP dapat terhubung ke MySQL menggunakan ekstensi MySQLi.

MySQLi merupakan singkatan dari *MySQL Improved*. Ekstensi ini menyediakan fungsi untuk membuat koneksi, menjalankan kueri, mengambil hasil, dan mengelola transaksi.

Contoh koneksi dasar:

```php
<?php
$servername = "localhost";
$username = "root";
$password = "";
$database = "toko";

$conn = new mysqli($servername, $username, $password, $database);

if ($conn->connect_error) {
    die("Koneksi gagal: " . $conn->connect_error);
}

echo "Koneksi berhasil";
?>
```

Penjelasan:
- `$servername` menentukan alamat server MySQL.
- `$username` berisi nama pengguna database.
- `$password` berisi kata sandi pengguna database.
- `$database` menentukan database yang ingin digunakan.
- `new mysqli()` membuat koneksi ke server MySQL.
- `connect_error` digunakan untuk memeriksa apakah koneksi mengalami kesalahan.

Nilai `localhost`, `root`, dan kata sandi kosong pada contoh hanya merupakan konfigurasi lingkungan pengembangan tertentu. Pada server sebenarnya, gunakan akun database khusus dengan hak akses yang sesuai.

### 3. Menjalankan Kueri SQL

Setelah koneksi berhasil dibuat, PHP dapat menjalankan perintah SQL menggunakan metode `query()`.

Salah satu perintah SQL yang umum digunakan adalah `SELECT`, yaitu untuk mengambil data dari tabel.

Contoh:

```php
<?php
$sql = "SELECT LastName FROM Employees";

$result = $conn->query($sql);
?>
```

Keterangan:
- `SELECT` menentukan data yang ingin diambil.
- `LastName` merupakan nama kolom yang dipilih.
- `FROM Employees` menentukan tabel sumber data.
- `$conn->query($sql)` menjalankan kueri pada database.

Kueri tersebut mengambil seluruh nilai pada kolom `LastName` dari tabel `Employees`.

### 4. Mengambil Hasil Kueri

Kueri `SELECT` menghasilkan objek hasil yang dapat dibaca menggunakan metode seperti `fetch_assoc()`.

Metode `fetch_assoc()` mengambil satu baris hasil dalam bentuk array asosiatif. Nama kolom digunakan sebagai kunci array.

Contoh:

```php
<?php
$result = $conn->query("SELECT LastName FROM Employees");

while ($row = $result->fetch_assoc()) {
    echo $row["LastName"] . "<br>";
}
?>
```

Misalnya tabel `Employees` berisi:

| LastName |
|---|
| Wijaya |
| Putri |

Output:

```text
Wijaya
Putri
```

Perulangan `while` digunakan untuk membaca hasil satu per satu sampai seluruh baris selesai diproses.

### 5. Menambahkan Data dengan `INSERT`

Perintah `INSERT` digunakan untuk memasukkan data baru ke dalam tabel.

Contoh:

```php
<?php
$sql = "INSERT INTO Customers (Name) VALUES ('Rina')";

if ($conn->query($sql) === TRUE) {
    echo "Data berhasil ditambahkan";
} else {
    echo "Error: " . $conn->error;
}
?>
```

Penjelasan:
- `INSERT INTO Customers` menentukan tabel tujuan.
- `(Name)` menentukan kolom yang akan diisi.
- `VALUES ('Rina')` menentukan nilai yang dimasukkan.
- `query()` menjalankan perintah SQL.
- Hasil pemeriksaan digunakan untuk mengetahui apakah operasi berhasil.

Untuk aplikasi yang menerima input pengguna, gunakan *prepared statement* agar nilai input tidak langsung digabungkan ke dalam teks SQL.

### 6. Menggunakan Prepared Statement

*Prepared statement* adalah cara menjalankan kueri dengan parameter terpisah dari struktur SQL.

Cara ini membantu mencegah SQL injection, yaitu serangan yang memanfaatkan input untuk mengubah maksud suatu kueri SQL.

Contoh:

```php
<?php
$stmt = $conn->prepare(
    "INSERT INTO Customers (Name) VALUES (?)"
);

$name = "Rina";

$stmt->bind_param("s", $name);

if ($stmt->execute()) {
    echo "Data berhasil ditambahkan";
}

$stmt->close();
?>
```

Penjelasan:
- `prepare()` menyiapkan perintah SQL.
- Tanda `?` merupakan tempat parameter.
- `bind_param("s", $name)` menghubungkan parameter dengan variabel.
- Huruf `s` menunjukkan bahwa parameter bertipe string.
- `execute()` menjalankan perintah yang telah disiapkan.
- `close()` menutup statement setelah selesai digunakan.

Prepared statement sebaiknya digunakan untuk kueri yang memasukkan nilai dari pengguna.

### 7. Menutup Koneksi Database

Setelah semua operasi database selesai, koneksi dapat ditutup menggunakan metode `close()`.

Contoh:

```php
<?php
$conn->close();
?>
```

Menutup koneksi membantu membebaskan sumber daya yang digunakan oleh aplikasi.

PHP juga biasanya menutup koneksi database secara otomatis ketika proses skrip berakhir. Meskipun demikian, menutup koneksi secara eksplisit dapat membantu memperjelas pengelolaan sumber daya program.

## Attributes

Bagian ini merangkum komponen dan metode penting dalam penggunaan PHP bersama MySQL.

### 1. Komponen Koneksi

| Komponen | Keterangan |
|---|---|
| `localhost` | Alamat server database lokal. |
| `$servername` | Variabel untuk menyimpan alamat server. |
| `$username` | Nama pengguna database. |
| `$password` | Kata sandi pengguna database. |
| `$database` | Nama database yang digunakan. |
| `$conn` | Objek koneksi MySQLi. |
| `new mysqli()` | Membuat koneksi ke server MySQL. |

### 2. Metode MySQLi

| Metode atau Properti | Kegunaan |
|---|---|
| `connect_error` | Menampilkan informasi kesalahan koneksi. |
| `query()` | Menjalankan kueri SQL. |
| `prepare()` | Menyiapkan prepared statement. |
| `bind_param()` | Menghubungkan parameter ke statement. |
| `execute()` | Menjalankan prepared statement. |
| `fetch_assoc()` | Mengambil satu baris hasil sebagai array asosiatif. |
| `close()` | Menutup koneksi atau statement. |
| `error` | Menyediakan informasi kesalahan operasi. |

### 3. Perintah SQL Dasar

| Perintah | Kegunaan |
|---|---|
| `SELECT` | Mengambil data dari tabel. |
| `INSERT` | Menambahkan data baru. |
| `UPDATE` | Mengubah data yang sudah ada. |
| `DELETE` | Menghapus data. |
| `CREATE DATABASE` | Membuat database baru. |
| `CREATE TABLE` | Membuat tabel baru. |
| `DROP TABLE` | Menghapus tabel. |

### 4. Jenis Operasi Database

| Operasi | Contoh | Keterangan |
|---|---|---|
| Membaca | `SELECT * FROM Employees` | Mengambil seluruh kolom dari tabel. |
| Menambahkan | `INSERT INTO Customers ...` | Memasukkan data baru. |
| Mengubah | `UPDATE Employees SET ...` | Memperbarui data. |
| Menghapus | `DELETE FROM Employees ...` | Menghapus data tertentu. |

## Example

### 1. Membuat Koneksi MySQLi Dasar

Contoh ini membuat koneksi PHP ke database MySQL bernama `toko`, kemudian memeriksa apakah koneksi berhasil.

```php
<?php
$conn = @new mysqli("localhost", "root", "", "toko");

echo $conn->connect_error ? "Gagal" : "Terhubung";
?>
```

Output:

```text
Terhubung
```

**Penjelasan:**
- `new mysqli()` membuat koneksi ke database.
- `localhost` menunjukkan server lokal.
- `root` merupakan nama pengguna pada contoh.
- `toko` merupakan nama database.
- `connect_error` memeriksa kesalahan koneksi.
- Operator `@` menekan pesan peringatan dari ekspresi tersebut. Dalam aplikasi sebenarnya, lebih baik tangani kesalahan secara eksplisit daripada menyembunyikannya.

Output `Terhubung` hanya muncul jika server MySQL aktif, database tersedia, dan informasi koneksi benar.

### 2. Membuat Kueri `SELECT` Kolom

Contoh ini membuat perintah SQL untuk mengambil kolom `LastName` dari tabel `Employees`.

```php
<?php
$sql = "SELECT LastName FROM Employees";

echo $sql;
?>
```

Output:

```text
SELECT LastName FROM Employees
```

**Penjelasan:**
- Variabel `$sql` menyimpan perintah SQL.
- `SELECT` digunakan untuk mengambil data.
- `LastName` merupakan kolom yang ingin ditampilkan.
- `Employees` merupakan tabel sumber data.
- `echo` menampilkan teks kueri, bukan menjalankannya pada database.

### 3. Simulasi Membaca Baris Hasil

Contoh ini menggunakan array PHP untuk menyimulasikan data hasil kueri database.

```php
<?php
$rows = [
    ["LastName" => "Wijaya"],
    ["LastName" => "Putri"]
];

echo $rows[0]["LastName"];
?>
```

Output:

```text
Wijaya
```

**Penjelasan:**
- `$rows` merupakan array yang berisi dua data.
- Setiap elemen memiliki kunci `LastName`.
- `$rows[0]` mengambil data pertama.
- `["LastName"]` mengambil nilai nama belakang dari data tersebut.
- Contoh ini hanya simulasi array PHP, bukan hasil koneksi MySQL sungguhan.

### 4. Membuat Kueri `INSERT` Singkat

Contoh ini membuat perintah SQL untuk memasukkan nama pelanggan baru ke dalam tabel `Customers`.

```php
<?php
$sql = "INSERT INTO Customers (Name) VALUES ('Rina')";

echo substr($sql, 0, 21);
?>
```

Output:

```text
INSERT INTO Customers
```

**Penjelasan:**
- `INSERT INTO` merupakan perintah untuk menambahkan data.
- `Customers` adalah nama tabel tujuan.
- `Name` merupakan kolom yang akan diisi.
- `VALUES ('Rina')` merupakan nilai yang dimasukkan.
- `substr()` mengambil sebagian teks dari variabel `$sql`.
- Contoh ini hanya menampilkan potongan teks kueri, bukan menjalankan operasi penambahan data.

### 5. Menutup Koneksi

Contoh ini menyimulasikan perubahan status koneksi dari aktif menjadi ditutup.

```php
<?php
$open = true;

$open = false;

echo $open ? "Aktif" : "Ditutup";
?>
```

Output:

```text
Ditutup
```

**Penjelasan:**
- `$open = true` menyatakan status awal aktif dalam simulasi.
- `$open = false` mengubah status menjadi tidak aktif.
- Operator ternary memilih teks berdasarkan nilai variabel.
- Contoh ini hanya simulasi logika status, bukan proses penutupan koneksi MySQL yang sebenarnya.
- Untuk menutup koneksi MySQLi, gunakan `$conn->close()`.

## Security and Privacy

Penggunaan PHP dan MySQL perlu memperhatikan keamanan karena database dapat menyimpan informasi penting, seperti identitas pengguna, data pelanggan, dan informasi transaksi.

Beberapa hal yang perlu diperhatikan:

1. **Gunakan prepared statement:** Hindari menggabungkan input pengguna secara langsung ke dalam kueri SQL.
2. **Cegah SQL injection:** Gunakan parameter pada `prepare()` dan `bind_param()` untuk memisahkan data dari struktur kueri.
3. **Batasi hak akses:** Gunakan akun database khusus aplikasi dengan hak akses minimum yang diperlukan. Hindari menggunakan akun `root` pada aplikasi produksi.
4. **Jangan tampilkan informasi sensitif:** Pesan kesalahan database yang terlalu lengkap sebaiknya dicatat di log server, bukan ditampilkan kepada pengguna.
5. **Lindungi kredensial:** Simpan informasi koneksi di konfigurasi server yang tidak dapat diakses publik.
6. **Validasi input:** Periksa tipe, panjang, dan format data sebelum digunakan.
7. **Gunakan koneksi terenkripsi:** Untuk komunikasi melalui jaringan yang tidak tepercaya, konfigurasi TLS/SSL pada koneksi database.
8. **Kelola hak akses database:** Pastikan pengguna aplikasi hanya dapat membaca atau mengubah data yang memang diperlukan.

## Technical Summary

PHP dan MySQL dapat bekerja bersama untuk membangun aplikasi yang membutuhkan penyimpanan data terstruktur.

| Konsep | Komponen | Kegunaan |
|---|---|---|
| Sistem database | MySQL | Menyimpan dan mengelola data relasional. |
| Koneksi | `new mysqli()` | Menghubungkan PHP dengan MySQL. |
| Pemeriksaan koneksi | `connect_error` | Memeriksa kesalahan koneksi. |
| Membaca data | `SELECT` | Mengambil data dari tabel. |
| Menjalankan kueri | `query()` | Menjalankan perintah SQL. |
| Membaca hasil | `fetch_assoc()` | Mengambil baris hasil dalam bentuk array asosiatif. |
| Menambahkan data | `INSERT` | Memasukkan data baru. |
| Keamanan kueri | `prepare()` dan `bind_param()` | Menjalankan kueri dengan parameter. |
| Menutup koneksi | `close()` | Menutup koneksi database. |

Hal penting yang perlu diingat:
- MySQL merupakan sistem manajemen basis data relasional.
- PHP dapat terhubung dengan MySQL menggunakan MySQLi atau PDO.
- SQL digunakan untuk membaca dan mengelola data.
- `SELECT` digunakan untuk mengambil data.
- `INSERT` digunakan untuk menambahkan data.
- `fetch_assoc()` digunakan untuk membaca hasil kueri dalam bentuk array asosiatif.
- Prepared statement membantu melindungi aplikasi dari SQL injection.
- `close()` digunakan untuk menutup koneksi setelah selesai.

## Specifications

- **Bahasa pemrograman:** PHP.
- **Sistem basis data:** MySQL.
- **Model database:** Relasional (RDBMS).
- **Bahasa kueri:** SQL.
- **Ekstensi koneksi:** MySQLi atau PDO.
- **Jenis koneksi:** Lokal maupun melalui jaringan.
- **Format penyimpanan:** Tabel yang terdiri dari baris dan kolom.
- **Operasi utama:** Create, Read, Update, dan Delete (CRUD).
- **Metode koneksi:** `new mysqli()` atau objek PDO.
- **Keamanan kueri:** Prepared statement.
- **Pengelolaan sumber daya:** Menutup koneksi setelah operasi selesai.

## Compatibility

| Komponen | Keterangan |
|---|---|
| PHP | Mendukung penggunaan MySQL melalui ekstensi yang sesuai. |
| MySQLi | Ekstensi PHP khusus untuk MySQL dan MySQL-compatible database tertentu. |
| PDO | Antarmuka akses database PHP yang mendukung berbagai sistem database. |
| MySQL Server | Server database yang menerima koneksi dan menjalankan kueri SQL. |
| MariaDB | Sistem database yang kompatibel dengan banyak penggunaan MySQL, tetapi kompatibilitas fitur perlu diperiksa. |
| MySQL Workbench | Aplikasi untuk mengelola dan merancang database MySQL. |
| phpMyAdmin | Aplikasi berbasis web untuk mengelola database MySQL dan MariaDB. |

Catatan:
- Ekstensi MySQLi harus tersedia dan diaktifkan pada instalasi PHP.
- Server MySQL harus berjalan agar koneksi berhasil.
- Versi PHP, MySQL, dan MariaDB dapat memengaruhi ketersediaan fitur tertentu.
- MySQLi hanya digunakan untuk MySQL dan database yang kompatibel, sedangkan PDO mendukung berbagai jenis database melalui driver masing-masing.

## Reference

W3Schools. (n.d.). W3Schools online web tutorials. https://www.w3schools.com
