---
date: 2026-12-28T09:00:00+07:00
title: "PHP Static Methods Code Challenge"
group: "PHP"
sorts: 107
terms: "programing"
owner: "Kaesya Nursafitri"
description: "Resolving the challenges of using static methods in PHP."
---
## Challenge: Static Methods
Tantangan ini meminta pengguna membuat class bernama `Calc` yang memiliki method `add($a, $b)` dengan akses `public static`. Method tersebut digunakan untuk menjumlahkan dua nilai dan mengembalikan hasilnya.

Selanjutnya, method dipanggil secara langsung melalui nama class menggunakan `Calc::add(5, 7)` dan `Calc::add(10, 20)` tanpa membuat objek. Setiap hasil penjumlahan harus ditampilkan pada baris yang berbeda.

**Code:**
```php
<?php
class Calc {
    public static function add($a, $b) {
        return $a + $b;
    }
}
echo Calc::add(5, 7) . "\n";
echo Calc::add(10, 20) . "\n";
?>
```
**Output:**
```text
12
30
```
## Reference
- W3Schools. (n.d.). *PHP Static Methods Code Challenge*. Retrieved December 28, 2026, from https://www.w3schools.com/php/php_challenges_oop_static_methods.asp
