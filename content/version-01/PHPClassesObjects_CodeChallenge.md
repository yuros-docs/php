---
date: 2026-12-29T09:00:00+07:00
title: "PHP Classes and Objects Challenge"
group: "PHP"
sorts: 97
terms: "programing"
owner: Syifa Nayla Putri
description: "Dokumentasi dan latihan class serta object pada PHP"
---

## General

*Class* adalah cetakan yang menentukan data dan kemampuan suatu benda, sedangkan *object* adalah hasil nyata dari cetakan tersebut. Satu class bisa menghasilkan banyak object dengan isi yang berbeda-beda.

## Attribute

| Atribut | Penjelasan |
|---|---|
| `class` | Kata kunci untuk membuat class |
| `new` | Membuat object dari class |
| *Property* | Variabel milik class |
| *Method* | Fungsi milik class |
| `$this` | Menunjuk object yang sedang digunakan |
| `->` | Mengakses property atau method |

## Example

### code snipet 1

Latihan 1: buat class `Buku` beserta object-nya.

```php
<?php
class Buku {
}
$buku = new Buku();
var_dump($buku instanceof Buku);
```

Output:

```text
bool(true)
```

### code snipet 2

Latihan 2: tambahkan property lalu isi nilainya.

```php
<?php
class Buku {
    public $judul;
}
$buku = new Buku();
$buku->judul = "Kamus";
echo $buku->judul, PHP_EOL;
```

Output:

```text
Kamus
```

### code snipet 3

Latihan 3: buat method untuk mengisi dan mengambil nilai.

```php
<?php
class Buku {
    public $judul;
    public function setJudul($judul) {
        $this->judul = $judul;
    }
    public function getJudul() {
        return $this->judul;
    }
}
$buku = new Buku();
$buku->setJudul("Atlas");
echo $buku->getJudul(), PHP_EOL;
```

Output:

```text
Atlas
```

### code snipet 4

Latihan 4: buat dua object dari satu class.

```php
<?php
class Anggota {
    public $nama;
}
$a = new Anggota();
$a->nama = "Rani";
$b = new Anggota();
$b->nama = "Budi";
echo $a->nama, PHP_EOL;
echo $b->nama, PHP_EOL;
```

Output:

```text
Rani
Budi
```

### code snipet 5

Latihan 5: ubah nilai property lewat method.

```php
<?php
class Rak {
    public $jumlah = 0;
    public function tambah() {
        $this->jumlah++;
    }
}
$rak = new Rak();
$rak->tambah();
$rak->tambah();
echo "Jumlah buku: ", $rak->jumlah, PHP_EOL;
```

Output:

```text
Jumlah buku: 2
```

## Security and Privacy

- Gunakan `private` atau `protected` untuk data sensitif agar tidak bisa diubah langsung dari luar.
- Validasi nilai di dalam method sebelum disimpan ke property.
- Jangan menampilkan isi object yang memuat data pribadi dengan `var_dump()` di situs publik.

## Technical Summary

- Class adalah cetakan, object adalah hasilnya.
- Setiap object menyimpan nilai property-nya sendiri.
- Method memakai `$this` untuk mengakses data milik object.

## Spesifications

| Spesifikasi | Keterangan |
|---|---|
| Bahasa | PHP |
| Lingkungan uji | PHP 8.3.6 (CLI) |
| Paradigma | *Object Oriented Programming* |
| Ekstensi file | `.php` |

## Compability

| Teknologi | Keterangan |
|---|---|
| Apache dan Nginx | Dapat menjalankan kode PHP ini lewat konfigurasi yang sesuai |
| Composer | Mendukung pemuatan class otomatis (*autoloading*) |
| Java dan C# | Memiliki konsep class dan object yang serupa |
| Python | Memiliki class, dengan `self` sebagai padanan `$this` |

## Reference

- W3Schools. (n.d.). *PHP classes and objects code challenge*. Retrieved December 29, 2026, from https://www.w3schools.com/php/php_challenges_oop_classes_objects.asp
