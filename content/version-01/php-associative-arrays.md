---
date: 2026-12-29T05:00:00+07:00
title: "PHP Associative Arrays"
group: "PHP"
sorts: 5
terms: "Programing"
owner: Nayla Izzati
description: "Create, access, and modify PHP associative arrays using named keys to store and retrieve values"
---

## General
PHP Associative Array adalah jenis array yang menggunakan nama sebagai key (kunci), associative array tidak menggunakan indeks angka sebagai kunci. Setiap nilai yang tersimpan dalam array dapat diakses menggunakan nama key yang sesuai. Selain itu, Assosiative array memungkinkan pengguna untuk mengubah nilai suatu item berdasarkan kunci, serta menampilkan seluruh kunci dan nilai melalui perulangan (foreach).

## Attribute
| Atribut | Keterangan |
|---|---|
|``Key`` | Nama kunci yang digunakan untuk mengakses item |
|``Value`` | Nilai yang disimpan pada setiap key |
|``foreach`` | Perulangan untuk menampilkan seluruh item, key, dan value |

## Example
###  code snipet 1  
```php
     <?php
        $car = array("brand" => "BMW", "model" => "I3", "year => 2019");
        var_dump(&car);
    ?>
```    
output:
``` php
    array(3) {
        ["brand"]=>
        string(3) "BMW"
        ["model"]=>
        string(2) "I3"
        ["year"]=>
        int(2019)
    } 
  ```
  
###  code snipet 2
```php
    <?php
    $car = array("brand" => "BMW", "model" => "I3", "year" => 2019);
    echo $car["brand"];
    ?>
```
output: BMW
###  code snipet 3
``` php
    <?php
    $car = array("brand" => "BMW", "model" => "I3", "year" => 2019);
    echo $car["model"];
    ?>
```
output: I3
###  code snipet 4
```php
   <?php
    $car = array("brand" => "BMW", "model" => "I3", "year" => 2019);
    $car["year"] = 2020;
    var_dump($car);
    ?>
```
output:
```php
    array(3) {
        ["brand"]=>
        string(3) "BMW"
        ["model"]=>
        string(2) "I3"
        ["year"]=>
        int(2020)
    }
  ```
###  code snipet 5
```php
    <?php
    $car = array("brand" => "BMW", "model" => "I3", "year" => 2019);

    foreach ($car as $key => $value) {
        echo "$key: $value <br>";
    }
    ?>
```
output:
```php
    brand: BMW
    model: I3
    year: 2019
```

## Security and Privacy
Penggunaan Associative Arrays dalam PHP tidak berkaitan dengan pengelolaan keamanan dan privasi

## Technical Summary
PHP Associative Arrays menggunakan key berupa nama untuk mengakses nilai dalam array. Nilai dapat diakses berdasarkan key, diubah menggunakan key yang sama, dan ditampilkan menggunakan perulangan (foreach)

## Spesifications
Tidak terdapat spesifikasi teknis khusus yang dibahas secara terpisah dalam halaman dokumentasi ini.

## Compatibility
| Teknologi | Kompatibilitas |
| --- | --- |
| - | Tidak dibahas dalam materi |

## Reference
W3Schools. (n.d.). PHP associative arrays. Retrieved 29 December 2026, from https://www.w3schools.com/php/php_arrays_associative.asp
