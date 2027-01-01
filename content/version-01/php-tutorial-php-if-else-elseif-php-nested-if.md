---
date: 2026-12-29T02:55:00+07:00
title: "PHP Nested if Statements"
group: "PHP"
sorts: 31
terms: "programing"
owner: Pajrian Dzaky Ramadhan
description: "Cara menulis pernyataan `if` bersarang di dalam blok `if` lain di PHP untuk pemeriksaan kondisional bertingkat

."
---

## General
*Nested `if`* adalah pernyataan `if` yang berada di dalam blok `if` lainnya. Teknik ini dipakai ketika kita perlu memeriksa kondisi kedua hanya jika kondisi pertama sudah terpenuhi.

Dengan *nested `if`*, logika program bisa bertingkat—misalnya mengecek apakah sebuah angka lebih dari 10, lalu di dalamnya mengecek lagi apakah angka tersebut juga lebih dari 20 atau tidak. Jika terlalu dalam, kode bisa jadi sulit dibaca sehingga kadang lebih rapi memakai operator logika seperti `&&`.

## Attributes
| Elemen | Fungsi |
|---|---|
| `if (kondisi)` | Blok kondisi luar atau dalam |
| `else` | Cabang alternatif jika kondisi salah |
| `&&` | Alternatif menggabungkan dua kondisi sekaligus |

## Example
**1. Nested if dasar**
```php
<?php
$a = 13;
if ($a > 10) {
  echo "Above 10";
  if ($a > 20) {
    echo " and also above 20";
  } else {
    echo " but not above 20";
  }
}
?>
```
**2. Pengecekan login dan peran**
```php
<?php
$loggedIn = true;
$role = "admin";
if ($loggedIn) {
  if ($role === "admin") {
    echo "Akses admin diberikan";
  }
}
?>
```
**3. Validasi nilai kelulusan**
```php
<?php
$nilai = 85;
if ($nilai >= 60) {
  if ($nilai >= 80) {
    echo "Lulus dengan baik";
  } else {
    echo "Lulus";
  }
}
?>
```
**4. Pengecekan tiga tingkat**
```php
<?php
$x = 25;
if ($x > 0) {
  if ($x < 50) {
    if ($x % 5 === 0) {
      echo "Kelipatan 5 antara 1-49";
    }
  }
}
?>
```
**5. Alternatif lebih ringkas dengan `&&`**
```php
<?php
if ($loggedIn && $role === "admin") {
  echo "Akses admin diberikan";
}
?>
```

## Security dan Privacy
Saat memakai *nested `if`* untuk autentikasi atau otorisasi, pastikan semua cabang `else` menangani penolakan akses dengan tegas agar tidak ada celah logika.

## Technical Summary
Struktur percabangan bertingkat di PHP untuk memeriksa syarat lanjutan setelah syarat awal terpenuhi.

## Specification
Berlaku di seluruh versi PHP.

## Compatibility
Kompatibel dengan semua versi PHP dan server web standar (Apache, Nginx).

## Referensi
W3Schools, *PHP Nested if Statements*: https://www.w3schools.com/php/php_if_nested.asp
