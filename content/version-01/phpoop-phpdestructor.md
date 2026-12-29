---
date: 2026-12-29 13:47:00 +0700
title: PHP OOP - Destructor Method
group: PHP OOP
sorts: 101
terms: programing
owner: Salma Talitha Hidayat
description: How the __destruct() method works in object-oriented PHP
---

## General

### Fungsi __destruct()

`__destruct()` adalah metode khusus di dalam kelas yang dipanggil otomatis saat objek dihancurkan atau saat eksekusi skrip selesai. Namanya diawali dua garis bawah (`__`).

`__destruct()` merupakan kebalikan dari `__construct()`.

### Urutan Pemanggilan

Pada contoh kelas `Fruit`, menurut materi, `Banana` dicetak sebelum `Apple`. Namun, PHP tidak menjamin urutan pemanggilan destruktor di akhir skrip, jadi jangan mengandalkannya.

## Attribute

| Atribut | Keterangan |
|---|---|
| `__construct()` | Dipanggil otomatis saat objek dibuat |
| `__destruct()` | Dipanggil otomatis saat objek dihancurkan |
| `new` | Membuat objek dari kelas |
| `$this` | Merujuk objek saat ini |
| `unset()` | Menghapus variabel yang merujuk objek |

## Example

### code snipet 1

Contoh kelas `Fruit`.

```php
<?php
class Fruit {
  public $name;
  public $color;

  function __construct($name, $color) {
    $this->name = $name;
    $this->color = $color;
  }

  function __destruct() {
    echo "Nama: " . $this->name . ". Warna: " . $this->color .".<br>";
  }
}

$apple = new Fruit('Apple', 'Red');
$banana = new Fruit('Banana', 'Yellow');
?>
```

### code snipet 2

Destruktor berjalan di akhir skrip.

```php
<?php
class Pesan {
  function __destruct() {
    echo "Objek dihancurkan";
  }
}

$p = new Pesan();
echo "Skrip berjalan. ";
?>
```

### code snipet 3

Menghancurkan objek dengan `unset()`.

```php
<?php
class Pesan {
  function __destruct() {
    echo "Objek dihancurkan. ";
  }
}

$p = new Pesan();
unset($p);
echo "Skrip selesai.";
?>
```

### code snipet 4

Mengganti objek dengan `null`.

```php
<?php
class Pesan {
  function __destruct() {
    echo "Objek dihancurkan. ";
  }
}

$p = new Pesan();
$p = null;
echo "Skrip selesai.";
?>
```

### code snipet 5

`__construct()` dan `__destruct()` bersama.

```php
<?php
class Sesi {
  function __construct() {
    echo "Sesi dimulai. ";
  }

  function __destruct() {
    echo "Sesi berakhir.";
  }
}

$sesi = new Sesi();
?>
```

## Security and Privacy

Jangan mencetak data sensitif di dalam destruktor, karena akan tampil otomatis di halaman.

## Technical Summary

`__destruct()` berjalan otomatis ketika objek tidak lagi dirujuk atau skrip berakhir. Metode ini sering dipakai untuk membersihkan sumber daya.

## Spesifications

Tersedia sejak PHP 5.

## Compability

| Teknologi | Kompatibilitas |
|---|---|
| PHP 5 ke atas | Didukung |
| HTML | Hasil `echo` dapat ditampilkan di halaman |

## Reference

- W3Schools. (n.d.). *PHP OOP - destructor method*. https://www.w3schools.com/php/php_oop_destructor.asp
