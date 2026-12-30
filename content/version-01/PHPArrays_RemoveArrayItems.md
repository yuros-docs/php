---
date: 2026-12-29T09:00:00+07:00
title: "PHP Remove Array Items"
group: "PHP"
sorts: 10
terms: "programming"
owner: Syifa Nayla Putri
description: "Dokumentasi cara menghapus item array pada PHP"
---

## General

PHP menyediakan beberapa cara untuk menghapus item dari *array*. Pilihannya bergantung pada apakah item dihapus berdasarkan posisi, kunci, nilai, atau letaknya di awal dan akhir array.

## Attribute

| Atribut | Penjelasan |
|---|---|
| `array_splice()` | Menghapus berdasarkan posisi awal dan jumlah item, lalu menyusun ulang indeks angka |
| `unset()` | Menghapus berdasarkan kunci tanpa menyusun ulang indeks |
| `array_diff()` | Menghasilkan array baru tanpa nilai tertentu |
| `array_pop()` | Menghapus item terakhir |
| `array_shift()` | Menghapus item pertama |
| `array_values()` | Menyusun ulang indeks mulai dari 0 |

## Example

### code snippet 1

Menghapus beberapa item dengan `array_splice()`.

```php
<?php
$buku = ["Kamus", "Atlas", "Novel", "Komik"];
array_splice($buku, 1, 2);
print_r($buku);
```

Output:

```text
Array
(
    [0] => Kamus
    [1] => Komik
)
```

### code snippet 2

Menghapus dengan `unset()`, lalu merapikan indeks.

```php
<?php
$buku = ["Kamus", "Atlas", "Novel"];
unset($buku[1]);
print_r($buku);
print_r(array_values($buku));
```

Output:

```text
Array
(
    [0] => Kamus
    [2] => Novel
)
Array
(
    [0] => Kamus
    [1] => Novel
)
```

### code snippet 3

Menghapus item pada *associative array*.

```php
<?php
$anggota = ["nama" => "Rani", "umur" => 20, "kota" => "Bogor"];
unset($anggota["umur"]);
print_r($anggota);
```

Output:

```text
Array
(
    [nama] => Rani
    [kota] => Bogor
)
```

### code snippet 4

Menghapus berdasarkan nilai dengan `array_diff()`.

```php
<?php
$buku = ["Kamus", "Atlas", "Novel"];
$hasil = array_diff($buku, ["Atlas"]);
print_r($hasil);
```

Output:

```text
Array
(
    [0] => Kamus
    [2] => Novel
)
```

### code snippet 5

Menghapus item terakhir dan pertama.

```php
<?php
$antrean = ["Ani", "Budi", "Citra"];
$terakhir = array_pop($antrean);
$pertama = array_shift($antrean);
echo "Keluar: $pertama, $terakhir", PHP_EOL;
print_r($antrean);
```

Output:

```text
Keluar: Ani, Citra
Array
(
    [0] => Budi
)
```

## Security and Privacy

- Validasi kunci yang berasal dari pengguna sebelum dipakai untuk menghapus data.
- Pastikan pengguna berhak menghapus data tersebut.
- Menghapus item dari array hanya berlaku pada data di memori, bukan otomatis di database atau file.
- Hindari menampilkan data pribadi lewat `print_r()` atau `var_dump()` di situs publik.

## Technical Summary

- `array_splice()`, `array_pop()`, dan `array_shift()` mengubah array asli.
- `array_diff()` tidak mengubah array asli, melainkan mengembalikan array baru.
- `unset()` dan `array_diff()` mempertahankan kunci lama, sehingga indeks bisa berlubang.
- `array_shift()` menyusun ulang indeks angka.

## Spesifications

| Spesifikasi | Keterangan |
|---|---|
| Bahasa | PHP |
| Lingkungan uji | PHP 8.3.6 (CLI) |
| Sintaks `[]` | Tersedia sejak PHP 5.4 |
| Ekstensi file | `.php` |

## Compatibility

| Teknologi | Keterangan |
|---|---|
| Apache dan Nginx | Dapat menjalankan kode PHP ini lewat konfigurasi yang sesuai |
| JSON | Array dengan indeks berlubang menjadi objek saat diproses `json_encode()` |
| JavaScript | Padanannya antara lain `splice()`, `pop()`, `shift()`, dan `filter()` |
| Python | Padanannya antara lain `del`, `pop()`, dan `remove()` |

## Reference

- W3Schools. (n.d.). *PHP delete array items*. Retrieved December 29, 2026, from https://www.w3schools.com/php/php_arrays_remove.asp
