---
date: 2026-12-27 07:00:00+07:00
title: "PHP Array Functions"
group: "PHP"
sorts: 3
terms: "Programing"
owner: "Labib Agus Priambodo"
description: "Guide to PHP built-in array functions for creating, manipulating, searching, sorting, and comparing arrays."
---

## General
PHP menyediakan puluhan fungsi bawaan (*built-in functions*) untuk memproses array. Fungsi-fungsi ini dikelompokkan berdasarkan kegunaannya: pembuatan dan pengisian array (`array()`, `range()`, `array_fill()`, `array_combine()`), manipulasi elemen (`array_push()`, `array_pop()`, `array_shift()`, `array_splice()`, `array_merge()`), pencarian (`in_array()`, `array_search()`, `array_key_exists()`), pengurutan (`sort()`, `rsort()`, `asort()`, `ksort()`, `usort()`), perbandingan (`array_diff()`, `array_intersect()`), serta iterasi dengan *callback* (`array_map()`, `array_filter()`, `array_reduce()`).

Selain itu tersedia fungsi agregasi seperti `array_sum()`, `array_product()`, dan `count()`, serta fungsi utilitas seperti `shuffle()` dan `array_rand()`. Fungsi `each()` telah usang (*deprecated*) sejak PHP 7.2.

## Attribute
Atribut dan fungsi utama yang sering digunakan dalam manipulasi array PHP:

- **`array_push()` / `array_pop()`**: Menambah/menghapus elemen di akhir array.
- **`array_shift()` / `array_unshift()`**: Menghapus/menambah elemen di awal array.
- **`array_slice()` / `array_splice()`**: Mengambil sebagian array atau menghapus/mengganti elemen.
- **`array_merge()`**: Menggabungkan dua atau lebih array.
- **`array_map()` / `array_filter()` / `array_reduce()`**: Memproses array dengan fungsi *callback*.
- **`array_diff()` / `array_intersect()`**: Membandingkan array berdasarkan nilai (atau kunci dengan varian `_assoc`/`_key`).
- **`sort()` / `rsort()` / `asort()` / `ksort()`**: Mengurutkan array berdasarkan nilai atau kunci.
- **`array_sum()` / `array_product()` / `count()`**: Agregasi nilai dan jumlah elemen.
- **`array_unique()` / `array_flip()` / `array_reverse()`**: Transformasi struktur array.

## Example

###  code snipet 1

```php
<?php
$buah = ["Apel", "Jeruk", "Mangga"];

array_push($buah, "Pisang");
echo "Setelah push: " . implode(", ", $buah) . "\n";

$terakhir = array_pop($buah);
echo "Elemen terakhir dihapus: $terakhir\n";
echo "Setelah pop: " . implode(", ", $buah) . "\n";

$terbalik = array_reverse($buah);
echo "Setelah reverse: " . implode(", ", $terbalik) . "\n";
?>
```

Output:

```text
Setelah push: Apel, Jeruk, Mangga, Pisang
Elemen terakhir dihapus: Pisang
Setelah pop: Apel, Jeruk, Mangga
Setelah reverse: Mangga, Jeruk, Apel
```

###  code snipet 2

```php
<?php
$angka = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

$genap = array_filter($angka, function($n) {
    return $n % 2 == 0;
});

$dikali = array_map(function($n) {
    return $n * 10;
}, $angka);

echo "Angka genap: " . implode(", ", $genap) . "\n";
echo "Dikali 10: " . implode(", ", $dikali) . "\n";
?>
```

Output:

```text
Angka genap: 2, 4, 6, 8, 10
Dikali 10: 10, 20, 30, 40, 50, 60, 70, 80, 90, 100
```

###  code snipet 3

```php
<?php
$nilai = ["Andi" => 85, "Budi" => 72, "Citra" => 90];

asort($nilai);
echo "Urut berdasarkan nilai:\n";
print_r($nilai);

ksort($nilai);
echo "Urut berdasarkan kunci:\n";
print_r($nilai);
?>
```

Output:

```text
Urut berdasarkan nilai:
Array
(
    [Budi] => 72
    [Andi] => 85
    [Citra] => 90
)
Urut berdasarkan kunci:
Array
(
    [Andi] => 85
    [Budi] => 72
    [Citra] => 90
)
```

###  code snipet 4

```php
<?php
$array1 = ["a" => "merah", "b" => "hijau", "c" => "biru"];
$array2 = ["a" => "merah", "b" => "kuning", "d" => "biru"];

$diff = array_diff($array1, $array2);
echo "Perbedaan (nilai): " . implode(", ", $diff) . "\n";

$intersect = array_intersect($array1, $array2);
echo "Kesamaan (nilai): " . implode(", ", $intersect) . "\n";
?>
```

Output:

```text
Perbedaan (nilai): hijau
Kesamaan (nilai): merah, biru
```

###  code snipet 5

```php
<?php
$harga = [10000, 25000, 15000, 5000];

$total = array_sum($harga);
$produk = array_product($harga);

echo "Total harga: Rp$total\n";
echo "Produk harga: Rp$produk\n";
?>
```

Output:

```text
Total harga: Rp55000
Produk harga: Rp1875000000000
```

## Security and Privacy
- **Validasi Tipe pada Callback**: Pastikan elemen array yang diproses `array_map`/`array_filter` sudah tervalidasi agar tidak memicu error tipe atau *warning*.
- **Batas Ukuran Array**: Hindari memproses array berukuran sangat besar secara rekursif (`array_walk_recursive`) tanpa batas kedalaman untuk mencegah *memory exhaustion* (DoS).
- **Sanitasi Output**: Saat menampilkan hasil `print_r` atau `implode` ke halaman HTML, gunakan `htmlspecialchars()` untuk mencegah XSS.

## Technical Summary
- Fungsi `sort()`, `rsort()`, `usort()` mengubah indeks array menjadi numerik berurutan (0, 1, 2, ...).
- Fungsi `asort()`, `arsort()`, `ksort()`, `krsort()` mempertahankan asosiasi kunci-nilai.
- `array_map()` mempertahankan kunci array asli bila hanya satu array yang diberikan.
- `array_filter()` tanpa callback akan menghapus nilai yang bernilai *falsy* (`0`, `""`, `null`, `false`).
- Fungsi array di PHP bekerja pada salinan (*copy-on-write*) kecuali yang menerima parameter referensi (`&$array`).

## Spesifications
- **Bahasa**: PHP 8.x (Standard Library Array Functions).
- **Ekstensi**: Inti PHP (*core*, tanpa ekstensi tambahan).
- **Fungsi Usang**: `each()` deprecated sejak PHP 7.2, dihapus di PHP 8.0.
- **Fungsi Modern (PHP 8.0+)**: `array_is_list()`, `array_key_first()`, `array_key_last()`.
- **Kompleksitas Umum**: Sebagian besar fungsi O(n), sorting O(n log n), `array_diff`/`array_intersect` O(n log n) atau O(n²) tergantung implementasi.

## Compability

| Fitur / Fungsi | PHP 7.x | PHP 8.x | Catatan Kompatibilitas |
|---|---|---|---|
| Fungsi array dasar (`array_push`, `sort`, dll.) | Didukung | Didukung | Kompatibel lintas versi. |
| Arrow function di callback (`fn($x) => ...`) | PHP 7.4+ | Didukung | Lebih ringkas dari `function($x) { ... }`. |
| `array_is_list()` | Tidak didukung | PHP 8.1+ | Cek apakah array berindeks berurutan 0..n-1. |
| `each()` | Deprecated (7.2+) | Dihapus | Gunakan `foreach`. |
| Named arguments pada fungsi array | Tidak | PHP 8.0+ | Memungkinkan penamaan parameter opsional. |

## Reference

- W3Schools. (n.d.). *PHP array functions*. W3Schools. https://www.w3schools.com/php/php_arrays_functions.asp
