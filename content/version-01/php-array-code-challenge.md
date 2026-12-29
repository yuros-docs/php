---
date: 2026-12-29T01:24:00+07:00
title: "PHP Arrays Code Challenge"
group: "PHP"
sorts: 5
terms: "programing"
owner: Ahmad Haikal Farrih
description: "Code challenge practice and explanation for creating, accessing, modifying, and adding elements to indexed arrays in PHP."
---

## General

Pada tantangan kode (*code challenge*) ini, pengguna diminta untuk mempraktikkan dasar-dasar penggunaan *indexed array* pada bahasa pemrograman PHP. *Soal* umumnya mencakup cara membuat *array* berindeks angka menggunakan `array()` atau tanda kurung siku `[]`, mengakses nilai elemen berdasarkan indeks berbasis nol, mengubah nilai elemen tertentu, menambahkan elemen baru ke akhir *array*, serta menghitung jumlah total elemen menggunakan fungsi `count()`.

Latihan ini bertujuan untuk melatih pemahaman mengenai pengelolaan sekumpulan data berurutan dalam satu variabel menggunakan indeks numerik di PHP.

## Attribute

* **Kurung siku `[]` atau `array()`**: Digunakan untuk membuat *indexed array* baru.
* **Indeks berbasis nol**: Elemen pertama selalu berada pada indeks `0`.
* **Penambahan elemen (`$arr[] = value`)**: Cara singkat untuk menambahkan elemen baru di akhir *array*.
* **Fungsi `count()`**: Digunakan untuk mengembalikan jumlah total elemen di dalam *array*.
* **Perulangan `foreach`**: Digunakan untuk membaca seluruh isi *array* secara berurutan.

## Example

### code snipet 1

Membuat *indexed array* berisi daftar nama buah dan menampilkan elemen pertama (indeks `0`).

```php
<?php
$fruits = ["Apel", "Mangga", "Jeruk"];
echo "Buah pertama: " . $fruits[0];
?>
```

**Output:**

```text
Buah pertama: Apel
```

### code snipet 2

Mengubah nilai elemen pada indeks ke-1 di dalam *array* daftar warna.

```php
<?php
$colors = ["Merah", "Biru", "Hijau"];
$colors[1] = "Kuning";
echo "Warna terbaru di indeks 1: " . $colors[1];
?>
```

**Output:**

```text
Warna terbaru di indeks 1: Kuning
```

### code snipet 3

Menambahkan elemen baru ke akhir *array* menggunakan sintaks `$cities[] = ...`.

```php
<?php
$cities = ["Jakarta", "Bandung"];
$cities[] = "Surabaya";
print_r($cities);
?>
```

**Output:**

```text
Array
(
    [0] => Jakarta
    [1] => Bandung
    [2] => Surabaya
)
```

### code snipet 4

Menghitung dan menampilkan jumlah total elemen di dalam *array* menggunakan fungsi `count()`.

```php
<?php
$scores = [80, 92, 75, 88];
echo "Jumlah nilai tercatat: " . count($scores);
?>
```

**Output:**

```text
Jumlah nilai tercatat: 4
```

### code snipet 5

Menampilkan seluruh elemen di dalam *indexed array* menggunakan perulangan `foreach`.

```php
<?php
$tools = ["Obeng", "Palu", "Kunci Inggris"];
foreach ($tools as $tool) {
    echo "- " . $tool . "\n";
}
?>
```

**Output:**

```text
- Obeng
- Palu
- Kunci Inggris
```

## Security and Privacy

Pastikan indeks yang diakses benar-benar ada (misalnya dengan `isset()`) saat menerima parameter dari pengguna agar tidak memicu *warning* pada aplikasi PHP.

## Reference

* W3Schools. (n.d.). *PHP Indexed Arrays Code Challenge*. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/php/php_challenges_arrays_indexed.asp
