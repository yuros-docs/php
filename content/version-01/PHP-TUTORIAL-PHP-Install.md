---
date: 2026-12-29T09:29:00+07:00
title: "PHP Installation"
group: "PHP Tutorial"
sorts: 33
terms: "programming"
owner: "Kayla Muthmainnah"
description: "Translation and documentation on how to set up a development environment and install PHP"
---

## General
PHP adalah bahasa scripting sisi server (server-side). Untuk mulai menggunakan PHP, Anda memiliki dua pilihan:
1. Menggunakan layanan web host yang mendukung PHP dan MySQL.
2. Menginstal server web di komputer lokal, lalu menginstal PHP dan basis data (seperti MySQL).

Cara termudah untuk menginstal PHP secara lokal adalah dengan menggunakan paket all-in-one seperti XAMPP, WAMP, atau MAMP, yang sudah mencakup server web Apache, PHP, dan MySQL sekaligus. 

## Attribute

| Perintah / Komponen    | Deskripsi                                                  |
|------------------------|------------------------------------------------------------|
| php -v	               | Untuk memeriksa versi PHP yang terinstal melalui terminal  |
| php -S localhost:8000	 | Untuk menjalankan server web bawaan PHP secara lokal       |
| <?php ... ?>           | Tag pembuka dan penutup skrip PHP                          |
| .php	                 | Ekstensi file skrip PHP                                    |

## Example

### code snippet 1

Skrip PHP pertama ("My first PHP script!"):

```php
<!DOCTYPE html>
<html>
<body>
<?php
  echo "My first PHP script!";
?>
</body>
</html>
```

### code snippet 2

Mengecek versi PHP di terminal/Command Prompt:

```bash
php -v
```

### code snippet 3

Menjalankan built-in web server PHP di komputer lokal:

```bash
php -S localhost:8000
```

### code snippet 4

Menampilkan informasi konfigurasi PHP menggunakan phpinfo():

```php
<?php
  phpinfo();
?>
```

### code snippet 5

Menggabungkan variabel PHP dengan output teks:

```php
<?php
  $txt = "PHP";
  echo "Saya suka $txt!";
?>
```

## Security and Privacy
Jangan biarkan file yang memanggil phpinfo() dapat diakses publik di server produksi. Penyerang bisa membaca konfigurasi, jalur sistem, dan variabel lingkungan server Anda.

## Technical Summary
- Server menjalankan kode PHP, lalu mengirim hasilnya ke browser, umumnya berupa HTML.

## Specifications
- Bahasa: PHP 8.x
- Ekstensi File: .php

## Compatibility 

| Teknologi / OS         |  Status Kompatibilitas | Keterangan                                          |
|------------------------|------------------------|-----------------------------------------------------|
| Windows / macOS / Linux| Kompatibel penuh       | Dapat diinstal via XAMPP, MAMP, atau package manager|

## Reference
W3Schools. (2026). PHP Installation. W3Schools. https://www.w3schools.com/php/php_install.asp
