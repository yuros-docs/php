---
date: 2026-12-30T06:00:00+07:00
title: "PHP For Loop"
group: "PHP"
sorts: 39
terms: "programming"
owner:
  - "Andini Aida Ramadhani"
description: "A guide to using the for loop structure in PHP to execute a block of code a specified number of times, including break and continue statements."
---

## General

Perulangan **`for`** di dalam bahasa pemrograman PHP digunakan ketika jumlah putaran (*iterasi*) blok kode sudah diketahui secara pasti sejak awal.

Berikut adalah contoh kode asli dari dokumentasi W3Schools untuk mencetak angka 0 hingga 10 menggunakan perulangan `for`:

```php
for ($x = 0; $x <= 10; $x++) {
  echo "The number is: $x <br>";
}
```

## Attribute

Struktur penulisan `for ($expression1; $expression2; $expression3)` memiliki tiga parameter ekspresi dan dua kata kunci pengendali alur:

1. **Ekspresi 1 (Inisialisasi):** Dievaluasi satu kali di awal untuk mengatur nilai awal variabel penghitung.
2. **Ekspresi 2 (Kondisi):** Dievaluasi sebelum setiap iterasi; perulangan berlanjut selama bernilai `true` dan berhenti saat `false`.
3. **Ekspresi 3 (Increment/Decrement):** Dieksekusi di akhir setiap iterasi untuk memperbarui nilai penghitung.
4. **Pernyataan `break` dan `continue`:** `break` menghentikan perulangan secara paksa sebelum waktunya, sedangkan `continue` melompati satu iterasi saat ini dan lanjut ke putaran berikutnya.

## Example

Berikut adalah lima contoh penerapan perulangan `for` di dalam bahasa PHP beserta hasil keluarannya:

### Code Snippet 1

```php
<?php
for ($x = 0; $x <= 5; $x++) {
  echo "Angka: $x \n";
}
?>
```

**Output:**
```text
Angka: 0
Angka: 1
Angka: 2
Angka: 3
Angka: 4
Angka: 5
```

### Code Snippet 2

```php
<?php
for ($x = 0; $x <= 50; $x += 10) {
  echo "$x ";
}
?>
```

**Output:**
```text
0 10 20 30 40 50
```

### Code Snippet 3

```php
<?php
for ($x = 1; $x <= 6; $x++) {
  if ($x == 3) break;
  echo "Nomor: $x \n";
}
?>
```

**Output:**
```text
Nomor: 1
Nomor: 2
```

### Code Snippet 4

```php
<?php
for ($x = 1; $x <= 5; $x++) {
  if ($x == 3) continue;
  echo "$x ";
}
?>
```

**Output:**
```text
1 2 4 5
```

### Code Snippet 5

```php
<?php
for ($i = 5; $i >= 1; $i--) {
  echo "Hitung mundur: $i \n";
}
?>
```

**Output:**
```text
Hitung mundur: 5
Hitung mundur: 4
Hitung mundur: 3
Hitung mundur: 2
Hitung mundur: 1
```

## Security and Privacy

Batasi dan validasi nilai batas akhir perulangan apabila berasal dari input pengguna (`$_GET` atau `$_POST`) untuk mencegah serangan **Infinite Loop** maupun kelelahan sumber daya server (*Denial of Service*) akibat terlampauinya batas waktu eksekusi (`max_execution_time`).

## Technical Summary

**Zend Engine** mengompilasi struktur `for` di PHP menjadi rangkaian instruksi *opcode* lompatan bersyarat (`ZEND_JMP` dan `ZEND_JMPZ`). Variabel penghitung yang dideklarasikan di dalam kepala `for` tetap berada pada lingkup fungsi atau global tempat perulangan tersebut berada.

## Specifications

* **Bahasa Pemrograman:** PHP 5, PHP 7, dan PHP 8.x
* **Engine Eksekusi:** Zend Engine
* **Sintaks Alternatif:** Mendukung `for (...): ... endfor;` untuk penyematan di dalam templat HTML

## Compatibility

| Lingkungan / Versi PHP | Dukungan `for`, `break`, & `continue` | Keterangan |
| :--- | :--- | :--- |
| **PHP 5.x (5.6)** | Didukung Penuh | Fitur inti bahasa PHP sejak versi awal. |
| **PHP 7.x (7.0 – 7.4)** | Didukung Penuh | Peningkatan performa signifikan pada Zend Engine 3. |
| **PHP 8.x (8.0 – 8.4+)** | Didukung Penuh | Mendukung optimasi JIT (Just-In-Time) untuk perulangan numerik intensif. |
| **Web Server (Apache, Nginx, LiteSpeed)** | Didukung Penuh | Berjalan di sisi server pada Linux, Windows, maupun macOS. |

## Reference

- Refsnes Data. (2024). *PHP For Loop*. W3Schools. https://w3schools.com
- The PHP Group. (2024). *for — Control Structures | PHP Manual*. PHP Official Documentation. https://php.net
