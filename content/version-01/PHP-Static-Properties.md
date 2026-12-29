---
date: 2026-12-28T21:50:16+07:00
title: "PHP OOP Static Properties"
group: "PHP"
sorts: 109
terms: "programing"
owner: hasan sabiq
description: "Regarding the use of static properties in object-oriented programming (OOP) in PHP."
---

## General

Dalam pemrograman berorientasi objek (OOP) di PHP, **static properties** adalah properti yang menempel langsung pada *class*, bukan pada *instance* (objek) tertentu. Artinya, kamu dapat mem baca atau mengubah nilainya tanpa harus membuat objek terlebih dahulu menggunakan `new`.

Properti statis dideklarasikan dengan kata kunci `static` dan diakses menggunakan operator *scope resolution* (`::`). Karena nilainya dibagi bersama di tingkat *class*, perubahan pada properti statis akan memengaruhi akses berikutnya ke properti tersebut.

Di dalam *class* yang sama, metode statis dapat mengakses properti statis mengggunakan `self::$namaProperti`. Sementara itu, *subclass* (kelas turunan) dapat mengakses properti statis dari *parent class* menggunakan `parent::$namaProperti`.

## Attribute

Berikut adalah kata kunci, operator, dan konsep utama yang berkaitan dengan *static properties* di PHP:

* `static`: Kata kunci untuk menandai properti (atau metode) agar menjadi milik *class*, bu kan milik *instance* objek.

* `::`: *Scope resolution operator* untuk mengakses properti atau metode statis dari luar maupun dalam *class*.

* `self::$prop`: Referensi ke properti statis milik *class* saat ini di dalam metode statis atau non-statis.

* `parent::$prop`: Referensi ke properti statis milik *parent class* di dalam *class* turunan.

* **Visibility Modifier** (`public`, `protected`, `private`): Mengatur hak akses properti statis (bawaannya `public` jika tidak ditulis, meeski praktik yang baik tetap menuliskannya secara eksplisit).

## Example

Berikut adalah 5 contoh kode PHP sederhana yang berbwda untuk mengilustrasikan penggunaan *static properties*:

### code snipet 1

Mendeklarasikan dan mengakses *public static property* langsung melalui nama *class*:

```php
<?php
class Kampus {
    public static $nama = "Universitas Nusantara";
}

echo Kampus::$nama;
?>
```

### code snipet 2

Mengakses *static property* dari dalam *static method* menggunakan `self::`:

```php
<?php
class Konfigurasi {
    public static $versi = "1.0.0";

    public static function infoVersi() {
        return "Versi aplikasi: " . self::$versi;
    }
}

echo Konfigurasi::infoVersi();
?>
```

### code snipet 3

Mengubah nilai *static property* dan melihat dampaknya padapemanggilan berikutnya:

```php
<?php
class Penghitung {
    public static $total = 0;
}

Penghitung::$total = 5;
echo Penghitung::$total; // Output: 5
?>
```

### code snipet 4

Mengakses *protected setatic property* milik *parent class* dari *child class* menggunakan `parent::`:

```php
<?php
class Perangkat {
    protected static $standar = "IEEE-802";
}

class Router extends Perangkat {
    public function ambilStandar() {
        return parent::$standar;
    }
}

$router = new Router();
echo $router->ambilStandar();
?>
```

### code snipet 5

Mengakses *private static property* melalui *public static getter* di dalam *class* yang sama:

```php
<?php
class KunciAplikasi {
    private static $mode = "produksi";

    public static function bacaMode() {
        return self::$mode;
    }
}

echo KunciAplikasi::bacaMode();
?>
```

## Security and Privacy

Dalam penggunaan *static properties* di PHP, perhatikan aspek ke amanan dan privasi berikut:

* **Status Global pada Request / Worker:** Nilai *static property* bertahan selama siklus hidup proses. Pada lingkungan *long-running* (seperti Swoole, RoadRunner, atau FrankenPHP), menyimpan data sensitif milik pengguna di properti statis beresiko menyebabkan kebocoran data antar-sesi (*cross-request data leak*).

* **Pembatasan Akses (`private` / `protected`):** Hindari mengekspos konfigurasi internal atau *state* sensitif sebagai `public static`; gunakan enkapsulasi lewat metode pengakses yang tervalidasi.

* **Validasi Mutasi:** Mengubah *static property* secara langsung dari luar *class* menyulitkan pelacakan perubahan *state* dan meningkatkan risiko *bug* logika.

## Technical Summary

Secara teknis, *static properties* disimpan pada tabelproperti statis milik struktur `zend_class_entry` di mesin Zend PHP, terpisah dari memori *object store* tiap *instance*. Akses menggunakan `::` menghindari kebutuhan alokasi objek, namun mengikat kode lebih kuaat ke nama *class* konkret sehingga dapat memengaruhi *testability* bila dipakai berlebihan.

## Spesifications

* **Bahasa:** PHP

* **Topik:** OOP Static Properties

* **Kata Kunci:** `static`

* **Operator Akses:** `::` (*Scope Resolution Operator*)

* **Referensi Internal:** `self::`, `parent::`

## Compability

Berikut adalah tabel kompatibilitas *static properties* PHP pada berbagai versi dan lingkungan:

| Teknologi / Platform | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **PHP 5.x** | Kompatibel | Mendukung properti statis dasar dan akses `self::` / `parent::`. |
| **PHP 7.x** | Kompatibel Penuh | Performa akses properti statis optimal pada Zend Engine 3. |
| **PHP 8.x** | Kompatibel Penuh | Didukung penuh termasuk *typed static properties* (PHP 7.4+) dan peningkatan OOP. |
| **Static Analysis / IDE** | Kompatibel Penuh | Dapat dianalisis tipe dan visibilitasnya oleh PHPStan, Psalm, dan IDE modern. |

## Reference

- W3Schools. (n.d.). *PHP OOP static properties*. W3Schools. https://www.w3schools.com/php/php_oop_static_properties.asp
