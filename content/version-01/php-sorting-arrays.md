---
date: 2026-12-29T07:00:00+07:00
title: "PHP Sorting Arrays"
group: "PHP"
sorts: 11
terms: "Programing"
owner: Nayla Izzati
description: "Sort PHP arrays using diferent sorting function in ascending and descending order, based on array values or keys"
---

## General
PHP Sorting Arrays merupakan fungsi yang digunakan untuk mengurutkan elemen dalam array berdasarkan
urutan alfabetis atau numeric, baik secara menaik (ascending) dan menurun (descending). Di dalam Sorting Arrays terdapat 6 fungsi utama, yaitu `sort()`, `rsort()`, `asort()`, `ksort()`, `arsort()`, dan `krsort()`. Pengurutan dalam array tergantung pada key dan value.

## Attribute
| Atribut | Keterangan |
|---|---|
| `sort()` | Mengurutkan indexed array secara menaik |
| `rsort()` | Mengurutkan indexed array secara menurun |
| `asort()` | Mengurutkan associative array secara menaik berdasarkan value |
| `ksort()` | Mengurutkan associative array secara menurun berdasarkan value|
| `arsort()`| Mengurutkan associative array secara menaik berdasarkan key |
| `krsort()`| Mengurutkan associative array secara menurun berdasarkan key|

## Example
###  code snipet 1  
```php
   <?php
    $fruits = array("Mango", "Apple", "Orange");
    sort($fruits);
    print_r($fruits);
    ?>
```
output:
```php
    Array
    (
        [0] => Apple
        [1] => Mango
        [2] => Orange
    )
```

###  code snipet 2
```php
    <?php
    $numbers = array(15, 5, 30, 10, 20);
    sort($numbers); 
    print_r($numbers);
    ?>
```
output:
```php
    Array
    (
        [0] => 5
        [1] => 10
        [2] => 15
        [3] => 20
        [4] => 30
    )
```

###  code snipet 3
```php
    <?php
    $score = array("Anna"=>"80", "Budi"=>"90", "Citra"=>"70");
    asort($score);
    print_r($score);
    ?>
```

output:
```php 
    Array
    (
        [Citra] => 70
        [Anna] => 80
        [Budi] => 90
    )
```

###  code snipet 4
```php
   <?php
    $animals = array("Cat", "Elephant", "Bird");
    rsort($animals);
    print_r($animals);
    ?>
```

output:
```php
    Array
    (
        [0] => Elephant
        [1] => Cat
        [2] => Bird
    )
```

###  code snipet 5
```php
    <?php
    $score = array("Citra"=>"70", "Anna"=>"80", "Budi"=>"90");
    ksort($score);
    print_r($score);
    ?>
```

output: 
```php
   Array
    (
        [Anna] => 80
        [Budi] => 90
        [Citra] => 70
    )
```

## Security and Privacy
Penggunaan Sorting Arrays dalam PHP tidak berkaitan dengan pengelolaan keamanan dan privasi

## Technical Summary
PHP Sorting Arrays menyediakan 6 fungsi untuk mengurutkan elemen array, fungsi `sort()` dan `rsort` digunakan untuk indexed array, sedangkan `asort()`, `arsort()`,`ksort`, dan `krsort()` digunakan untuk associative array. Pengurutan dapat dilakukan secara naik atau turun berdasarlan value atau key.

## Spesifications

Tidak terdapat spesifikasi teknis khusus yang dibahas secara terpisah dalam halaman dokumentasi ini.

## Compability

Tidak terdapat kompatibilitas Sorting Arrays dengan teknologi atau platform lain

## Reference
w3schools. (n.d.). PHP sorting arrays. Retrieved 29 December 2026, from https://www.w3schools.com/PHP/php_arrays_sort.asp
