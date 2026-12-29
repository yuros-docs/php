---
date: 2026-12-29T02:55:00+07:00
title: "PHP OOP Access Modifiers"
group: "PHP"
sorts: 95
terms: "programing"
owner: Pajrian Dzaky Ramadhan
description: "Penjelasan mengenai modifier akses public, protected, dan private untuk properti serta metode dalam OOP PHP."
---

## General
Dalam pemrograman berorientasi objek (OOP) di PHP, properti dan method bisa diatur tingkat aksesnya menggunakan *access modifier*. Ada tiga jenis modifier di PHP:

- **`public`:** bisa diakses dari mana saja (nilai bawaan jika modifier tidak ditulis).
- **`protected`:** hanya bisa diakses di dalam class itu sendiri dan class turunannya (*subclass*).
- **`private`:** hanya bisa diakses di dalam class tempat properti atau method itu dibuat.

## Attributes
| Modifier | Di Dalam Class | Di Class Turunan | Di Luar Class |
|---|---|---|---|
| `public` | Ya | Ya | Ya |
| `protected` | Ya | Ya | Tidak |
| `private` | Ya | Tidak | Tidak |

## Example
**1. Properti dengan tiga modifier berbeda**
```php
<?php
class Fruit {
  public $name;
  protected $color;
  private $weight;
}

$mango = new Fruit();$mango->name = 'Mango'; // OK
// $mango->color = 'Yellow'; // Error
// $mango->weight = '300'; // Error
?>
```
**2. Method `public`**
```php
<?php
class Car {
  public function start() {
    echo "Mesin menyala";
  }
}
?>
```
**3. Method `protected` diakses dari turunan**
```php
<?php
class Kendaraan {
  protected function info() {
    return "Ini kendaraan";
  }
}
class Motor extends Kendaraan {
  public function tampil() {
    return $this->info();
  }
}
?>
```
**4. Method `private` hanya di dalam class**
```php
<?php
class User {
  private function rahasia() {
    return "Token internal";
  }
  public function cek() {
    return $this->rahasia();
  }
}
?>
```
**5. Getter untuk membaca properti `private`**
```php
<?php
class Akun {
  private $saldo = 100000;
  public function getSaldo() {
    return $this->saldo;
  }
}
?>
```

## Security dan Privacy
Penggunaan `private` dan `protected` menerapkan enkapsulasi sehingga data internal objek tidak mudah diubah sembarangan dari luar class.

## Technical Summary
Tiga kata kunci pengatur akses anggota class di PHP OOP: `public`, `protected`, dan `private`.

## Specification
Bagian dari OOP PHP sejak PHP 5 ke atas.

## Compatibility
Didukung di PHP 5, 7, dan 8.

## Referensi
W3Schools, *PHP OOP Access Modifiers*: https://www.w3schools.com/php/php_oop_access_modifiers.asp
