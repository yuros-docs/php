---
date: 2026-12-29T08:37:00+07:00
title: "PHP $GLOBALS"
group: "PHP Superglobals"
sorts: 65
terms: "programming"
owner: Safarah Nadia Shifa
description: "How to read and modify global variables from within functions or methods in PHP using the $GLOBALS superglobal array."
---

## General
Di PHP, variabel yang dibuat di luar fungsi tidak bisa langsung diakses dari dalam fungsi. Salah satu cara bawaan untuk mengakses variabel tersebut dari mana saja—termasuk di dalam fungsi atau method—adalah melalui array asosiatif superglobal `$GLOBALS`.

Semua variabel yang berada di lingkup global otomatis tersimpan di dalam `$GLOBALS` dengan nama variabelnya sebagai kunci (key).

## Attribute
- **Superglobal**: Tersedia secara otomatis di seluruh scope tanpa perlu kata kunci `global`.
- **Struktur**: Array asosiatif dengan nama variabel (tanpa tanda `$`) sebagai indeksnya.
- **Membaca & menulis**: Dapat dipakai baik untuk mengambil nilai maupun membuat/mengubah variabel global baru.

## Example

### code snipet 1
Mengakses variabel global dari dalam fungsi.
```php
<?php
$x = 75;

function tampilkan() {
    echo $GLOBALS['x'];
}

tampilkan();
?>
```

### code snipet 2
Menghitung dan menyimpan hasil ke variabel global baru.
```php
<?php
$a = 10;
$b = 20;

function tambah() {
    $GLOBALS['hasil'] = $GLOBALS['a'] + $GLOBALS['b'];
}

tambah();
echo $hasil; // 30
?>
```

### code snipet 3
Mengubah nilai variabel global dari dalam fungsi.
```php
<?php
$status = "offline";

function aktifkan() {
    $GLOBALS['status'] = "online";
}

aktifkan();
echo $status; // online
?>
```

### code snipet 4
Perbandingan penggunaan kata kunci `global` dengan `$GLOBALS`.
```php
<?php
$nama = "Dina";

function sapa() {
    global $nama;
    echo "Halo, " . $nama;
}

sapa();
?>
```

### code snipet 5
Memeriksa keberadaan variabel global dengan `isset()`.
```php
<?php
if (isset($GLOBALS['konfigurasi'])) {
    echo "Konfigurasi tersedia.";
} else {
    echo "Konfigurasi belum diatur.";
}
?>
```

## Security and Privacy
Terlalu sering mengandalkan `$GLOBALS` membuat alur data sulit dilacak dan rawan tertimpa secara tidak sengaja. Untuk aplikasi berskala menengah ke atas, lebih aman meneruskan data lewat parameter fungsi (*dependency injection*) atau properti class dibandingkan memodifikasi state global secara langsung.

## Technical Summary
Pada PHP 8.1 ke atas, perilaku internal `$GLOBALS` sedikit diperbarui: ia tidak lagi bisa dimodifikasi secara massal dengan cara menulis ulang seluruh array `$GLOBALS = [...]` atau mengambil referensinya secara langsung, namun pembacaan dan penulisan per elemen (`$GLOBALS['key'] = val`) tetap berjalan normal.

## Spesifications
- **Bahasa**: PHP 7.4 / 8.x
- **Kategori**: Built-in Superglobal Variable
- **Format**: Array asosiatif (`key => value`)

## Compability

| Versi PHP | Status Dukungan | Keterangan |
| --- | --- | --- |
| PHP 8.1+ | Didukung | Pembatasan modifikasi penuh `$GLOBALS` |
| PHP 8.0 | Didukung penuh | Normal |
| PHP 7.4 | Didukung penuh | Normal |

## Reference
- PHP Group. (n.d.). *$GLOBALS—Superglobals*. Retrieved December 28, 2026, from https://www.php.net/manual/en/reserved.variables.globals.php
- W3Schools. (n.d.). *PHP $GLOBALS*. Retrieved December 28, 2026, from https://www.w3schools.com/php/php_superglobals_globals.asp
