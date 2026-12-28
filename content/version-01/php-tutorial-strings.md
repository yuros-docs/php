---
date: 2026-12-27T09:00:00+07:00
title: "PHP Strings"
group: "PHP"
sorts: 58
terms: "programming"
owner: Pasha Haikal Rabbaani
description: "Pengenalan string di PHP serta perbedaan kutip tunggal dan kutip ganda."
---

## General

### PHP Strings
*String* adalah rangkaian urutan beberapa karakter, contohnya `"Hello world!"`.

Pada PHP, *string* diapit oleh tanda kutip ganda atau tanda kutip tunggal.

**Contoh**
```php
echo "Hello";
echo 'Hello';
```

>**Catatan:** Terdapat perbedaan antara tanda kutip ganda dan tanda kutip tunggal di PHP.

### Kutip Ganda atau Kutip Tunggal?
Kamu dapat menggunakan kutip ganda ataupun kutip tunggal, tetapi harus mengetahui perbedaan yang ada dari keduanya.

*String* dengan kutip ganda akan mengganti variabel dengan nilainya, dan menerima banyak karakter spesial/khusus seperti `\n`, `\r`, dan `\t` melalui proses *escape*.

**Contoh**
*String* dengan kutip ganda akan mengganti nilai variabel:
```php
$x = "John";
echo "Hello $x"; // Returns Hello John
```

*String* dengan kutip tunggal tidak mengganti nilai variabel, dan akan menampilkan *string* persis seperti yang ditulis:

**Contoh**
*String* dengan kutip tunggal menampilkan *string* apa adanya:
```php
$x = "John";
echo 'Hello $x'; // Returns Hello $x
```

### Perbedaan antara Kutip Tunggal dan Kutip Ganda
| Fitur | Kutip Tunggal | Kutip Ganda |
| :--- | :--- | :--- |
| Interpolasi variabel | Tidak - variabel seperti `$x` ditampilkan secara harfiah | Ya - variabel diganti dengan nilainya |
| *Escape sequences* | Hanya `\'` dan `\\` yang didukung | Mendukung banyak karakter, seperti: `\n`, `\t`, `\r`, `\$`, `\"` |
| Performa | Sedikit lebih cepat (PHP tidak perlu mengurai isinya) | Sedikit lebih lambat (PHP harus memindai variabel dan *escape sequence*) |
| Keterbacaan | Lebih rapi untuk *string* sederhana yang konstan | Lebih mudah dibaca untuk *string* dengan banyak variabel (tidak perlu operator penggabungan `.`) |

**Contoh**
Beberapa perbedaan antara kutip ganda dan kutip tunggal:
```php
// Using double quotes
$x = "John";
echo "Hello $x\n";
echo "\tHow are you?\n";

// Using single quotes
$x = 'John';
echo 'Hello $x\n';
echo '\tHow are you?\n';
```

## Attribute

| Atribut | Keterangan |
| :--- | :--- |
| Bahasa pemrograman | PHP |
| Tingkat | -- |
| Prasyarat | -- |
| Materi sebelumnya | Data Types |
| Materi lanjutan | String Functions |
| Tags | -- |

## Example

### Code Snippet 1: Interpolasi Variabel pada Kutip Ganda vs Kutip Tunggal
```php
<?php
$nama = "Eren";
echo "Halo, $nama\n";
echo 'Halo, $nama';
?>
```
**Output:**
```text
Halo, Eren
Halo, $nama
```

### Code Snippet 2: Menghitung Panjang String dengan `strlen()`
```php
<?php
$judul = "Katalog Perpustakaan";
echo "Panjang: " . strlen($judul);
?>
```
**Output:**
```text
Panjang: 20
```

### Code Snippet 3: Menghitung Jumlah Kata dengan `str_word_count()`
```php
<?php
$catatan = "Indeks subjek dan klasifikasi DDC";
echo "Jumlah kata: " . str_word_count($catatan);
?>
```
**Output:**
```text
Jumlah kata: 5
```

### Code Snippet 4: Mencari Posisi Substring dengan `strpos()`
```php
<?php
$teks = "Belajar PHP dasar di XAMPP";
$posisi = strpos($teks, "PHP");
echo "Posisi 'PHP': " . $posisi;
?>
```
**Output:**
```text
Posisi 'PHP': 8
```

### Code Snippet 5: Memeriksa Hasil `strpos()` yang Tidak Ditemukan
```php
<?php
$teks = "Algoritma dan struktur data";
$hasil = strpos($teks, "Java");

if ($hasil === false) {
  echo "Kata tidak ditemukan.";
} else {
  echo "Ditemukan di indeks $hasil.";
}
?>
```
**Output:**
```text
Kata tidak ditemukan.
```

## Technical Summary

--

## Specifications

--

## Compatibility

--

## Reference

- W3Schools. (n.d.). *PHP strings*. Retrieved December 27, 2026, from https://www.w3schools.com/php/php_string.asp
