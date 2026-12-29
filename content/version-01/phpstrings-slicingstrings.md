---
date: 2026-12-29 13:30:00 +0700
title: PHP Slicing Strings
group: PHP Strings
sorts: 59
terms: programing
owner: Salma Talitha Hidayat
description: How to extract a portion of a string in PHP using the substr function
---

## General

### Fungsi substr()

`substr()` digunakan untuk mengambil sebagian dari sebuah string. Tentukan indeks awal dan jumlah karakter yang ingin diambil. Karakter pertama memiliki indeks 0.

### Memotong hingga Akhir

Jika parameter panjang (*length*) tidak disertakan, pemotongan berlanjut hingga akhir string.

### Memotong dari Akhir

Indeks negatif memulai pemotongan dari bagian akhir string. Karakter terakhir memiliki indeks -1.

### Panjang Negatif

Nilai negatif pada parameter panjang menentukan jumlah karakter yang dihilangkan dari akhir string.

## Attribute

| Parameter | Keterangan |
|---|---|
| `string` | Teks yang akan dipotong (wajib) |
| `start` | Indeks awal pemotongan (wajib) |
| `length` | Jumlah karakter yang diambil atau dihilangkan (opsional) |

## Example

### code snipet 1

Mulai dari indeks 6 dan ambil 5 karakter.

```php
<?php
$x = "Hello World!";
echo substr($x, 6, 5); // World
?>
```

### code snipet 2

Memotong hingga akhir string.

```php
<?php
$x = "Hello World!";
echo substr($x, 6); // World!
?>
```

### code snipet 3

Memotong dari akhir string.

```php
<?php
$x = "Hello World!";
echo substr($x, -5, 3); // orl
?>
```

### code snipet 4

Memakai panjang negatif.

```php
<?php
$x = "Hi, how are you?";
echo substr($x, 5, -3); // ow are y
?>
```

### code snipet 5

Mengambil karakter terakhir.

```php
<?php
$x = "Hello World!";
echo substr($x, -1); // !
?>
```

## Security and Privacy

Fungsi ini tidak berdampak langsung pada keamanan. Jika dipakai untuk menyamarkan data, misalnya nomor telepon, pastikan data asli tidak ikut ditampilkan.

## Technical Summary

`substr()` mengembalikan potongan string berdasarkan indeks awal dan panjang. Nilai negatif dihitung dari akhir string.

## Spesifications

- Sintaks: `substr(string, start, length)`
- `substr()` menghitung per *byte*. Untuk karakter seperti emoji, gunakan `mb_substr()`

## Compability

| Teknologi | Kompatibilitas |
|---|---|
| PHP 4 ke atas | Didukung |

## Reference

- W3Schools. (n.d.). *PHP slicing strings*. https://www.w3schools.com/php/php_string_slicing.asp
