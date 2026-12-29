---
date: 2026-12-29T21:25:00+07:00
title: PHP Concatenate Strings
group: php
sorts: 55
terms: programing
owner: Ammadhita Aurelia Putri
description: Explanation of how to combine multiple strings in PHP using the dot operator and double quotes.
---

## General

String concatenation atau penggabungan string merupakan proses menggabungkan dua atau lebih teks menjadi satu kesatuan. Dalam PHP, penggabungan string dapat dilakukan menggunakan operator titik (`.`).

Operator tersebut menghubungkan nilai dari dua variabel string sehingga menghasilkan teks baru. Jika dua string digabungkan secara langsung tanpa tambahan karakter, hasilnya juga tidak akan memiliki spasi di antara kedua teks tersebut.

Contohnya:

```php
$x = "Hello";
$y = "World";
$z = $x . $y;

echo $z;
```

Hasil dari kode tersebut adalah `HelloWorld`. Hal ini terjadi karena tidak ada spasi yang ditambahkan di antara kedua variabel.

Untuk memberikan jarak antara dua teks, kita dapat menambahkan string berisi spasi (`" "`) di antara keduanya. Selain itu, penggabungan juga dapat dilakukan dengan cara yang lebih sederhana menggunakan tanda petik dua, yaitu dengan menuliskan kedua variabel di dalam satu string dan memberikan spasi di antaranya.

## Attribute

PHP Concatenate Strings tidak menggunakan atribut khusus. Penggabungan string dilakukan menggunakan operator dan penulisan variabel. Beberapa bagian penting yang digunakan adalah:

| Komponen | Fungsi |
|---|---|
| `.` | Operator untuk menggabungkan dua string. |
| `$x` dan `$y` | Variabel yang menyimpan teks. |
| `" "` | String yang berisi satu spasi untuk memisahkan teks. |
| `"$x $y"` | Cara menggabungkan variabel string menggunakan tanda petik dua. |
| `echo` | Menampilkan hasil penggabungan string. |

## Example

### Code Snippet 1 – Menggabungkan Dua String

Contoh ini menggunakan operator titik (`.`) untuk menggabungkan dua variabel yang berisi teks. Karena tidak ada spasi tambahan, kedua teks akan langsung tersambung.

```php
<?php
$x = "Hello";
$y = "World";

$z = $x . $y;

echo $z;
?>
```

**Output:**

```text
HelloWorld
```

### Code Snippet 2 – Menggabungkan String dengan Spasi

Contoh ini menambahkan string berisi spasi (`" "`) di antara dua variabel agar hasil penggabungan memiliki jarak.

```php
<?php
$x = "Hello";
$y = "World";

$z = $x . " " . $y;

echo $z;
?>
```

**Output:**

```text
Hello World
```

### Code Snippet 3 – Menggabungkan Variabel dengan Tanda Petik Dua

Penggabungan string juga dapat dilakukan dengan menempatkan beberapa variabel di dalam tanda petik dua. Spasi dapat dituliskan langsung di antara variabel tersebut.

```php
<?php
$first = "Good";
$second = "Morning";

$result = "$first $second";

echo $result;
?>
```

**Output:**

```text
Good Morning
```

### Code Snippet 4 – Menggabungkan Nama Depan dan Nama Belakang

Contoh ini menerapkan operator titik untuk menggabungkan nama depan dan nama belakang menjadi satu teks. Spasi ditambahkan agar kedua bagian nama tidak saling menempel.

```php
<?php
$firstName = "Ammadhita";
$lastName = "Putri";

$fullName = $firstName . " " . $lastName;

echo $fullName;
?>
```

**Output:**

```text
Ammadhita Putri
```

### Code Snippet 5 – Menggabungkan Beberapa Informasi

Contoh ini menggabungkan beberapa variabel yang berisi informasi sederhana menjadi satu kalimat. Setiap bagian teks dihubungkan menggunakan operator titik.

```php
<?php
$name = "Rina";
$activity = "belajar PHP";
$place = "rumah";

$result = $name . " sedang " . $activity . " di " . $place . ".";

echo $result;
?>
```

**Output:**

```text
Rina sedang belajar PHP di rumah.
```

## Security and Privacy

Penggabungan string perlu memperhatikan isi setiap variabel dan karakter tambahan yang digunakan agar teks yang dihasilkan tersusun dengan benar serta tidak menampilkan informasi yang tidak dimaksudkan.

## Technical Summary

Concatenate Strings merupakan teknik untuk menggabungkan beberapa teks dalam PHP. Proses ini dapat dilakukan menggunakan operator titik (`.`), menambahkan string spasi (`" "`) di antara variabel, atau menempatkan variabel secara langsung di dalam tanda petik dua. Hasil penggabungan dapat disimpan ke dalam variabel baru dan ditampilkan menggunakan `echo`.

## Spesifications

| Keterangan | Penjelasan |
|---|---|
| Bahasa pemrograman | PHP |
| Materi | String Concatenation |
| Operator utama | `.` |
| Fungsi | Menggabungkan dua atau lebih string |
| Penambahan spasi | Menggunakan `" "` |
| Cara alternatif | Menempatkan variabel di dalam tanda petik dua |
| Menampilkan hasil | `echo` |

## Compability

Penggabungan string merupakan salah satu cara untuk mengolah teks dalam PHP. Halaman W3Schools memperlihatkan penggunaan operator titik (`.`) dan tanda petik dua (`"`) sebagai dua cara untuk menggabungkan variabel string.

## Reference

W3Schools. (n.d.). *PHP - Concatenate Strings*. https://www.w3schools.com/php/php_string_concatenate.asp
