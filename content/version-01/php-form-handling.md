---
date: 2026-12-29T19:49:00+07:00
title: "PHP Form Handling"
group: "PHP"
sorts: 75
terms: "programing"
owner: "Annisa Salsabila"
description: "How PHP forms work to receive user input, send information using the GET and POST methods, and display the data that has been submitted"
---  

## General
PHP menyediakan superglobal `$_GET` dan `$_POST` untuk mengumpulkan data yang diisikan pengguna pada formulir HTML.

## Attribute
Baik GET maupun POST diperlakukan sebagai `$_GET` dan `$_POST`. Ini adalah superglobal, yang berarti bahwa keduanya selalu dapat diakses, terlepas dari cakupannya, keduanya dapat diakses dari fungsi, kelas, atau file apa pun tanpa harus melakukan sesuatu yang khusus.

* $_GET adalah array variabel yang diteruskan ke skrip saat ini melalui parameter kueri URL.

* $_POST adalah larik variabel yang diteruskan ke skrip saat ini melalui metode HTTP POST.

## Example
### Contoh 1
```html
<html>
<body>
<h2>Formulir Pendaftaran</h2>
<form method="POST" action="">
    Nama: <input type="text" name="nama">
    <br><br>
    Email: <input type="email" name="email">
    <br><br>
    <input type="submit" name="kirim" value="Daftar">
</form>
</body>
</html>
```
### Contoh 2
```html
<html>
<body>
<h2>Formulir Pencarian Buku</h2>
<form method="GET" action="">
    Judul Buku: <input type="text" name="buku">
    <br><br>
    <input type="submit" value="Cari">
</form>
</body>
</html>
```
### Contoh 3
```html
<html>
<body>
<h2>Formulir Login</h2>
<form method="POST">
    Username: <input type="text" name="username">
    <br><br>
    Password: <input type="password" name="password">
    <br><br>
    <input type="submit" name="login" value="Masuk">
</form>
</body>
</html>
```
### Contoh 4
```html
<html>
<body>
<h2>Cari Mahasiswa</h2>
<form method="GET">
    Nama: <input type="text" name="nama">
    <input type="submit" value="Cari">
</form>
</body>
</html>
```
### Contoh 5
```html
<html>
<body>
<h2>Cek Harga Buku</h2>
<form method="GET">
    Nama Buku: <input type="text" name="buku">
    <input type="submit" value="Cek Harga">
</form>
</body>
</html>
```
## Security and Privacy
* Data formulir perlu divalidasi untuk melindungi skrip dari kode berbahaya, peretas, dan pengirim spam. Contoh di dokumen ini belum memuat validasi.
* `GET` tidak boleh dipakai untuk mengirim kata sandi atau informasi sensitif lain karena nama dan nilai variabel tampil di URL.
* Pada `POST`, data tidak tampil di URL, tetapi tetap perlu HTTPS agar terenkripsi selama pengiriman.


## Technical Summary
Formulir HTML dengan metode="post":
```html
<html>
<body>

<form action="welcome.php" method="post">
Name: <input type="text" name="name"><br>
E-mail: <input type="text" name="email"><br>
<input type="submit">
</form>

</body>
</html>
```
Saat formulir di atas diisi dan tombol kirim diklik, data formulir akan dikirim untuk diproses ke file PHP bernama "welcome.php". Data formulir dikirim menggunakan metode HTTP POST.
Untuk menampilkan data yang dikirimkan, Pengguna acukup menampilkan semua variabel.
Gunakan `htmlspecialchars()` pada setiap nilai, sehingga HTML dalam input ditampilkan sebagai teks dan bukan dijalankan oleh browser.

## Specifications
| Komponen | Keterangan |
|---|---|
| Bahasa Pemrograman | PHP |
| Konsep Utama | PHP Form Handling |
| Metode Pengiriman Data | HTTP GET dan POST |
| Superglobal GET | `$_GET` |
| Superglobal POST | `$_POST` |
| Jenis Data | Array variabel yang dikirim melalui formulir HTML |
| Metode GET | Mengirim data melalui parameter kueri pada URL. |
| Metode POST | Mengirim data melalui HTTP request body. |
| Atribut Formulir | `method`, `action`, dan `name` |
| Elemen Formulir | `<form>`, `<input>`, dan `<input type="submit">` |
| Fungsi Pengamanan Output | `htmlspecialchars()` |
| Cakupan Superglobal | Dapat diakses dari fungsi, kelas, maupun file PHP. |
| Tujuan Penggunaan | Mengumpulkan, mengirim, dan memproses data yang dimasukkan pengguna melalui formulir HTML. |

## Compability
| Fitur | Kompatibilitas |
|---|---|
| `$_GET` | Didukung oleh PHP untuk menerima data yang dikirim melalui parameter URL. |
| `$_POST` | Didukung oleh PHP untuk menerima data yang dikirim melalui metode HTTP POST. |
| HTTP GET | Dapat digunakan pada formulir HTML dengan atribut `method="GET"`. |
| HTTP POST | Dapat digunakan pada formulir HTML dengan atribut `method="POST"`. |
| HTML Form | Dapat digunakan bersama PHP untuk mengirimkan data formulir ke server. |
| `htmlspecialchars()` | Tersedia sebagai fungsi bawaan PHP untuk mengubah karakter khusus HTML menjadi entitas HTML. |
| Browser Desktop | Dapat digunakan melalui browser modern yang mendukung formulir HTML. |
| Browser Mobile | Dapat digunakan melalui browser mobile yang mendukung formulir HTML. |
| Versi PHP | Didukung oleh berbagai versi PHP yang menyediakan superglobal `$_GET` dan `$_POST`. |

## Reference
* W3Schools. (n.d.). PHP form handling. https://www.w3schools.com/php/php_forms.asp
