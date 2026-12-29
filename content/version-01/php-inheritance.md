---
date: 2026-12-28T12:00:00+07:00
title: "PHP OOP Inheritance"
group: "PHP"
sorts: 103
terms: "programing"
owner: "Davina Shafa Malika"
description: "Reusing and extending classes in PHP through inheritance"
---

## General

**Pewarisan** (*inheritance*) membuat kelas turunan bisa memakai properti dan method `public` serta `protected` milik kelas induk, sekaligus memiliki miliknya sendiri. Kelas turunan dibuat dengan kata kunci `extends`.

### Akses `protected`
Anggota `protected` bisa dipakai di dalam kelas itu dan kelas turunannya, tetapi tidak bisa dipanggil langsung dari luar. Anggota `private` tidak bisa diakses dari kelas turunan.

### Menimpa Method
Kelas turunan bisa mendefinisikan ulang method induk dengan nama yang sama (*override*), termasuk `__construct()`.

### Kata Kunci `final`
`final class` tidak bisa diwarisi, dan `final` pada method mencegah method itu ditimpa.

## Attribute

| Informasi | Keterangan |
|---|---|
| Topik | Inheritance |
| Bahasa | PHP |
| Tingkat | Menengah |
| Prasyarat | Class, object, constructor, access modifier |
| Jalur materi | PHP OOP → PHP Inheritance → Inheritance |

## Example

### Code snipet 1: Pewarisan Dasar
```php
<?php
class Hewan {
    public function makan() { echo "Sedang makan"; }
}
class Kucing extends Hewan {}

(new Kucing())->makan(); // Sedang makan
?>
```

### Code snippet 2: Method Tambahan
```php
<?php
class Kendaraan {
    public $merek = "Honda";
}
class Motor extends Kendaraan {
    public function info() { echo "Motor " . $this->merek; }
}

(new Motor())->info(); // Motor Honda
?>
```

### Code snippet 3: Properti Protected
```php
<?php
class Orang {
    protected $nama;
    public function __construct($nama) { $this->nama = $nama; }
}
class Siswa extends Orang {
    public function sapa() { echo "Halo, " . $this->nama; }
}

(new Siswa("Rina"))->sapa(); // Halo, Rina
?>
```

### Code snippet 4: Override dan parent
```php
<?php
class Pegawai {
    public function gaji() { return 3000000; }
}
class Manajer extends Pegawai {
    public function gaji() { return parent::gaji() + 2000000; }
}

echo (new Manajer())->gaji(); // 5000000
?>
```

### code Snippet 5: Method Final
```php
<?php
class Bank {
    final public function kode() { return "B01"; }
}
class Cabang extends Bank {}

echo (new Cabang())->kode(); // B01
?>
```

## Security and Privacy

- `private` dan `protected` membatasi akses dari kode lain, tetapi bukan enkripsi.
- Pakai `final` pada method penting agar perilakunya tidak diubah kelas turunan.

## Technical Summary

- Satu kelas PHP hanya bisa mewarisi satu kelas induk.
- `parent::` dipakai untuk memanggil method milik induk.

## Specifications

- Bahasa: PHP (OOP)
- Kata kunci: `extends`, `protected`, `final`, `parent`

## Compatibility

| Teknologi | Dukungan | Keterangan |
|---|---|---|
| PHP 8 | Ya | Disarankan |
| PHP 5 dan 7 | Ya | Sudah mendukung pewarisan |
| Interface dan trait | Ya | Bisa dikombinasikan |

## Reference

- The PHP Group. (n.d.). *Object inheritance*. PHP Manual. Retrieved December 28, 2026, from https://www.php.net/manual/en/language.oop5.inheritance.php
- W3Schools. (n.d.). *PHP OOP inheritance*. Retrieved December 28, 2026, from https://www.w3schools.com/php/php_oop_inheritance.asp
