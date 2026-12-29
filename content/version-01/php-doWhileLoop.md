---
date: 2026-12-29T19:52:00+07:00
title: "PHP do while loop"
group: "PHP"
sorts: 38
terms: "programing"
owner: "Annisa Salsabila"
description: "Do While loop in PHP is used to execute a command repeatedly while checking a condition after the code is executed, ensuring that the loop runs at least once."
---  

## General
do...while loop adalah perulangan yang menjalankan blok kode minimal satu kali, dan terus mengulanginya selama kondisi yang ditetapkan bernilai benar.  
Dalam sebuah do...whileperulangan, kondisi diuji setelah kode di dalam perulangan dieksekusi. Ini berarti bahwa perulangan akan dieksekusi setidaknya sekali, bahkan jika kondisinya salah.  
Contoh: 
Tetapkan $i = 1, lalu cetak $i selama $ikurang dari 6:  
```php
<?php  
$i = 1;

do {
  echo $i;
  $i++;
} while ($i < 6);
?>  
```

## Attribute
### Pernyataan Break PHP
Dengan pernyataan `break` tersebut, kita dapat menghentikan perulangan meskipun kondisinya masih benar:  
Contoh:
Hentikan perulangan ketika $inilainya 3
```php
$i = 1;
do {
  if ($i == 3) break;
  echo $i;
  $i++;
} while ($i < 6);
```
### Pernyataan Continue PHP
Dengan pernyataan `continue` tersebut, kita dapat melewati iterasi saat ini dan melanjutkan ke iterasi berikutnya:  
Contoh: Lewati, dan lanjutkan ke iterasi berikutnya jika $inilainya 3
```php
$i = 0;
do {
  $i++;
  if ($i == 3) continue;
  echo $i;
} while ($i < 6);
```

## Example
### Code Snippet 1
```php
<?php
$i = 1;

do {
    echo $i . "<br>";
    $i++;
} while ($i <= 5);
?>
```
### Code Snippet 2
```php
<?php
$i = 0;
$hari = ["Senin", "Selasa", "Rabu", "Kamis", "Jumat"];

do {
    echo $hari[$i] . "<br>";
    $i++;
} while ($i < count($hari));
?>
```
### Code Snippet 3
```php
<?php
$i = 1;
$total = 0;

do {
    $total += $i;
    $i++;
} while ($i <= 5);

echo "Total: " . $total;
?>
```
### Code Snippet 4
```php
<?php
$i = 2;

do {
    echo $i . "<br>";
    $i += 2;
} while ($i <= 10);
?>
```
### Code Snippet 5
```php
<?php
$i = 5;

do {
    echo $i . "<br>";
    $i--;
} while ($i >= 1);
?>
```
## Security and Privacy
Perulangan do...while merupakan struktur kontrol dalam PHP yang digunakan untuk mengatur pengulangan kode. Materi ini tidak membahas secara khusus mengenai risiko keamanan dan perlindungan privasi dalam penggunaan perulangan do...while.
Namun, penggunaan perulangan perlu memperhatikan kondisi penghentiannya agar tidak menyebabkan perulangan tanpa batas (infinite loop) yang dapat menghabiskan sumber daya server.

## Technical Summary
1. Struktur Dasar do...while
Perulangan do...while memiliki struktur dasar sebagai berikut:
```php
do {
    // Kode yang akan dijalankan
} while (kondisi);
```

Blok kode di dalam do dijalankan terlebih dahulu, kemudian kondisi pada while diperiksa untuk menentukan apakah perulangan akan dilanjutkan.

2. Karakteristik do...while
Blok kode dijalankan minimal satu kali.
Kondisi diperiksa setelah blok kode dieksekusi.
Perulangan akan terus berjalan selama kondisi bernilai true.
Perulangan berhenti ketika kondisi bernilai false.

3. Pernyataan Break
Pernyataan break digunakan untuk menghentikan perulangan secara langsung meskipun kondisi perulangan masih bernilai true.

4. Pernyataan Continue
Pernyataan continue digunakan untuk melewati sisa kode pada iterasi saat ini dan melanjutkan proses ke iterasi berikutnya.

5. Penggunaan Variabel dalam Perulangan
Variabel dapat digunakan untuk mengatur jalannya perulangan, misalnya dengan:
$i++ untuk menambah nilai variabel sebanyak 1.
$i-- untuk mengurangi nilai variabel sebanyak 1.
$i += 2 untuk menambah nilai variabel sebanyak 2.
$total += $i untuk menambahkan nilai $i ke dalam variabel $total.

## Specifications
| Komponen | Keterangan |
|---|---|
| Bahasa Pemrograman | PHP |
| Struktur Kontrol | Looping / Perulangan |
| Nama Perulangan | `do...while` |
| Kata Kunci | `do`, `while` |
| Pernyataan Penghentian | `break` |
| Pernyataan Pelewatan Iterasi | `continue` |
| Pemeriksaan Kondisi | Setelah blok kode dijalankan |
| Jumlah Eksekusi Minimum | Satu kali |
| Nilai Kondisi | Boolean (`true` atau `false`) |
| Penggunaan | Menjalankan blok kode secara berulang berdasarkan kondisi tertentu |

## Compatibility
| Komponen / Fitur | Kompatibilitas |
|---|---|
| PHP `do...while` | Didukung dalam bahasa PHP. |
| Pernyataan `break` | Dapat digunakan untuk menghentikan perulangan `do...while`. |
| Pernyataan `continue` | Dapat digunakan untuk melewati iterasi saat ini. |
| Variabel penghitung | Dapat digunakan untuk mengatur jumlah iterasi perulangan. |
| Kondisi Boolean | Digunakan untuk menentukan apakah perulangan dilanjutkan atau dihentikan. |
| Array | Dapat digunakan bersama `do...while` untuk mengakses elemen secara berurutan. |

## Reference
* W3Schools. (n.d.). PHP do while loop. https://www.w3schools.com/php/php_looping_do_while.asp
