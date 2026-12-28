---
date: 2026-12-28T00:49:00+07:00
title: "PHP Callback Functions"
group: "PHP"
sorts: 79
terms: "programming"
owner: "Awan Oktakirana Sasi"
description: "A complete guide to using callback functions in PHP, covering named functions, anonymous functions, and callbacks in user-defined functions."
---

## General

Di dalam PHP, **callback function** (*fungsi callback*) adalah sebuah fungsi yang diteruskan sebagai argumen ke dalam fungsi lain. Sebuah *callback function* dapat berupa:
- **Named function** (fungsi bernama) — meneruskan nama fungsi sebagai sebuah *string*.
- **Anonymous function** (fungsi anonim) — mendefinisikan fungsi secara *inline* (langsung di tempat), lalu meneruskannya sebagai argumen.

## Attribute

Berikut adalah tiga cara utama penggunaan *callback function* di dalam PHP:

1. **Use a Named Function as a Callback (Fungsi Bernama)**
   Fungsi apa pun yang sudah ada dapat digunakan sebagai *callback*. Untuk melakukannya, cukup kirimkan *string* yang berisi nama fungsi tersebut sebagai argumen ke fungsi lain (contoh: `array_map('myFunction', $numbers)`).

2. **Use an Anonymous Function as a Callback (Fungsi Anonim)**
   Fungsi anonim didefinisikan secara *inline* dan paling sering digunakan ketika Anda hanya membutuhkan fungsi satu kali pakai (*one-off function*).

3. **PHP Callbacks in User Defined Functions (Fungsi Buatan Pengguna)**
   Fungsi maupun metode buatan pengguna (*user-defined functions*) juga dapat menerima *callback function* sebagai argumen. Untuk memanggil *callback* di dalam fungsi tersebut, cukup tambahkan tanda kurung `()` pada variabel parameter dan teruskan argumennya seperti memanggil fungsi biasa (contoh: `$format($str)`).

## Example

Berikut adalah 5 contoh kode PHP yang mendemonstrasikan penggunaan *callback functions* beserta output-nya:

### code snipet 1

Menggunakan *named function* sebagai *callback* pada `array_map()` untuk mengkuadratkan setiap angka:

```php
<?php
// Definisi fungsi callback bernama
function myFunction($n) {
  return $n * $n;
}

// Array angka yang akan dikalikan
$numbers = [1, 2, 3, 4, 5];

// Menggunakan array_map dengan myFunction sebagai callback
print_r(array_map('myFunction', $numbers));
?>
```

**Output:**
```text
Array
(
    [0] => 1
    [1] => 4
    [2] => 9
    [3] => 16
    [4] => 25
)
```

### code snipet 2

Menggunakan *anonymous function* secara *inline* sebagai *callback* pada `array_map()`:

```php
<?php
$numbers = [1, 2, 3, 4, 5];
$res = array_map(function($n) { return $n * $n; }, $numbers);
print_r($res);
?>
```

**Output:**
```text
Array
(
    [0] => 1
    [1] => 4
    [2] => 9
    [3] => 16
    [4] => 25
)
```

### code snipet 3

Menjalankan *callback* di dalam fungsi buatan pengguna (*user-defined function*):

```php
<?php
function exclaim($str) {
  return $str . "! ";
}

function ask($str) {
  return $str . "? ";
}

function printFormatted($str, $format) {
  echo $format($str);
}

// Meneruskan "exclaim" dan "ask" sebagai callback ke printFormatted()
printFormatted("Hello world", "exclaim");
printFormatted("Hello world", "ask");
?>
```

**Output:**
```text
Hello world! Hello world? 
```

### code snipet 4

Menggunakan *anonymous function* untuk menghitung panjang karakter setiap *string* di dalam array:

```php
<?php
$fruits = ["Apel", "Jeruk", "Mangga"];
$lengths = array_map(function($item) {
  return strlen($item);
}, $fruits);

print_r($lengths);
?>
```

**Output:**
```text
Array
(
    [0] => 4
    [1] => 5
    [2] => 6
)
```

### code snipet 5

Contoh fungsi buatan sendiri yang memodifikasi angka menggunakan *callback*:

```php
<?php
function tambahSepuluh($angka) {
  return $angka + 10;
}

function kaliDua($angka) {
  return $angka * 2;
}

function prosesAngka($nilai, $operasi) {
  return $operasi($nilai);
}

echo prosesAngka(5, "tambahSepuluh") . "\n";
echo prosesAngka(5, "kaliDua");
?>
```

**Output:**
```text
15
10
```

## Security and Privacy

Saat menerima nama *callback function* berupa *string* dari luar (terutama jika berasal dari input pengguna), **jangan pernah** meneruskannya langsung ke pemanggilan variabel fungsi (`$callback()`) tanpa validasi menggunakan daftar izin (*allowlist*) atau pemeriksaan `is_callable()`. Hal ini mencegah risiko eksekusi fungsi berbahaya secara tidak sengaja.

## Technical Summary

Di PHP, *callback* dapat diteruskan sebagai *string* nama fungsi (*named function*) maupun definisi fungsi langsung (*anonymous function*). Fungsi bawaan seperti `array_map()` sangat mengandalkan *callback* untuk memproses setiap elemen *array*, sementara fungsi buatan pengguna dapat memanggil *callback* dengan menambahkan tanda kurung pada variabel parameternya (`$format($str)`).

## Spesifications

| Jenis Callback | Cara Meneruskan | Keterangan |
| :--- | :--- | :--- |
| Named Function | Nama fungsi sebagai *string* (mis. `'myFunction'`) | Menggunakan kembali fungsi yang sudah didefinisikan |
| Anonymous Function | Definisi *inline* `function($n) { ... }` \vert{} Cocok untuk fungsi satu kali pakai (*one-off*) \vert{} \vert{} User-defined Callback \vert{} Parameter dipanggil dengan `()` (mis. `$format($str)`) \vert{} Memungkinkan fungsi buatan sendiri menerima logika dinamis \vert{}  ## Compability  \vert{} Penggunaan \vert{} Dukungan PHP \vert{} \vert{} :--- \vert{} :--- \vert{} \vert{} `array_map('namaFungsi', $array)` | Didukung penuh di seluruh versi PHP modern |
| `array_map(function($n){...},$array)` | Didukung penuh sejak PHP 5.3+ |
| Pemanggilan `$callback($arg)` | Didukung penuh di seluruh versi PHP modern |

## Reference

- W3Schools. (n.d.). *PHP Callback Functions*. Retrieved December 28, 2026, from https://www.w3schools.com/php/php_callback_functions.asp
