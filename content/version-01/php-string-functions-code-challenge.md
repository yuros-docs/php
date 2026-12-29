---
date: 2026-12-28T15:22:00+07:00
title: "PHP String Functions Code Challenge"
group: "PHP"
sorts: 54
terms: "programing"
owner: Amelia Rizkitha Lathifah
description: "Documentation and paraphrased explanation of the PHP String Functions Code Challenge using strlen() and str_word_count() with 5 custom code examples."
---

## General

**PHP String Functions Code Challenge** adalah latihan pemrograman singkat untuk menguji pemahaman mengenai fungsi manipulasi string dasar di PHP. Pada tantangan ini, kita diminta membuat variabel string, menghitung jumlah total karakter menggunakan fungsi `strlen()`, mencetak baris baru (`"\n"`), lalu menghitung jumlah kata di dalamnya menggunakan fungsi `str_word_count()`.

## Attribute

| Fungsi / Sintaks | Deskripsi |
| :--- | :--- |
| `$txt` | Variabel PHP untuk menyimpan nilai string. |
| `strlen(string)` | Mengembalikan jumlah panjang karakter (dalam *byte*) dari sebuah string, termasuk spasi dan tanda baca. |
| `str_word_count(string)` | Menghitung jumlah kata yang terdapat di dalam sebuah string. |
| `"\n"` | Karakter *escape* untuk membuat baris baru (*newline*) pada output teks. |
| `echo` | Perintah PHP untuk menampilkan output ke layar. |

## Example

Berikut adalah 5 contoh kode orisinal implementasi **PHP String Functions** (`strlen()` dan `str_word_count()`) termasuk penyelesaian tantangannya.

#### code snipet 1 — Solusi Tantangan (`Hello world!`)
Menyelesaikan instruksi tantangan untuk menampilkan panjang karakter (`12`) dan jumlah kata (`2`):
```php
<?php
$txt = "Hello world!";
echo strlen($txt) . "\n";
echo str_word_count($txt);
?>
```

#### code snipet 2 — Menghitung Karakter & Kata pada Kalimat Indonesia
Menerapkan `strlen()` dan `str_word_count()` pada variabel kalimat lain:
```php
<?php
$kalimat = "Belajar PHP itu menyenangkan";
echo strlen($kalimat) . "\n";         // 28
echo str_word_count($kalimat);         // 4
?>
```

#### code snipet 3 — Validasi Panjang Minimal Username
Memanfaatkan `strlen()` untuk memeriksa apakah panjang *username* memenuhi syarat:
```php
<?php
$username = "amelia";
if (strlen($username) >= 5) {
    echo "Username valid (" . strlen($username) . " karakter).";
} else {
    echo "Username terlalu pendek.";
}
?>
```

#### code snipet 4 — Menghitung Jumlah Kata pada Judul Artikel
Menggunakan `str_word_count()` untuk memeriksa kepadatan kata pada judul:
```php
<?php
$judul = "Panduan Dasar Pemrograman Web Modern";
$jumlahKata = str_word_count($judul);
echo "Judul memiliki " . $jumlahKata . " kata."; // 5 kata
?>
```

#### code snipet 5 — Menggabungkan Informasi String dalam Satu Baris
Menampilkan teks asli beserta panjang karakter dan jumlah katanya sekaligus:
```php
<?php
$pesan = "Selamat datang di kelas PHP!";
echo $pesan . "\n";
echo "Panjang: " . strlen($pesan) . ", Kata: " . str_word_count($pesan);
?>
```

## Security and Privacy

Saat menggunakan `strlen()` untuk memvalidasi input pengguna (seperti *password* atau *username*), pastikan input telah dibersihkan terlebih dahulu menggunakan `trim()` agar spasi kosong di awal atau akhir string tidak ikut dihitung sebagai karakter valid.

## Technical Summary

- Gunakan `strlen()` untuk mendapatkan total panjang karakter sebuah string (termasuk spasi dan tanda baca).
- Gunakan `str_word_count()` untuk menghitung jumlah kata di dalam string.
- Gunakan `"\n"` di dalam tanda kutip ganda (`"`) untuk menambahkan baris baru pada output CLI/teks.

## Spesifications

- **Bahasa / Standar:** PHP (PHP 5 / PHP 7 / PHP 8+)
- **Konsep:** Built-in String Functions (`strlen()`, `str_word_count()`)

## Compability

| Fungsi PHP | PHP 5.x | PHP 7.x | PHP 8.x |
| :--- | :--- | :--- | :--- |
| `strlen()` | Didukung | Didukung | Didukung |
| `str_word_count()` | Didukung | Didukung | Didukung |

## Reference

- W3Schools. (n.d.). *PHP String Functions Code Challenge*. W3Schools Online Web Tutorials. https://www.w3schools.com/php/php_string_functions.asp
- PHP Manual. (n.d.). *String Functions*. The PHP Group. https://www.php.net/manual/en/ref.strings.php
