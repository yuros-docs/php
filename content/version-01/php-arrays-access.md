---
date: 2026-12-28T09:00:00+07:00
title: "PHP Access Arrays"
group: "PHP"
sorts: 1
terms: "programing"
owner: "Kaesya Nursyafitri"
description: "A discussion on how to access array elements in PHP."
---
## General
Array merupakan variabel yang digunakan untuk menyimpan lebih dari satu nilai dalam satu tempat. Setiap nilai yang ada di dalam array dapat diakses menggunakan indeks atau nama kunci (key), tergantung pada jenis array yang digunakan.

Pada PHP, terdapat tiga jenis array, yaitu indexed array, associative array, dan multidimensional array. Cara mengakses setiap elemennya berbeda sesuai dengan struktur array tersebut.

Pada indexed array, elemen diakses menggunakan nomor indeks yang dimulai dari 0. Sementara itu, associative array menggunakan nama kunci untuk mengambil nilai tertentu. Pada multidimensional array, elemen diakses melalui lebih dari satu indeks atau kunci karena array memiliki susunan bertingkat.

Dengan menggunakan indeks atau key yang sesuai, pengguna dapat mengambil nilai tertentu dari array tanpa harus menampilkan seluruh isinya.
## Attribute
PHP Access Arrays tidak memiliki atribut khusus. Pengaksesan elemen array dilakukan menggunakan tanda kurung siku `[]` dengan beberapa cara berikut:

- **Indexed Array:** Mengakses elemen menggunakan nomor indeks, seperti `$buah[0]`.
- **Associative Array:** Mengakses elemen menggunakan nama key, seperti `$umur["Eca"]`.
- **Multidimensional Array:** Mengakses elemen menggunakan indeks atau key secara bertingkat, seperti `$data[0]["nama"]`.
## Example
### 1. Mengakses Indexed Array
**Code:**
```php
<?php
$buah = array("Apel", "Mangga", "Jeruk");

echo $buah[0];
?>
```
**Output:**
```text
Apel
```
### 2. Mengakses Elemen dengan Indeks Berbeda
**Code:**
```php
<?php
$buah = array("Apel", "Mangga", "Jeruk");
echo $buah[2];
?>
```
**Output:**
```text
Jeruk
```
### 3. Mengakses Associative Array
**Code:**
```php
<?php
$umur = array("Eca" => 19, "Rina" => 20);
echo $umur["Eca"];
?>
```
**Output:**
```text
19
```
### 4. Mengakses Elemen Multidimensional Array
**Code:**
```php
<?php
$data = array(
  array("Eca", 19),
  array("Rina", 20)
);
echo $data[0][0];
?>
```
**Output:**
```text
Eca
```
### 5. Mengakses Nilai pada Array Bertingkat
**Code:**
```php
<?php
$data = array(
  "mahasiswa" => array(
    "nama" => "Eca",
    "jurusan" => "Ilmu Perpustakaan"
  )
);
echo $data["mahasiswa"]["jurusan"];
?>
```
**Output:**
```text
Ilmu Perpustakaan
```
## Security and Privacy
Tidak ada pengaruh terhadap security and privacy yang dibahas secara khusus dalam materi PHP Access Arrays pada W3Schools.
## Technical Summary
PHP Access Arrays membahas cara mengambil nilai dari elemen array berdasarkan indeks atau key. Indexed array menggunakan nomor indeks, associative array menggunakan nama key, sedangkan multidimensional array menggunakan indeks atau key secara bertingkat. Pengaksesan dilakukan dengan tanda kurung siku `[]`.
## Spesifications
Materi PHP Access Arrays membahas penggunaan array dalam bahasa pemrograman PHP. Pengaksesan elemen dilakukan dengan menyesuaikan jenis dan susunan array yang digunakan.
## Compability
Fitur pengaksesan array merupakan bagian dari PHP dan dapat digunakan dalam berbagai versi PHP yang mendukung sintaks array tersebut.
## Reference
- W3Schools. (n.d.). *PHP Access Arrays*. Retrieved December 28, 2026, from https://www.w3schools.com/php/php_arrays_access.asp
