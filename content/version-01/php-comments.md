---
date: 2026-12-29T09:15:00+07:00
title: "PHP Comments"
group: "php"
sorts: 1
terms: "programing"
owner: Rizziq Akbar
description: "Documentation for PHP comments covering single-line (// and #) and multi-line (/* ... */) syntax, code-ignoring techniques, and exercise answer."
---

## General
Komentar di PHP tidak dieksekusi oleh interpreter dan berfungsi untuk dokumentasi kode, catatan pengembang, serta menonaktifkan baris kode sementara saat pengujian. PHP mendukung komentar satu baris (`//` dan `#`) serta komentar multi-baris (`/* ... */`).

Untuk soal latihan (*Which one is NOT a legal PHP comment?*), jawaban yang tepat adalah `'' comment goes here` (tanda kutip tunggal ganda bukan sintaks komentar di PHP).

## Attribute

| Sintaks / Elemen | Jenis | Deskripsi |
| :--- | :--- | :--- |
| `//` | Single-line comment | Mengabaikan teks dari posisi `//` hingga akhir baris. |
| `#` | Single-line comment | Mengabaikan teks dari posisi `#` hingga akhir baris (gaya shell/hash). |
| `/* ... */` | Multi-line comment | Mengabaikan blok teks lintas baris hingga penutup `*/`. |

## Example

### 1. Komentar Satu Baris Sebelum Kode
Memberikan penjelasan ringkas sebelum pernyataan `echo`.

```php
<?php
// Output welcome message
echo 'Welcome Home!';
```

### 2. Komentar di Akhir Baris Kode
Menambahkan catatan sebaris menggunakan `//` atau `#`.

```php
<?php
echo 'Welcome Home!'; // Output welcome message
# Alternatif komentar hash
```

### 3. Komentar Multi-Baris
Mendokumentasikan blok logika atau beberapa baris sekaligus.

```php
<?php
/*
 * Menghitung ringkasan katalog
 * dan memvalidasi status item.
 */
echo 'Katalog siap';
```

### 4. Menonaktifkan Baris Kode Saat Pengujian
Mencegah eksekusi pernyataan tanpa menghapusnya.

```php
<?php
// echo 'Welcome Home!';
echo 'Versi uji aktif';
```

### 5. Menghindari Penutup `*/` di Dalam Blok Multi-Baris
Memastikan komentar blok tidak terputus lebih awal.

```php
<?php
/* Komentar blok aman tanpa karakter penutup prematur */
$status = 'ok';
```

## Security and Privacy
Jangan menaruh kredensial, kunci API, token, atau informasi sensitif di dalam komentar kode sumber karena dapat terekspos pada repositori, *bundle*, atau artefak build.

## Technical Summary
Lexer/parser PHP membuang token komentar (`T_COMMENT` dan `T_DOC_COMMENT`) saat kompilasi *bytecode* Zend Engine, sehingga tidak memengaruhi alur eksekusi maupun keluaran *runtime*.

## Spesifications
PHP Language Specification — Comments (`//`, `#`, `/* ... */`).

## Compability

| Teknologi / Target | Status Kompatibilitas | Catatan |
| :--- | :--- | :--- |
| PHP 7.x / 8.x (CLI & FPM) | Didukung penuh | Sintaks komentar standar tidak berubah. |
| Web Server (Apache / Nginx + PHP) | Didukung penuh | Komentar tidak dikirim ke keluaran HTML akhir. |
| Tooling / Static Analysis | Didukung penuh | Komentar blok dapat dibaca oleh *linter* dan *docblock parser*. |

## Reference
- W3Schools. (n.d.). *PHP Comments*. Retrieved December 29, 2026, from https://www.w3schools.com/php/php_comments.asp
- PHP Manual. (n.d.). *Comments*. Retrieved December 29, 2026, from https://www.php.net/manual/en/language.basic-syntax.comments.php
