---
date: 2026-12-28T09:00:00+07:00
title: "PHP Create Arrays"
group: "PHP"
sorts: 7
terms: "programing"
owner: Nur Adelia Sispa
description: "Explanation of how to make an array in PHP along with example code."
---

## General

Array adalah variabel yang bisa menyimpan banyak nilai sekaligus. Di PHP, array bisa dibuat dengan fungsi `array()` atau dengan tanda kurung siku `[]`.

Array berindeks memakai nomor yang dimulai dari 0. Array asosiatif memakai key berupa nama. Array juga bisa dibuat kosong lalu diisi kemudian, atau berisi array lain (multidimensi).

## Attribute

| Istilah | Penjelasan |
|---|---|
| `array()` | Fungsi untuk membuat array |
| `[]` | Cara singkat membuat array |
| Index | Nomor urut elemen |
| Key | Nama penanda elemen |
| `=>` | Menghubungkan key dengan value |
| `count()` | Menghitung jumlah elemen |

## Example

Bentuk umum:

```php
<?php
$namaArray = array("nilai1", "nilai2");
$namaArray = ["key" => "value"];
?>
```

### code snipet 1

Daftar hari kuliah.

```php
<?php
$hari = array("Senin", "Rabu");
echo $hari[0] . "\n";
echo count($hari);
?>
```

Output:

```
Senin
2
```

### code snipet 2

Daftar minuman kantin.

```php
<?php
$minuman = ["Teh", "Kopi", "Susu"];
echo implode(", ", $minuman);
?>
```

Output:

```
Teh, Kopi, Susu
```

### code snipet 3

Data mahasiswa dengan array asosiatif.

```php
<?php
$mahasiswa = ["nama" => "Adel", "kelas" => "A"];
echo $mahasiswa["nama"] . " - kelas " . $mahasiswa["kelas"];
?>
```

Output:

```
Adel - kelas A
```

### code snipet 4

Antrean yang diisi belakangan.

```php
<?php
$antrean = [];
$antrean[] = "Rina";
$antrean[] = "Doni";
print_r($antrean);
?>
```

Output:

```
Array
(
    [0] => Rina
    [1] => Doni
)
```

### code snipet 5

Menu dan harga dengan array multidimensi.

```php
<?php
$menu = [
    ["Bakso", 12000],
    ["Soto", 15000]
];
foreach ($menu as $item) {
    echo "$item[0]: Rp$item[1]\n";
}
?>
```

Output:

```
Bakso: Rp12000
Soto: Rp15000
```

## Security and Privacy

- Periksa data dari pengguna sebelum dimasukkan ke array.
- Jangan menampilkan isi array yang berisi data pribadi dengan `print_r()` di situs yang sudah online.

## Technical Summary

- Index array dimulai dari 0.
- Satu array bisa berisi tipe data yang berbeda.
- `\n` terlihat sebagai baris baru di terminal. Di browser, gunakan `<br>`.

## Spesifications

| Item | Keterangan |
|---|---|
| Bahasa | PHP |
| Ekstensi file | `.php` |
| Tipe data | `array` |

## Compability

| Teknologi | Dukungan | Keterangan |
|---|---|---|
| PHP 5.4 ke atas | Ya | Mendukung `[]` |
| Apache, Nginx | Ya | Lewat PHP yang terpasang |
| HTML | Ya | Hasil bisa ditampilkan di halaman |

## Reference

- W3Schools. (n.d.). *PHP create arrays*. Retrieved December 28, 2026, from https://www.w3schools.com/php/php_arrays_create.asp
