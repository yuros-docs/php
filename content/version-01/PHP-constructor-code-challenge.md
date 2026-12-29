---
date: 2026-12-27 09:00:00 +0700
title: PHP Constructor Code Challenge
group: PHP OOP
sorts: 4
terms: 
- Programming
- PHP
- OOP
- Constructor
- Class
- Object
owner:
- Shofi Naqiyya Zahida
description: Practice creating classes, constructors, and objects in PHP.
---
## General
PHP Constructor Code Challenge adalah latihan untuk memahami penggunaan constructor dalam pemrograman berorientasi objek PHP.
## Example
### 1. Contoh Code Challenge

Instruksi:
```
1. Buat class Fruit dengan properti public $name dan $color.
2. Tambahkan __construct() untuk menyimpan nilai ke dalam properti.
3. Buat object $apple dengan nilai "Apple" dan "Red".
4. Tampilkan nama dan warna buah.
```
Hasil:
```
<?php
class Fruit {
    public $name;
    public $color;

    function __construct($name, $color) {
        $this->name = $name;
        $this->color = $color;
    }
}

$apple = new Fruit("Apple", "Red");

echo $apple->name . " is " . $apple->color;
?>
```
Output:
```
Apple is Red
```
### 2. Membuat Object Car
Buat class Car dengan properti $brand dan $color. Gunakan constructor untuk mengisi nilainya.
```
<?php
class Car {
    public $brand;
    public $color;

    function __construct($brand, $color) {
        $this->brand = $brand;
        $this->color = $color;
    }
}

$car = new Car("Toyota", "Black");

echo $car->brand . " is " . $car->color;
?>
```
Output:
```
Toyota is Black
```
### 3. Membuat Object Student
Buat class Student dengan properti $name dan $age, lalu tampilkan nilainya.
```
<?php
class Student {
    public $name;
    public $age;

    function __construct($name, $age) {
        $this->name = $name;
        $this->age = $age;
    }
}

$student = new Student("Andi", 20);

echo $student->name . " is " . $student->age;
?>
```
Output:
```
Andi is 20
```
### 4. Membuat Object Book
Buat class Book dengan properti $title dan $author. Isi nilainya melalui constructor.
```
<?php
class Book {
    public $title;
    public $author;

    function __construct($title, $author) {
        $this->title = $title;
        $this->author = $author;
    }
}

$book = new Book("Laskar Pelangi", "Andrea Hirata");

echo $book->title . " by " . $book->author;
?>
```
Output:
```
Laskar Pelangi by Andrea Hirata
```
### 5. Membuat Object Phone
Buat class Phone dengan properti $name dan $price, kemudian tampilkan informasinya.
```
<?php
class Phone {
    public $name;
    public $price;

    function __construct($name, $price) {
        $this->name = $name;
        $this->price = $price;
    }
}

$phone = new Phone("Samsung", 3000000);

echo $phone->name . " costs " . $phone->price;
?>
```
Output:
```
Samsung costs 3000000
```
## Security and Privacy
PHP Constructor Code Challenge tidak secara khusus membahas keamanan dan privasi. Namun, dalam penerapan OOP, penggunaan properti dengan visibilitas yang sesuai seperti `public`, `protected`, dan `private` dapat membantu mengatur akses terhadap data object.

Data yang diberikan melalui constructor juga perlu divalidasi apabila berasal dari input pengguna.
## Technical Summary
`Constructor __construct()` digunakan untuk memberikan nilai awal pada properti saat object dibuat. Properti dapat diakses menggunakan $this, sedangkan object dibuat dengan keyword new.
## Spesifications
Spesifikasi teknologi yang digunakan meliputi:

- Programming Language: PHP.
- Programming Paradigm: Object-Oriented Programming (OOP).
- Class: Digunakan untuk mendefinisikan struktur object.
- Constructor: Menggunakan metode khusus `__construct()`.
- Properties: Digunakan untuk menyimpan nilai dalam object.
- Object Instantiation: Menggunakan keyword `new`.
- Property Access: Menggunakan operator `->` untuk mengakses properti object.
## Compability
| Component | Compatibility |
|:---|:---|
| PHP | Menggunakan bahasa pemrograman PHP yang mendukung OOP. |
| PHP 5 | Mendukung penggunaan constructor `__construct()`. |
| PHP 7 | Mendukung class, properties, object, dan constructor. |
| PHP 8 | Mendukung penggunaan constructor dan fitur OOP lainnya. |
| Web Server | Dapat dijalankan melalui server yang mendukung PHP. |
| PHP CLI | Dapat dijalankan melalui Command Line Interface PHP. |

## Reference
W3Schools. (n.d.). _PHP constructor code challenge._ [W3school](https://www.w3schools.com/php/php_challenges_oop_constructor.asp)
