
---
date: 2026-12-27T01:59:00+07:00
title: "PHP Variables Code Challenge"
group: "php"
sorts: 71
terms: "programming"
owner: "Aylaffaiqa"
description: "Translation and solution for the PHP Variables Code Challenge, including five examples of code implementation and their corresponding outputs"
---

## General

**PHP Variables Code Challenge** menguji pemahaman dasar deklarasi dan penggunaan variabel di PHP melalui latihan penjumlahan sederhana. Pada tantangan inti, variabel `$x` bernilai `5` dan `$y` bernilai `4` dijumlahkan lalu dicetak sehingga menghasilkan `9`.

## Attribute

- **Judul Halaman:** PHP Variables Code Challenge
- **Bahasa Pemrograman:** PHP
- **Topik Utama:** Deklarasi variabel (`$x`, `$y`), operator aritmetika `+`, pencetakan output (`echo`)
- **Penulis / Penguji:** Aylaffaiqa
- **Tanggal Pembaruan:** 2026-12-29
- **Format Keluaran:** Markdown (`.md`) dengan blok kode dan blok **Output**

## Example

### Code Snippet 1

Penyelesaian dasar sesuai instruksi tantangan menggunakan `echo`:

```php
<?php
$x = 5;
$y = 4;
echo $x + $y;
?>
```

**Output**

```text
9
```

### Code Snippet 2

Menyimpan hasil penjumlahan ke variabel ketiga sebelum dicetak:

```php
<?php
$x = 5;
$y = 4;
$sum = $x + $y;
echo $sum;
?>
```

**Output**

```text
9
```

### Code Snippet 3

Menggabungkan teks label dengan hasil penjumlahan menggunakan concatenation:

```php
<?php
$x = 5;
$y = 4;
echo "Jumlah: " . ($x + $y);
?>
```

**Output**

```text
Jumlah: 9
```

### Code Snippet 4

Memperbarui nilai variabel sebelum dijumlahkan:

```php
<?php
$x = 5;
$y = 4;
$y += 2;
echo $x + $y;
?>
```

**Output**

```text
11
```

### Code Snippet 5

Menjumlahkan variabel bertipe integer dan float:

```php
<?php
$x = 5;
$y = 4.5;
echo $x + $y;
?>
```

**Output**

```text
9.5
```

## Security and Privacy

Variabel dengan nilai tetap seperti pada latihan ini tidak membawa risiko keamanan. Pada aplikasi nyata, input pengguna (`$_GET`, `$_POST`) harus divalidasi (misalnya dengan `filter_var()` atau casting eksplisit) dan di-escape dengan `htmlspecialchars()` saat ditampilkan di HTML.

## Technical Summary

Di PHP, variabel diawali tanda `$`, bersifat *dynamically typed*, dan namanya *case-sensitive*. Operator `+` melakukan penjumlahan numerik jika kedua operan berupa angka atau string numerik.

## Specifications

- **Deklarasi Variabel:** `$x = 5;`, `$y = 4;`
- **Operasi Penjumlahan:** `$x + $y`
- **Keluaran Standar:** `echo`

## Compatibility

| Teknologi / Target | Tingkat Kompatibilitas | Catatan |
|---|---|---|
| PHP 7.x / 8.x | Penuh | Sintaks variabel dan operator `+` standar |
| Terminal / CLI | Penuh | Mencetak `9` ke stdout |
| Browser | Penuh | Ditampilkan sebagai teks `9` |

## Reference

- The PHP Group. (n.d.). *Variables*. PHP Manual. https://www.php.net/manual/en/language.variables.php
- The PHP Group. (n.d.). *Arithmetic operators*. PHP Manual. https://www.php.net/manual/en/language.operators.arithmetic.php
- W3Schools. (n.d.). *PHP variables*. https://www.w3schools.com/php/php_variables.asp
