---
date: 2026-12-27T13:07:00+07:00
title: PHP Break Statement
group: PHP Loops
sorts: 35
terms: programing
owner: Salma Talitha Hidayat
description: How to exit a loop in PHP using the break statement
---

## General

### Pernyataan break

Pernyataan `break` digunakan untuk segera keluar dari perulangan. `break` menghentikan eksekusi seluruh perulangan tersebut.

`break` dapat digunakan dalam:

- perulangan `for`
- perulangan `while`
- perulangan `do...while`
- perulangan `foreach`

## Attribute

| Atribut | Keterangan |
|---|---|
| `break` | Menghentikan perulangan |
| `if` | Menentukan kapan `break` dijalankan |
| `break 2` | Keluar dari dua tingkat perulangan |

## Example

### code snipet 1

Keluar dari perulangan `for` saat `$x` bernilai 4.

```php
<?php
for ($x = 0; $x < 10; $x++) {
  if ($x == 4) {
    break;
  }
  echo "Angkanya adalah: $x <br>";
}
?>
```

### code snipet 2

Keluar dari perulangan `while` saat `$x` bernilai 4.

```php
<?php
$x = 0;

while($x < 10) {
  if ($x == 4) {
    break;
  }
  echo "Angkanya adalah: $x <br>";
  $x++;
}
?>
```

### code snipet 3

Keluar dari perulangan `do...while` saat `$i` bernilai 3.

```php
<?php
$i = 1;

do {
  if ($i == 3) break;
  echo $i;
  $i++;
} while ($i < 6);
?>
```

### code snipet 4

Keluar dari perulangan `foreach` saat `$value` bernilai `"blue"`.

```php
<?php
$colors = array("red", "green", "blue", "yellow");

foreach ($colors as $value) {
  if ($value == "blue") break;
  echo "$value<br>";
}
?>
```

### code snipet 5

Keluar dari perulangan bersarang.

```php
<?php
for ($i = 1; $i <= 3; $i++) {
  for ($j = 1; $j <= 3; $j++) {
    if ($j == 2) break 2;
    echo "$i-$j <br>";
  }
}
?>
```

## Security and Privacy

Materi ini tidak berdampak langsung pada keamanan dan privasi.

## Technical Summary

`break` menghentikan perulangan ketika kondisi tertentu terpenuhi, lalu program melanjutkan kode setelah perulangan.

## Spesifications

Materi ini tidak memiliki spesifikasi teknis khusus.

## Compability

| Teknologi | Kompatibilitas |
|---|---|
| PHP | Didukung |
| HTML | Hasil `echo` dapat berisi tag HTML seperti `<br>` |

## Reference

- W3Schools. (n.d.). *PHP break statement*. https://www.w3schools.com/php/php_looping_break.asp
