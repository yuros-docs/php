---
date: 2026-12-27T09:00:00+07:00
title: "PHP Escape Characters"
group: "PHP"
sorts: 56
terms: "programming"
owner: Pasha Haikal Rabbaani
description: "Using escape characters in PHP strings."
---

## General

### PHP Escape Characters
Untuk menyisipkan karakter yang tidak sah (*illegal*) di dalam sebuah *string*, gunakan karakter *escape*.

Pada PHP, karakter *escape* adalah tanda garis miring terbalik (*backslash*) `\` yang diikuti oleh karakter yang ingin disisipkan.

Contoh karakter *illegal* adalah tanda kutip ganda di dalam *string* yang diapit oleh tanda kutip ganda:

**Contoh**
```php
$x = "We are the so-called "Vikings" from the north.";
echo $x;
```

Untuk memperbaiki masalah ini, gunakan karakter *escape* `\"`:

**Contoh**
```php
$x = "We are the so-called \"Vikings\" from the north.";
echo $x;
```

### Karakter Escape
Karakter *escape* lainnya yang digunakan dalam PHP:

| Kode | Hasil |
| :--- | :--- |
| `\'` | Kutip Tunggal (*Single Quote*) |
| `\"` | Kutip Ganda (*Double Quote*) |
| `\$` | Variabel PHP (*PHP variables*) |
| `\n` | Baris Baru (*New Line*) |
| `\r` | *Carriage Return* |
| `\t` | Tab |
| `\f` | *Form Feed* |
| `\ooo` | Nilai Oktal (*Octal value*) |
| `\xhh` | Nilai Heksadesimal (*Hex value*) |

## Attribute

| Atribut | Keterangan |
| :--- | :--- |
| Bahasa pemrograman | PHP |
| Tingkat | -- |
| Prasyarat | -- |
| Materi sebelumnya | Slicing Strings |
| Materi lanjutan | Code Challenge (String Functions) |
| Tags | -- |

## Example

### Code Snippet 1: Menyisipkan Tanda Kutip Ganda (`\"`)
```php
<?php
$teks = "Kami adalah \"Mahasiswa\" dari Ciputat.";
echo $teks;
?>
```
**Output:**
```text
Kami adalah "Mahasiswa" dari Ciputat.
```

### Code Snippet 2: Menyisipkan Tanda Kutip Tunggal (`\'`)
```php
<?php
$kalimat = 'Hari ini adalah Jum\'at.';
echo $kalimat;
?>
```
**Output:**
```text
Hari ini adalah Jum'at.
```

### Code Snippet 3: Menampilkan Simbol Dolar Tanpa Menjalankan Variabel (`\$`)
```php
<?php
$harga = 50000;
echo "Nama variabelnya adalah \$harga dengan nilai $harga";
?>
```
**Output:**
```text
Nama variabelnya adalah $harga dengan nilai 50000
```

### Code Snippet 4: Membuat Baris Baru (`\n`) dan Tab (`\t`)
```php
<?php
echo "Menu:\n\t1. Pinjam Buku\n\t2. Kembalikan Buku";
?>
```
**Output:**
```text
Menu:
	1. Pinjam Buku
	2. Kembalikan Buku
```

### Code Snippet 5: Menggunakan Kode Heksadesimal (`\xhh`)
```php
<?php
$huruf = "\x48\x65\x6c\x6c\x6f";
echo $huruf;
?>
```
**Output:**
```text
Hello
```

## Technical Summary

--

## Specifications

--

## Compatibility

--

## Reference

- W3Schools. (n.d.). *PHP - Escape characters*. Retrieved December 27, 2026, from https://www.w3schools.com/php/php_string_escape.asp
