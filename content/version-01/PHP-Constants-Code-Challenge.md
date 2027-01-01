---
date: 2026-12-27T09:00:00+07:00
title: "PHP Constants Code Challenge"
group: "PHP"
sorts: 18
terms: "programming"
owner: Maritza Rafaliandra Yudhistira
description: "Providing an Example of a PHP Constants Code Challenge"
---

## General 
Di dalam editor PHP, selesaikan tiga instruksi berikut:
1. Gunakan define() untuk membuat konstanta bernama GREETING dengan nilai Hello.
2. Gunakan keyword const untuk membuat konstanta bernama COLOR dengan nilai red.
3. Tampilkan kedua konstanta, masing-masing pada baris yang berbeda.
Agar menghasilkan

## Attribute
Greeting and Color

## Example 
### Contoh 1. 
```php
<?php
define("GREETING", "Hi!");

const COLOR = "ivory";

echo GREETING . "\n";
echo COLOR . "\n"
?>
```
**Output**
```
Hi!
ivory
```

### Contoh 2. 
```php
<?php
define("SITE_NAME", "Perpustakaan Digital");
define("SITE_URL", "www.perpusdigital.com");

echo "Nama Website: " . SITE_NAME . "\n";
echo "Alamat Website: " . SITE_URL;
?>
```
**Output**
```
Nama Website: Perpustakaan Digital
Alamat Website: www.perpusdigital.com
```

### Contoh 3. 
``` php
<?php
const SCHOOL_NAME = "SMA Negeri 1 Bekasi";
const SCHOOL_YEAR = "2026/2027";

echo "Nama Sekolah: " . SCHOOL_NAME . "\n";
echo "Tahun Ajaran: " . SCHOOL_YEAR;
?>
``` 
**Output**
```
Nama Sekolah: SMA Negeri 1 Bekasi
Tahun Ajaran: 2026/2027
```

### Contoh 4. 
```php
<?php
define("FRUITS", array("Apel", "Jeruk", "Mangga"));

echo "Buah pertama: " . FRUITS[0] . "\n";
echo "Buah kedua: " . FRUITS[1] . "\n";
echo "Buah ketiga: " . FRUITS[2];
?>
```
**Output**
```
Buah pertama: Apel
Buah kedua: Jeruk
Buah ketiga: Mangga
```

### Contoh 5. 
```php
<?php
function informasi() {
    define("GREETING", "Selamat Datang!");
}

informasi();

echo GREETING;
?>
```
**Output**
```
Selamat Datang!
```

## Security and Privacy
Bagian security and privacy tidak ada dalam halaman web

## Technical Summary 
Bagian technical summary tidak ada dalam halaman web

## Spesifications 
Bagian spesifications tidak ada dalam halaman web 

## Compability
Bagian compability tidak ada dalam halaman web

## Reference
W3Schools. (n.d.). PHP Constants Code Challenge. Retrieved Desember 28, 2026, from https://www.w3schools.com/php/php_challenges_constants.asp
