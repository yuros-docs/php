---
date: 2026-12-29 09:26:00 +0700
title: "PHP Comments Code Challenge"
group: "PHP"
sorts: 15
terms: "programing"
owner: Ayu Kamila
description: "PHP Comments exercise covering the use of single-line and multi-line comments within program code."
---

## General
Halaman ini berisi latihan interaktif untuk menguji pemahaman tentang komentar dalam PHP. Latihan berfokus pada penggunaan komentar untuk memberikan keterangan pada kode tanpa memengaruhi hasil eksekusi program. Lima contoh berikut dibuat sendiri dengan konsep yang sama, lengkap dengan output-nya.

## Attribute
- Single-line comment //.
- Single-line comment #.
- Multi-line comment /* ... */.
- Komentar pada kode program.
- Menonaktifkan kode menggunakan komentar.

## Example
###  code snipet 1: Komentar menggunakan //
```
<?php
// Menampilkan teks
echo "Hello World!";
?>
```
**Output:** 
```
Hello World!
```

###  code snipet 2: Komentar menggunakan `#`
```
<?php
# Menampilkan nama
echo "Ayu Kamila";
?>
```
**Output:** 
```
Ayu Kamila
```

###  code snipet 3: Komentar multibaris
```
<?php
/*
Program untuk menampilkan
pesan selamat belajar PHP
*/
echo "Belajar PHP";
?>
```
**Output:** 
```
Belajar PHP
```

###  code snipet 4: Komentar di akhir baris
```
<?php
echo "Selamat"; // Komentar pertama
echo " Datang"; # Komentar kedua
?>
```
**Output:** 
```
Selamat Datang
```

###  code snipet 5: Menonaktifkan kode menggunakan komentar
```
<?php
echo "Belajar PHP";

/*
echo "Baris ini tidak ditampilkan";
*/

echo " Setiap Hari";
?>
```
**Output:** 
```
Belajar PHP Setiap Hari
```

## Security and Privacy
Jangan menuliskan informasi rahasia seperti password atau API key di dalam komentar karena kode sumber dapat terekspos apabila server tidak dikonfigurasi dengan benar.

## Technical Summary
Latihan mencakup penggunaan komentar satu baris dan multibaris serta penerapannya untuk memberikan keterangan atau menonaktifkan sementara kode PHP.

## Spesifications
- Bahasa: PHP.
- Jenis komentar: Single-line dan Multi-line.
- Simbol: //, #, /* */.
- Format file: .php.
- Interpreter: PHP.

## Compability
| Teknologi | Dukungan |
|---|---|
| PHP 7 | Didukung |
| PHP 8 | Didukung |
| XAMPP | Didukung |
| Laragon | Didukung |
| Visual Studio Code | Mendukung penulisan kode PHP |

## Reference
- W3Schools. (n.d.). PHP Comments Code Challenge. https://www.w3schools.com/php/php_challenges_comments.asp
