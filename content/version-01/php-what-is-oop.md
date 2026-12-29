---
date: 2026-12-29T00:28:00+07:00
title: "What is OOP"
group: "PHP"
sorts: 100
terms: "programing"
owner: Ahmad Haikal Farrih
description: "Introduction to Object-Oriented Programming (OOP) in PHP, explaining classes, objects, and its advantages over procedural programming."
---

## General

*Object-Oriented Programming* (OOP) atau Pemrograman Berorientasi Objek adalah paradigma pemrograman yang berfokus pada pembuatan *object* yang berisi data (*property*) dan fungsi (*method*). Berbeda dengan pemrograman prosedural (*procedural programming*) yang menulis prosedur atau fungsi secara terpisah untuk mengolah data, OOP menggabungkan data dan perilaku ke dalam satu kesatuan yang disebut *object*.

Dalam OOP, terdapat dua konsep utama:

* **Class**: Cetak biru (*template*) yang mendefinisikan struktur data (*property*) dan perilaku (*method*).
* **Object**: Instansi nyata yang dibuat berdasarkan sebuah *class*. Setiap *object* memiliki nilai *property* sendiri, meskipun berasal dari *class* yang sama.

Keunggulan utama menggunakan OOP di PHP meliputi struktur kode yang lebih rapi dan mudah dipelihara, kecepatan eksekusi pengembangan, kemudahan penggunaan kembali kode (*reusability*), serta pengurangan pengulangan kode (prinsip *DRY - Don't Repeat Yourself*).

## Attribute

* **`class`**: Kata kunci untuk mendefinisikan sebuah cetak biru objek.
* **`new`**: Kata kunci untuk membuat instansi *object* baru dari sebuah *class*.
* **Property**: Variabel yang berada di dalam *class* untuk menyimpan data objek.
* **Method**: Fungsi yang berada di dalam *class* untuk menentukan perilaku objek.
* **`$this`**: Variabel khusus di dalam *method* untuk merujuk pada instansi *object* saat ini.

## Example

### code snipet 1

Membuat *class* sederhana bernama `Student` beserta satu *property* dan satu *method* untuk menampilkan nama.

```php
<?php
class Student {
    public $name;

    function setName($name) {
        $this->name = $name;
    }

    function getName() {
        return $this->name;
    }
}

$student1 = new Student();
$student1->setName("Haikal");
echo "Nama mahasiswa: " . $student1->getName();
?>
```

**Output:**

```text
Nama mahasiswa: Haikal
```

### code snipet 2

Membuat dua *object* berbeda dari satu *class* `Product` yang sama untuk menunjukkan bahwa setiap *object* menyimpan data secara terpisah.

```php
<?php
class Product {
    public $title;
    public $price;
}

$item1 = new Product();
$item1->title = "Keyboard";
$item1->price = 250000;

$item2 = new Product();
$item2->title = "Mouse";
$item2->price = 120000;

echo $item1->title . ": Rp" . $item1->price . "\n";
echo $item2->title . ": Rp" . $item2->price;
?>
```

**Output:**

```text
Keyboard: Rp250000
Mouse: Rp120000
```

### code snipet 3

Menggunakan *method* untuk melakukan perhitungan sederhana di dalam *class* `Rectangle`.

```php
<?php
class Rectangle {
    public $length;
    public $width;

    function calculateArea() {
        return $this->length * $this->width;
    }
}

$box = new Rectangle();
$box->length = 8;
$box->width = 5;
echo "Luas persegi panjang: " . $box->calculateArea();
?>
```

**Output:**

```text
Luas persegi panjang: 40
```

### code snipet 4

Memeriksa apakah sebuah *object* merupakan instansi dari *class* tertentu menggunakan operator `instanceof`.

```php
<?php
class Book {
    public $title;
}

$myBook = new Book();
var_dump($myBook instanceof Book);
?>
```

**Output:**

```text
bool(true)
```

### code snipet 5

Contoh *class* `BankAccount` sederhana yang menggabungkan data saldo dan *method* untuk menambah saldo.

```php
<?php
class BankAccount {
    public $balance = 0;

    function deposit($amount) {
        $this->balance += $amount;
    }

    function checkBalance() {
        return $this->balance;
    }
}

$account = new BankAccount();
$account->deposit(500000);
echo "Saldo saat ini: Rp" . $account->checkBalance();
?>
```

**Output:**

```text
Saldo saat ini: Rp500000
```

## Security and Privacy

OOP mendukung enkapsulasi (melalui *access modifier* seperti `private` dan `protected`) untuk melindungi data penting di dalam objek agar tidak diubah sembarangan dari luar *class*.

## Technical Summary

Sejak PHP 5, model objek di PHP ditulis ulang sepenuhnya untuk mendukung fitur OOP modern seperti enkapsulasi, pewarisan (*inheritance*), polimorfisme, *interface*, dan *abstract class*.

## Spesifications

* Paradigma pemrograman berorientasi objek standar di PHP.
* Memerlukan PHP 5 atau versi yang lebih baru untuk dukungan OOP penuh.

## Compability

| Teknologi | Status | Keterangan |
| :--- | :--- | :--- |
| PHP 5 / 7 / 8 | Kompatibel | Mendukung penuh seluruh fitur OOP dasar dan lanjutan. |

## Reference

* W3Schools. (n.d.). *PHP OOP - What is OOP*. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/php/php_oop_what_is.asp
