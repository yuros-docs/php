---
date: 2026-12-29T19:51:00+07:00
title: "PHP Exception Code challenge"
group: "PHP"
sorts: 82
terms: "programing"
owner: "Annisa Salsabila"
description: "Example of code challenge exception in PHP"
---  

## General
PHP Exception merupakan mekanisme yang digunakan untuk menangani kesalahan atau kondisi tidak normal ketika program dijalankan. Dengan exception, programmer dapat mengidentifikasi kesalahan dan menentukan tindakan yang harus dilakukan agar program dapat menangani kondisi tersebut dengan lebih baik.

Dalam PHP, penanganan exception dapat dilakukan menggunakan `try`, `catch`, dan `throw`. Blok `try` digunakan untuk menjalankan kode yang berpotensi menimbulkan kesalahan, `throw` digunakan untuk menghasilkan exception, sedangkan `catch` digunakan untuk menangkap dan menangani exception tersebut.

## Attribute
1. `try`
   Digunakan untuk menampung kode yang berpotensi menghasilkan kesalahan atau exception.
2. `catch`
   Digunakan untuk menangkap exception yang terjadi pada blok `try` dan menjalankan instruksi penanganannya.
3. `throw`
   Digunakan untuk menghasilkan atau melempar exception ketika kondisi tertentu terpenuhi.
4. `Exception`
   Merupakan class bawaan PHP yang digunakan untuk membuat objek exception.
5. `getMessage()`
   Digunakan untuk mengambil pesan kesalahan dari objek exception.

## Example
### Code Snippet 1
```php
<?php
try {
    $a = 10;
    $b = 0;

    if ($b == 0) {
        throw new Exception("Angka tidak boleh dibagi nol!");
    }

    echo $a / $b;

} catch (Exception $e) {
    echo "Terjadi kesalahan: " . $e->getMessage();
}
?>
```
### Code Snippet 2
```php
<?php
try {
    $umur = 15;

    if ($umur < 17) {
        throw new Exception("Umur belum mencukupi.");
    }

    echo "Umur memenuhi syarat.";

} catch (Exception $e) {
    echo $e->getMessage();
}
?>
```
### Code Snippet 3
```php
<?php
try {
    $nilai = 120;

    if ($nilai < 0 || $nilai > 100) {
        throw new Exception("Nilai harus antara 0 sampai 100.");
    }

    echo "Nilai ujian: " . $nilai;

} catch (Exception $e) {
    echo $e->getMessage();
}
?>
```
### Code Snippet 4
```php
<?php
try {
    $password = "abc123";

    if (strlen($password) < 8) {
        throw new Exception("Password minimal 8 karakter.");
    }

    echo "Password berhasil dibuat.";

} catch (Exception $e) {
    echo $e->getMessage();
}
?>
```
### Code Snippet 5
```php
<?php
try {
    $file = "data.txt";

    if (!file_exists($file)) {
        throw new Exception("File tidak ditemukan.");
    }

    echo "File berhasil ditemukan.";

} catch (Exception $e) {
    echo $e->getMessage();
}
?>
```

## Security and Privacy
Penanganan exception dapat membantu menjaga kestabilan program ketika terjadi kesalahan. Namun, pesan kesalahan yang ditampilkan kepada pengguna perlu diperhatikan agar tidak mengungkapkan informasi sensitif.  
Beberapa hal yang perlu diperhatikan:
1. Hindari menampilkan informasi teknis atau detail sistem yang sensitif kepada pengguna.
2. Gunakan blok catch untuk menangani kesalahan agar program tidak langsung berhenti tanpa penanganan.
3. Jangan menyimpan password atau informasi pribadi dalam pesan exception.
4. Lakukan pencatatan kesalahan secara aman untuk membantu proses pemeriksaan dan perbaikan program.

## Technical Summary
Penanganan Exception dalam PHP
Exception digunakan untuk menangani kesalahan yang muncul ketika program dijalankan. PHP menyediakan beberapa kata kunci dan class yang dapat digunakan untuk mengelola exception.
Berikut fungsi dari masing-masing komponen:
1. try digunakan untuk menjalankan kode yang berpotensi menghasilkan exception.
2. throw digunakan untuk melempar exception ketika kondisi tertentu terpenuhi.
3. catch digunakan untuk menangkap exception yang dilempar dari blok try.
4. Exception merupakan class yang digunakan untuk membuat objek exception.
5. getMessage() digunakan untuk mengambil pesan kesalahan dari exception.

### Ringkasan
- Gunakan try untuk menempatkan kode yang berpotensi mengalami kesalahan.
- Gunakan throw untuk menghasilkan exception.
- Gunakan catch untuk menangkap dan menangani exception.
- Gunakan Exception untuk membuat objek exception.
- Gunakan getMessage() untuk menampilkan pesan kesalahan.

## Specifications
| Komponen | Keterangan |
|---|---|
| Bahasa Pemrograman | PHP |
| Konsep Utama | Exception Handling |
| Blok Pemeriksaan | `try` |
| Blok Penanganan | `catch` |
| Kata Kunci untuk Melempar Exception | `throw` |
| Class Exception | `Exception` |
| Metode Exception | `getMessage()` |
| Fungsi Pemeriksaan String | `strlen()` |
| Fungsi Pemeriksaan File | `file_exists()` |
| Jenis Kesalahan | Kondisi tidak normal yang ditentukan dalam program |
| Tujuan Penggunaan | Menangani kesalahan agar program dapat memberikan respons yang sesuai |

## Compatibility
| Fitur | Kompatibilitas |
|---|---|
| Exception Handling | Didukung sejak PHP 5. |
| `try` | Dapat digunakan untuk menjalankan blok kode yang berpotensi menghasilkan exception. |
| `catch` | Dapat digunakan untuk menangkap exception pada PHP 5 dan versi setelahnya. |
| `throw` | Didukung untuk melempar exception pada PHP 5 dan versi setelahnya. |
| `Exception` | Tersedia sebagai class bawaan PHP sejak PHP 5. |
| `getMessage()` | Dapat digunakan untuk mengambil pesan exception pada PHP 5 dan versi setelahnya. |
| `strlen()` | Merupakan fungsi bawaan PHP untuk menghitung panjang string. |
| `file_exists()` | Merupakan fungsi bawaan PHP untuk memeriksa keberadaan file atau direktori. |
| `Throwable` | Tersedia sejak PHP 7 sebagai interface dasar untuk objek yang dapat dilempar menggunakan `throw`, termasuk `Exception` dan `Error`. |

## Reference 
* W3Schools. (n.d.). PHP exceptions code challenge. https://www.w3schools.com/php/php_challenges_exceptions.asp
* W3Schools. (n.d.). PHP exceptions. https://www.w3schools.com/php/php_exceptions.asp
