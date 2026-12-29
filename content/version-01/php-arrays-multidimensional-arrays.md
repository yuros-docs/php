---
date: 2026-12-27T01:44:00+07:00
title: "PHP - Multidimensional Arrays"
group: "php"
sorts: 47
terms: "programming"
owner: "Aylaffaiqa"
description: "Terjemahan materi PHP Multidimensional Arrays beserta contoh penerapan kode dan output-nya."
---

## General

**PHP - Multidimensional Arrays** membahas array yang memuat satu atau lebih array di dalamnya—seperti matriks dua dimensi, array asosiatif bersarang, maupun struktur tiga dimensi. Di PHP, jumlah indeks yang digunakan untuk menunjuk sebuah elemen mencerminkan kedalaman dimensinya, dan kedalaman lebih dari tiga tingkat umumnya dihindari agar mudah dipelihara.

## Attribute

- **Judul Halaman:** PHP - Multidimensional Arrays
- **Bahasa Pemrograman:** PHP
- **Topik Utama:** Array multidimensi, array 2D & 3D, array asosiatif bersarang, loop `for` & `foreach` bersarang
- **Penulis / Penguji:** Aylaffaiqa
- **Tanggal Pembaruan:** 2026-12-27
- **Format Keluaran:** Markdown (`.md`) dengan blok kode dan blok `**Output**`

## Example

### code snipet 1

Mengakses elemen array dua dimensi menggunakan indeks baris dan kolom:

```php
<?php
$books = [
    ["Laskar Pelangi", 2005, 12],
    ["Negeri 5 Menara", 2009, 8],
    ["Bumi Manusia", 1980, 15]
];
echo $books[1][0] . " (" . $books[1][1] . ") - Stok: " . $books[1][2];
?>
```

**Output**

```text
Negeri 5 Menara (2009) - Stok: 8
```

### code snipet 2

Menelusuri matriks dengan loop `for` bersarang:

```php
<?php
$matrix = [
    [2, 4, 6],
    [8, 10, 12]
];
for ($row = 0; $row < count($matrix); $row++) {
    $baris = [];
    for ($col = 0; $col < count($matrix[$row]); $col++) {
        $baris[] = $matrix[$row][$col];
    }
    echo "Baris $row: " . implode(", ", $baris) . "\n";
}
?>
```

**Output**

```text
Baris 0: 2, 4, 6
Baris 1: 8, 10, 12
```

### code snipet 3

Menelusuri data berstruktur dengan loop `foreach` bersarang:

```php
<?php
$scores = [
    ["Rina", 88, 92],
    ["Bima", 79, 85]
];
foreach ($scores as $student) {
    echo $student[0] . ": " . implode(" | ", array_slice($student, 1)) . "\n";
}
?>
```

**Output**

```text
Rina: 88 | 92
Bima: 79 | 85
```

### code snipet 4

Mengakses nilai pada array asosiatif multidimensi:

```php
<?php
$inventory = [
    "kopi" => ["stok" => 14, "harga" => 25000],
    "teh" => ["stok" => 30, "harga" => 15000]
];
echo "Harga teh: " . $inventory["teh"]["harga"];
?>
```

**Output**

```text
Harga teh: 15000
```

### code snipet 5

Mengakses elemen pada array tiga dimensi (cabang, rak, item):

```php
<?php
$warehouse = [
    [
        ["A1", "A2"],
        ["B1", "B2"]
    ],
    [
        ["C1", "C2"],
        ["D1", "D2"]
    ]
];
echo $warehouse[1][0][1];
?>
```

**Output**

```text
C2
```

## Security and Privacy

Saat merender isi array multidimensi ke HTML menggunakan `echo` atau `foreach`, selalu lakukan *escaping* dengan `htmlspecialchars()` untuk mencegah *Cross-Site Scripting (XSS)*. Validasi keberadaan kunci/indeks (`isset()` atau `array_key_exists()`) sebelum mengakses data dari sumber eksternal agar tidak memicu *warning* atau kebocoran struktur data.

## Technical Summary

Array di PHP merupakan *ordered map* berbasis *hash table* yang mendukung *jagged/multidimensional nesting* tanpa batas dimensi tetap. Akses indeks berulang (`$arr[$i][$j]`) melakukan *lookup* bertingkat, sedangkan `count()` menghitung jumlah elemen pada dimensi terluar yang dirujuk.

## Spesifications

* **Sintaks Deklarasi:** `[ [...], [...] ]` atau `array(array(...))`
* **Akses Elemen:** `$arr[dim1][dim2]...`
* **Iterasi:** `for` bersarang, `foreach ($arr as $key => $val)` bersarang
* **Fungsi Terkait:** `count()`, `array_slice()`, `implode()`

## Compability

| Teknologi / Target | Tingkat Kompatibilitas | Catatan |
| --- | --- | --- |
| PHP 7.x / 8.x (CLI, FPM, Web Server) | Penuh | Sintaks *short array* `[]` dan `foreach` bersarang didukung penuh |
| Integrasi HTML / Template | Penuh | Cocok untuk tabel baris-kolom dan daftar bersarang |
| Serialisasi JSON (`json_encode`) | Tinggi | Array asosiatif bersarang dipetakan menjadi objek JSON |

## Reference

* The PHP Group. (2025). *Arrays*. PHP Manual. https://www.php.net/manual/en/language.types.array.php
* The PHP Group. (2025). *foreach*. PHP Manual. https://www.php.net/manual/en/control-structures.foreach.php
* W3Schools. (2025). *PHP multidimensional arrays*. W3Schools Online Web Tutorials. https://www.w3schools.com/php/php_arrays_multidimensional.asp
