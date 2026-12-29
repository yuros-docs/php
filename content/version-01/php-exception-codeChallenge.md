---
date: 2026-12-29T19:51:00+07:00
title: "PHP Exception Code challenge"
group: "PHP"
sorts: 82
terms: "programing"
owner: "Annisa Salsabila"
description: "Example of code challenge exception in PHP"
---  

## Example
### Code Challenge 1
```php
<?php
try {
    $a = 10;
    $b = 0;

    if ($b == 0) {
        throw new Exception("Angka tidak boleh dibagi nol!");
    }

    echo $a / $b;

} catch (Exception $e) {
    echo "Terjadi kesalahan: " . $e->getMessage();
}
?>
```
### Code Challenge 2
```php
<?php
try {
    $umur = 15;

    if ($umur < 17) {
        throw new Exception("Umur belum mencukupi.");
    }

    echo "Umur memenuhi syarat.";

} catch (Exception $e) {
    echo $e->getMessage();
}
?>
```
### Code Challenge 3
```php
<?php
try {
    $nilai = 120;

    if ($nilai < 0 || $nilai > 100) {
        throw new Exception("Nilai harus antara 0 sampai 100.");
    }

    echo "Nilai ujian: " . $nilai;

} catch (Exception $e) {
    echo $e->getMessage();
}
?>
```
### Code Challenge 4
```php
<?php
try {
    $password = "abc123";

    if (strlen($password) < 8) {
        throw new Exception("Password minimal 8 karakter.");
    }

    echo "Password berhasil dibuat.";

} catch (Exception $e) {
    echo $e->getMessage();
}
?>
```
### Code Challenge 5
```php
<?php
try {
    $file = "data.txt";

    if (!file_exists($file)) {
        throw new Exception("File tidak ditemukan.");
    }

    echo "File berhasil ditemukan.";

} catch (Exception $e) {
    echo $e->getMessage();
}
?>
```

## Reference 
* W3Schools. (n.d.). PHP exceptions code challenge. https://www.w3schools.com/php/php_challenges_exceptions.asp
* W3Schools. (n.d.). PHP exceptions. https://www.w3schools.com/php/php_exceptions.asp
