---
date: 2026-12-27 09:00:00 +0700
title: PHP Numbers Code Challenge
group: PHP TUtorial
sorts: 1
terms: Programming, php, numbers, integer, float
owner: Shofi Naqiyya Zahida
description: Practice using numbers and data type checking functions in PHP.
---
## General
PHP Numbers Code Challenge adalah latihan untuk memahami penggunaan angka dalam PHP melalui beberapa instruksi coding.
## Attributes

### 1. Integer dan Float
PHP memiliki dua jenis angka, yaitu `integer` untuk bilangan bulat dan `float` untuk bilangan desimal.
### 2. is_int()
Fungsi `is_int()` digunakan untuk memeriksa apakah suatu nilai termasuk `integer`. Hasilnya berupa `true` atau `false`.

### 3. var_dump()
Fungsi `var_dump()` digunakan untuk menampilkan tipe data dan nilai suatu variabel.
### 4. intval()
Fungsi `intval()` digunakan untuk mengubah nilai menjadi `integer.` Angka di belakang desimal akan dihilangkan.
## Example
### 1. Contoh Code Challenge
Instruksi:
```
1. Buat $a dengan nilai 5 dan $b dengan nilai 5.34.
2. Periksa apakah $a termasuk integer menggunakan is_int() dan var_dump().
3. Tampilkan hasil perubahan $b menjadi integer menggunakan intval() dan echo.
```
Hasil:
```
<?php
$a = 5;
$b = 5.34;

var_dump(is_int($a));
echo intval($b);
?>
```
Output:
```
bool(true)
5
```
### 2. Memeriksa Integer

Buat variabel $angka bernilai 10, lalu periksa tipe datanya.
```
<?php
$angka = 10;

var_dump(is_int($angka));
?>
```
Output:
```
bool(true)
```
### 3. Memeriksa Float
Buat variabel $nilai bernilai 7.25, lalu periksa apakah termasuk integer.
```
<?php
$nilai = 7.25;

var_dump(is_int($nilai));
?>
```
Output:
```
bool(false)
```
### 4. Mengubah Float Menjadi Integer
Buat variabel $harga bernilai 19.85, lalu ubah menjadi integer.
```
<?php
$harga = 19.85;

echo intval($harga);
?>
```

Output:
```
19
```
### 5. Memeriksa dan Mengubah Angka
Buat $x bernilai 15 dan $y bernilai 8.75. Periksa tipe $y, lalu tampilkan nilainya sebagai integer.
```
<?php
$x = 15;
$y = 8.75;

var_dump(is_int($y));
echo intval($y);
?>
```
Output:
```
bool(false)
8
```
## Security and Privacy
PHP Numbers Code Challenge tidak secara khusus membahas keamanan dan privasi. Namun, pemeriksaan tipe data dapat membantu memastikan nilai yang diproses sesuai dengan kebutuhan program. Validasi input tetap diperlukan apabila angka berasal dari pengguna untuk menghindari data yang tidak sesuai.
## Technical Summary
Fungsi `is_int()` memeriksa tipe `integer`, `var_dump()` menampilkan tipe data dan nilainya, sedangkan `intval()` mengubah nilai menjadi `integer.`
## Spesifications
Spesifikasi teknologi yang digunakan meliputi:

- Programming Language: PHP.
- Data Types: Integer dan Float.
- Type Checking: Menggunakan fungsi `is_int()`.
- Value Inspection: Menggunakan fungsi `var_dump()`.
- Type Conversion: Menggunakan fungsi `intval()`.
- Output: Menggunakan perintah `echo` dan `var_dump()`.
## Compability
| Component | Compatibility |
|:---|:---|
| PHP | Mendukung penggunaan tipe data integer dan float. |
| PHP Integer | Digunakan untuk menyimpan bilangan bulat. |
| PHP Float | Digunakan untuk menyimpan bilangan desimal. |
| is_int() | Merupakan fungsi bawaan PHP untuk memeriksa tipe integer. |
| var_dump() | Digunakan untuk menampilkan informasi tipe dan nilai variabel. |
| intval() | Digunakan untuk mengubah nilai menjadi integer. |
| PHP CLI | Dapat digunakan untuk menjalankan contoh program PHP melalui terminal. |
| Web Server | Dapat dijalankan melalui server yang mendukung PHP. |

## Reference
W3Schools. (n.d.). _PHP numbers code challenge._ [W3schools](https://www.w3schools.com/php/php_challenges_numbers.asp)
