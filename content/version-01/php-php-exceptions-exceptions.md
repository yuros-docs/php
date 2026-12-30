---
date: 2026-12-26T04:33:00+07:00
title: "PHP Exceptions"
group: "php"
sorts: 83
terms: "programming"
owner: Noya Shafana Meshia Ave
description: "Documentation on PHP error handling using try-catch-finally, built-in exceptions, custom exceptions, InvalidArgumentException, and DivisionByZeroError."
---

## General

PHP Exceptions merupakan mekanisme untuk menangani kesalahan atau kondisi tidak normal ketika program dijalankan. Penanganan dilakukan menggunakan `try`, `catch`, dan `finally`, serta dapat memanfaatkan exception bawaan maupun exception yang dibuat sendiri.

## Attribute

- `try`: Menentukan blok kode yang berpotensi menghasilkan exception.
- `catch`: Menangkap dan menangani exception yang terjadi.
- `finally`: Menjalankan kode setelah proses `try-catch` selesai.
- `throw new Exception`: Menghasilkan exception secara manual.
- `InvalidArgumentException`: Exception untuk argumen fungsi yang tidak valid.
- `DivisionByZeroError`: Error yang terjadi ketika operasi pembagian menggunakan nol.
- `getMessage()`: Mengambil pesan exception.
- `getCode()`: Mengambil kode exception.

## Example

Latihan 1–5 pada bagian PHP Exceptions.

### Code Snippet 1 — Try, Catch, and Finally

```php
<?php
try {
    $pembagi = 0;

    if ($pembagi == 0) {
        throw new Exception("Tidak bisa dibagi dengan nol.");
    }

    echo 10 / $pembagi;
} catch (Exception $e) {
    echo "Terjadi kesalahan: " . $e->getMessage();
} finally {
    echo "<br>Program selesai.";
}
?>
```

**Output:**

```text
Terjadi kesalahan: Tidak bisa dibagi dengan nol.
Program selesai.
```

### Code Snippet 2 — InvalidArgumentException

```php
<?php
function cekUmur($umur) {
    if ($umur < 0) {
        throw new InvalidArgumentException("Umur tidak boleh negatif.");
    }

    return "Umur: " . $umur;
}

try {
    echo cekUmur(19);
    echo "<br>";
    echo cekUmur(-5);
} catch (InvalidArgumentException $e) {
    echo "Kesalahan: " . $e->getMessage();
}
?>
```

**Output:**

```text
Umur: 19
Kesalahan: Umur tidak boleh negatif.
```

### Code Snippet 3 — Custom Exception

```php
<?php
class StokException extends Exception {}

try {
    throw new StokException("Stok tidak mencukupi.");
} catch (StokException $e) {
    echo $e->getMessage();
}
?>
```

**Output:**

```text
Stok tidak mencukupi.
```

### Code Snippet 4 — DivisionByZeroError

```php
<?php
try {
    echo intdiv(10, 0);
} catch (DivisionByZeroError $e) {
    echo "Error: " . $e->getMessage();
}
?>
```

**Output:**

```text
Error: Division by zero
```

### Code Snippet 5 — getCode() and getMessage()

```php
<?php
try {
    throw new Exception("Data tidak ditemukan.", 404);
} catch (Exception $e) {
    echo "Kode: " . $e->getCode();
    echo "<br>Pesan: " . $e->getMessage();
}
?>
```

**Output:**

```text
Kode: 404
Pesan: Data tidak ditemukan.
```

## Security and Privacy

- Hindari menampilkan stack trace atau detail internal server kepada pengguna akhir di lingkungan produksi.
- Gunakan pesan kesalahan yang informatif tanpa membocorkan informasi sensitif.
- Catat detail kesalahan melalui mekanisme logging server untuk keperluan pemeriksaan.
- Tangani exception sesuai jenis kesalahannya agar program tidak berhenti secara tidak terduga.

## Technical Summary

- `try` digunakan untuk menjalankan kode yang berpotensi menghasilkan exception.
- `catch` digunakan untuk menangkap dan menangani exception.
- `finally` tetap dijalankan setelah proses `try-catch` selesai, termasuk ketika exception terjadi.
- `InvalidArgumentException` digunakan ketika argumen yang diberikan tidak sesuai.
- Custom exception dapat dibuat dengan membuat class yang mewarisi `Exception`.
- `DivisionByZeroError` merupakan turunan dari `Error`, bukan `Exception`. Keduanya termasuk dalam hierarki `Throwable`.
- `getMessage()` mengambil pesan kesalahan, sedangkan `getCode()` mengambil kode exception.

## Specifications

- Bahasa: PHP.
- Versi: PHP 7.0+ / PHP 8.x.
- Fitur: Exception handling, custom exception, dan error handling.
- Eksekusi: Membutuhkan lingkungan PHP, seperti XAMPP atau server PHP lainnya.

## Compatibility

| Aspek | Keterangan |
|---|---|
| Teknologi/versi | PHP 7.x dan PHP 8.x |
| Status | Kompatibel |
| `DivisionByZeroError` | Tersedia sejak PHP 7.0 |
| `finally` | Tersedia sejak PHP 5.5 |
| `InvalidArgumentException` | Merupakan exception bawaan PHP |

## Reference

- The PHP Group. (n.d.). *Exceptions*. PHP Manual. https://www.php.net/manual/en/language.exceptions.php

- W3Schools. (n.d.). *PHP exceptions*. https://www.w3schools.com/php/php_exceptions.asp
