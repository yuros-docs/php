---
date: 2026-12-28T20:00:00+07:00
title: "PHP Numbers"
group: "PHP"
sorts: 49
terms: "Programing"
owner: "Divania-Choirunnisa"
description: "understanding numeric data types in PHP, including integers, floats, numeric strings, infinity, and NaN, as well as functions for checking and handling numeric values.."
---

## General
### Jenis Angka dalam PHP
PHP memiliki tiga jenis data numerik utama, yaitu:
- Integer: bilangan bulat tanpa angka desimal.
- Float: bilangan yang memiliki angka desimal atau menggunakan bentuk eksponensial.
- Numeric Strings: teks yang berisi angka.
PHP juga memiliki dua jenis data lain yang berkaitan dengan angka, yaitu Infinity dan NaN.
**Contoh:**
```
$a = 5;
$b = 5.34;
$c = "25";
```
Untuk memeriksa tipe data suatu variabel, PHP menyediakan fungsi var_dump().
**Contoh:**
```
var_dump($a);
var_dump($b);
var_dump($c);
```
### Fungsi is_int()
Fungsi `is_int()`  digunakan untuk memeriksa apakah tipe data suatu variabel merupakan integer. Integer adalah bilangan tanpa bagian desimal, baik positif maupun negatif.
**Contoh:**
```
$x = 5985;
var_dump(is_int($x));

$y = 59.85;
var_dump(is_int($y));
```
Integer memiliki batas nilai yang berbeda pada sistem 32-bit dan 64-bit. PHP menyediakan konstanta PHP_INT_MAX, PHP_INT_MIN, dan PHP_INT_SIZE untuk mengetahui batas serta ukuran integer.

### Fungsi is_float()
Fungsi is_float() digunakan untuk memeriksa apakah tipe data suatu variabel merupakan float. Float mencakup bilangan desimal maupun bilangan dalam bentuk eksponensial.
```
$x = 10.365;
var_dump(is_float($x));
```
PHP menyediakan konstanta: `PHP_FLOAT_MAX`, `PHP_FLOAT_MIN`, `PHP_FLOAT_DIG`, dan `PHP_FLOAT_EPSILON` untuk informasi mengenai nilai dan ketelitian float

### Infinity dalam PHP 
PHP menyediakan fungsi `is_finite()` untuk memeriksa apakah suatu nilai bersifat terbatas dan fungsi `is_infinite()` untuk memeriksa apakah suatu nilai bersifat tak terhingga.  
**Contoh:** 
```
$x = 1.9e411;
var_dump(is_infinite($x));
```
### NaN dan Fungsi is_nan()
NaN merupakan singkatan dari Not A Number. Nilai ini dapat dihasilkan dari operasi matematika yang tidak valid.

Fungsi `is_nan()` digunakan untuk memeriksa apakah suatu nilai merupakan NaN.  
**Contoh:**
```
x = acos(8);
var_dump($x);

// Check if value is not a number (NaN)
var_dump(is_nan($x));
```

### Angka Numerik dan String
Fungsi `is_numeric()` digunakan untuk memeriksa apakah suatu variabel berisi angka atau numeric string. Fungsi ini menghasilkan true jika variabel berupa angka atau teks numerik, dan `false` jika bukan keduanya.
**Contoh:** 
```
$x = 5985;
var_dump(is_numeric($x));

$x = "5985";
var_dump(is_numeric($x));
$x = "59.85" + 100;
var_dump(is_numeric($x));

$x = "Hello";
var_dump(is_numeric($x));
```
### Mengambil Nilai Integer dari Variabel
Fungsi `intval()` digunakan untuk memperoleh nilai integer dari suatu variabel, termasuk variabel yang berisi float maupun string numerik.
**Contoh:**
```
$x = 23465.768;
echo intval($x);

echo "<br>";

$x = "23465.768";
echo intval($x);
```

## Attribute
Tidak dibahas secara khusus dalam halaman ini.

## Example

###  code snipet 1 - Fungsi is_int()
```
$x = 2026;
var_dump(is_int($x));

$y = 19.05;
var_dump(is_int($y));
```

###  code snipet 2 - Fungsi is_float()
```
$x = 19.75;
var_dump(is_float($x));
```

###  code snipet 3 - Fungsi is_infinite()
```
$x = 2.5e411;
var_dump(is_infinite($x));
```

###  code snipet 4 - Angka Numerik dan String
```
$x = 2025;
var_dump(is_numeric($x));

$x = "2026";
var_dump(is_numeric($x));

$x = "19.05" + 200;
var_dump(is_numeric($x));

$x = "Diva";
var_dump(is_numeric($x));
```

###  code snipet 5 - Fungsi intval ()
```
$x = 15000.750;
echo intval($x);

echo "<br>";

$x = "25000.850";
echo intval($x);
```

## Security and Privacy
Tidak dibahas secara khusus dalam halaman ini.

## Technical Summary
Materi ini membahas jenis data numerik dalam PHP serta fungsi untuk memeriksa tipe dan nilai numerik suatu variabel.

## Spesifications
- Bahasa pemrograman: PHP.
- Jenis data: Integer, Float, Numeric Strings, Infinity, dan NaN.
- Fungsi yang digunakan: `var_dump()`, `is_int()`, `is_float()`, `is_finite()`, `is_infinite()`, `is_nan()`, `is_numeric()`, dan `intval()`.
- Konstanta integer: `PHP_INT_MAX`, `PHP_INT_MIN`, dan `PHP_INT_SIZE`.
- Konstanta float: `PHP_FLOAT_MAX`, `PHP_FLOAT_MIN`, `PHP_FLOAT_DIG`, dan `PHP_FLOAT_EPSILON`.

## Compability
| **Aspek** | **Kompabilitas** |
|----------|-----------------|
| Tidak dibahas secara khusus dalam halaman ini | Tidak dibahas secara khusus dalam halaman ini |

## Reference
W3Schools.(n.d.). *PHP Numbers*. https://www.w3schools.com/php/php_numbers.asp


