---
date: 2026-12-29T10:00:00+07:00
title: "PHP IF...Else"
group: "PHP"
sorts: 30
terms: "Programing"
owner: Nayla Izzati
description: "Conditional statements in PHP including if, elseif, and else, to execute different blocks of code depending on whether a specified condition is true or false."
---

## General
PHP ``if...else`` adalah pernyataan percabangan yang digunakan untuk menjalankan kode berdasarkan kondisi tertentu. Pernyataan ``if`` digunakan untuk menjalankan kode apabila kondisi bernilai benar (true). Sementara itu, ``if...else`` memungkinkan program menjalankan kode yang berbeda ketika kondisi benar (true) atau salah (false). Adapun ``if...elseif...else`` digunakan untuk memeriksa beberapa kondisi sehingga program dapat menjalankan kode sesuai dengan kondisi yang terpenuhi.

## Attribute
| Atribut | Keterangan |
|---|---|
| `IF` | Menentukan kondisi yang harus diperiksa |
| `elseif` | Memeriksa kondisi tambahan jika kondisi sebelumnya bernilai false |
| `else` | Menjalankan kode jika kondisi sebelumnya bernilai false |
| `condition` | Kondisi yang diperiksa untuk menentukan kode yang dijalankan |


## Example
###  code snipet 1  
```php
   $t = 15;

    if ($t < 20) {
        echo "Have a good day!";
    }
```
output: 
```php
Have a good day
```

###  code snipet 2
```php
    $t = 15;
    if ($t < 20) {
        echo "Have a good day!";
    } else {
        echo "Have a good night!";
    }
```
output:
```php
Have a good day!
```

###  code snipet 3
```php
    $grade = 85;

    if ($grade >= 90) {
        echo "Excellent!";
    } elseif ($grade >= 75) {
        echo "Good job!";
    } else {
        echo "Keep learning!";
    }
```

output:
```php 
Good Job!
```

###  code snipet 4
```php
   $age = 20;

    if ($age >= 18) {
        echo "You are an adult.";
    } else {
        echo "You are a minor.";
    }
```

output:
```php
You are an adult.
```

###  code snipet 5
```php
   $number = 10;

    if ($number > 10) {
        echo "The number is greater than 10.";
    } elseif ($number == 10) {
        echo "The number is equal to 10.";
    } else {
        echo "The number is less than 10.";
    }
```

output: 
```php
The number is equal to 10.
```

## Security and Privacy
``If...else`` dalam PHP tidak berkaitan dengan pengelolaan keamanan dan privasi

## Technical Summary
PHP If...Else memungkinkan program menjalankan kode berdasarkan hasil pemeriksaan kondisi. Pernyataan `if` digunakan untuk memeriksa kondisi, `else` digunakan ketika kondisi bernilai salah, sedangkan `elseif ` digunakan untuk memeriksa kondisi tambahan. Oleh karena itu, program dapat menentukan bagian kode yang dijalankan berdasarkan kondisi yang terpenuhi.

## Spesifications
Tidak terdapat spesifikasi teknis khusus yang dibahas secara terpisah dalam halaman dokumentasi ini.

## Compatibility
| Teknologi | Kompatibilitas |
| --- | --- |
| - | Tidak dibahas dalam materi |

## Reference
W3schools. (n.d.). PHP if...else statements. Retrieved 29 December 2026, from https://www.w3schools.com/php/php_if_else_if.asp
