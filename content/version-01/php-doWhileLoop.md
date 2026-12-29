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
### Contoh 1
```php
<?php
$i = 1;

do {
    echo $i . "<br>";
    $i++;
} while ($i <= 5);
?>
```
### Contoh 2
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
### Contoh 3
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
### Contoh 4
```php
<?php
$i = 2;

do {
    echo $i . "<br>";
    $i += 2;
} while ($i <= 10);
?>
```
### Contoh 5
```php
<?php
$i = 5;

do {
    echo $i . "<br>";
    $i--;
} while ($i >= 1);
?>
```

## Referensi
* W3Schools. (n.d.). PHP do while loop. https://www.w3schools.com/php/php_looping_do_while.asp
