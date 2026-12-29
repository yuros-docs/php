---
date: 2026-12-28T09:00:00+07:00
title: "PHP Arrays Add Array Items"
group: "PHP"
sorts: 2
terms: "programing"
owner: "Kaesya Nursyafitri"
description: "A discussion on how to add elements to an array in PHP."
---
## General
PHP menyediakan beberapa cara untuk menambahkan elemen ke dalam array yang sudah ada. Penambahan elemen dapat dilakukan di bagian akhir, bagian awal, maupun posisi tertentu dalam array.

Salah satu cara yang paling sederhana adalah menggunakan tanda kurung siku `[]` untuk menambahkan satu elemen ke bagian akhir array. Jika ingin menambahkan beberapa elemen sekaligus, PHP menyediakan fungsi `array_push()`.

Selain itu, terdapat fungsi `array_unshift()` untuk menambahkan elemen di bagian awal array. Fungsi `array_splice()` dapat digunakan untuk menyisipkan elemen pada posisi tertentu sekaligus mengganti bagian array. Sementara itu, `array_merge()` digunakan untuk menggabungkan dua atau lebih array menjadi satu array.

Pada associative array, elemen baru dapat ditambahkan dengan menentukan key dan nilai yang ingin dimasukkan. Penambahan beberapa elemen juga dapat dilakukan menggunakan operator `+=`.
## Attribute
PHP Add Array Items tidak memiliki atribut khusus. Penambahan elemen dilakukan menggunakan sintaks dan fungsi berikut:

- `[]`: Menambahkan satu elemen ke bagian akhir array.
- `array_push()`: Menambahkan satu atau lebih elemen ke bagian akhir array.
- `array_unshift()`: Menambahkan satu atau lebih elemen ke bagian awal array.
- `array_splice()`: Menyisipkan elemen pada posisi tertentu atau mengganti bagian array.
- `array_merge()`: Menggabungkan dua atau lebih array.
- `+=`: Menambahkan beberapa elemen ke associative array.
## Example
### 1. Menambahkan Satu Elemen ke Akhir Array
**Code:**
```php
<?php
$buah = array("Apel", "Pisang", "Ceri");
$buah[] = "Jeruk";
var_dump($buah);
?>
```
**Output:**
```text
array(4) {
  [0]=> string(4) "Apel"
  [1]=> string(6) "Pisang"
  [2]=> string(4) "Ceri"
  [3]=> string(5) "Jeruk"
}
```
### 2. Menambahkan Elemen ke Associative Array
**Code:**
```php
<?php
$mobil = array("merek" => "Ford", "model" => "Mustang");
$mobil["warna"] = "Merah";
var_dump($mobil);
?>
```
**Output:**
```text
array(3) {
  ["merek"]=> string(4) "Ford"
  ["model"]=> string(7) "Mustang"
  ["warna"]=> string(5) "Merah"
}
```
### 3. Menambahkan Beberapa Elemen dengan array_push()
**Code:**
```php
<?php
$buah = array("Apel", "Pisang", "Ceri");
array_push($buah, "Jeruk", "Kiwi", "Lemon");
var_dump($buah);
?>
```
**Output:**
```text
array(6) {
  [0]=> string(4) "Apel"
  [1]=> string(6) "Pisang"
  [2]=> string(4) "Ceri"
  [3]=> string(5) "Jeruk"
  [4]=> string(4) "Kiwi"
  [5]=> string(5) "Lemon"
}
```
### 4. Menambahkan Elemen ke Awal Array
**Code:**
```php
<?php
$buah = array("Apel", "Pisang", "Ceri");
array_unshift($buah, "Jeruk", "Kiwi");
var_dump($buah);
?>
```
**Output:**
```text
array(5) {
  [0]=> string(5) "Jeruk"
  [1]=> string(4) "Kiwi"
  [2]=> string(4) "Apel"
  [3]=> string(6) "Pisang"
  [4]=> string(4) "Ceri"
}
```
### 5. Menggabungkan Dua Array
**Code:**
```php
<?php
$buah1 = array("Apel", "Pisang");
$buah2 = array("Ceri", "Jeruk");
$hasil = array_merge($buah1, $buah2);
var_dump($hasil);
?>
```
**Output:**
```text
array(4) {
  [0]=> string(4) "Apel"
  [1]=> string(6) "Pisang"
  [2]=> string(4) "Ceri"
  [3]=> string(5) "Jeruk"
}
```
## Security and Privacy
Tidak ada pengaruh terhadap security and privacy yang dibahas secara khusus dalam materi PHP Add Array Items pada W3Schools.
## Technical Summary
PHP Add Array Items membahas berbagai cara untuk menambahkan elemen ke dalam array. Penambahan dapat dilakukan menggunakan tanda kurung siku `[]`, fungsi `array_push()`, `array_unshift()`, `array_splice()`, dan `array_merge()`. Untuk associative array, elemen dapat ditambahkan menggunakan key dan operator `+=`.
## Spesifications
Materi ini membahas penggunaan sintaks dan fungsi bawaan PHP untuk menambahkan elemen ke dalam indexed array maupun associative array.
## Compability
Fitur penambahan elemen array merupakan bagian dari PHP dan dapat digunakan pada versi PHP yang mendukung sintaks serta fungsi array tersebut.
## Reference
- W3Schools. (n.d.). *PHP Add Array Items*. Retrieved December 28, 2026, from https://www.w3schools.com/php/php_arrays_add.asp
