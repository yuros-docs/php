---
date: 2026-12-28T09:00:00+07:00
title: "PHP Static Methods Code Challenge"
group: "PHP"
sorts: 107
terms: "programing"
owner: "Kaesya Nursafitri"
description: "Resolving the challenges of using static methods in PHP."
---
## General
PHP Static Methods Code Challenge merupakan latihan untuk menguji pemahaman mengenai penggunaan static method dalam PHP. Pada tantangan ini, pengguna diminta membuat sebuah class bernama `Calc` yang memiliki method `add($a, $b)`.

Method tersebut harus menggunakan akses `public static` dan berfungsi untuk menjumlahkan dua nilai. Setelah dibuat, method dipanggil secara langsung melalui nama class tanpa perlu membuat objek terlebih dahulu.

Tantangan ini meminta pengguna menjalankan dua pemanggilan method, yaitu `Calc::add(5, 7)` dan `Calc::add(10, 20)`. Hasil dari masing-masing pemanggilan harus ditampilkan pada baris yang berbeda.

## Attribute
Komponen yang digunakan dalam tantangan ini meliputi:

- `public`: Menentukan bahwa method dapat diakses dari luar class.
- `static`: Menandakan bahwa method dapat dipanggil tanpa membuat objek.
- `add($a, $b)`: Method dengan dua parameter untuk menerima nilai yang akan dijumlahkan.
- `Calc::add()`: Cara memanggil static method melalui nama class menggunakan operator `::`.

## Example
### code snippet 1: Static Method untuk Penjumlahan

**Code:**
```php
<?php
class Calc {
    public static function add($a, $b) {
        return $a + $b;
    }
}

echo Calc::add(5, 7) . "\n";
echo Calc::add(10, 20);
?>
```

**Output:**
```text
12
30
```
## Security and Privacy
Tidak ada pembahasan mengenai security and privacy secara khusus dalam materi PHP Static Methods Code Challenge pada W3Schools.
## Technical Summary
Tantangan ini menggunakan konsep static method dalam PHP. Method dibuat di dalam class `Calc` dengan kata kunci `public static`. Pemanggilan dilakukan menggunakan operator `::` tanpa membuat objek. Method `add($a, $b)` mengembalikan hasil penjumlahan dari dua parameter.
## Spesifications
Berdasarkan instruksi pada W3Schools, ketentuan coding challenge adalah:

- Nama class: `Calc`
- Method: `add($a, $b)`
- Akses method: `public static`
- Fungsi method: Mengembalikan hasil penjumlahan dua nilai.
- Pemanggilan method: `Calc::add()`
- Tidak membuat objek dari class.
- Hasil ditampilkan pada baris terpisah.
## Compability
W3Schools tidak mencantumkan informasi kompatibilitas atau versi minimum PHP secara khusus pada halaman tantangan ini.
## Reference
- W3Schools. (n.d.). *PHP Static Methods Code Challenge*. Retrieved December 28, 2026, from https://www.w3schools.com/php/php_challenges_oop_static_methods.asp
