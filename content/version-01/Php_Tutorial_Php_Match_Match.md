---
date: 2026-12-29T21:04:00+07:00
title: PHP Match
group: php
sorts: 45
terms: programing
owner: Ammadhita Aurelia Putri
description: An explanation of how to use the `match` expression in PHP to compare a value against multiple conditions and produce a result based on the matching condition.
---

## General

`match` merupakan salah satu expression dalam PHP yang digunakan untuk memeriksa suatu nilai terhadap beberapa kemungkinan kondisi. Fungsinya mirip dengan pernyataan `switch`, tetapi memiliki penulisan yang lebih ringkas dan hasil yang dapat langsung disimpan ke dalam sebuah variabel.

Fitur `match` mulai tersedia pada PHP 8.0. Salah satu kelebihannya adalah menggunakan perbandingan ketat (*strict comparison*), yaitu `===`, sehingga nilai dan tipe datanya harus sesuai dengan kondisi yang diperiksa.

Beberapa perbedaan antara `match` dan `switch` adalah:

1. **Penulisan lebih sederhana**: `match` memiliki susunan kode yang lebih ringkas dan mudah dibaca.
2. **Menghasilkan nilai**: `match` dapat mengembalikan nilai, sedangkan `switch` tidak menghasilkan nilai secara langsung.
3. **Berhenti secara otomatis**: setelah menemukan kondisi yang cocok, `match` akan berhenti secara otomatis sehingga tidak memerlukan `break;`.
4. **Perbandingan ketat**: `match` menggunakan perbandingan `===`, sedangkan `switch` menggunakan perbandingan `==`.

### Sintaks Match

Bentuk dasar penulisan `match` adalah sebagai berikut:

```php
$result = match($expression) {
    condition1 => returnvalue1,
    condition2 => returnvalue2,
    condition3, condition4 => returnvalue3,
    default => defaultvalue,
};
```

Keterangan:

- `$result` merupakan variabel untuk menyimpan hasil dari `match`.
- `$expression` merupakan nilai yang akan diperiksa.
- `condition` merupakan kondisi atau nilai pembanding.
- `returnvalue` merupakan nilai yang dihasilkan jika kondisi cocok.
- `default` merupakan kondisi cadangan yang digunakan ketika tidak ada kondisi lain yang sesuai.

## Attribute

`match` bukan atribut HTML, melainkan expression dalam PHP. Beberapa bagian penting yang digunakan dalam penulisannya adalah:

| Bagian | Fungsi |
|---|---|
| `match` | Memulai expression untuk mencocokkan nilai dengan beberapa kondisi. |
| `$expression` | Nilai yang akan dibandingkan. |
| `=>` | Menghubungkan kondisi dengan nilai hasilnya. |
| `,` | Memisahkan beberapa nilai yang menggunakan hasil yang sama. |
| `default` | Menentukan hasil ketika tidak ada kondisi yang cocok. |
| `;` | Mengakhiri pernyataan setelah expression selesai ditulis. |

## Example

### Code Snippet 1 – Menentukan Warna Favorit

Contoh ini menggunakan `match` untuk memeriksa warna favorit. Setiap warna memiliki hasil berupa pesan yang berbeda. Jika warna tidak sesuai dengan pilihan yang tersedia, bagian `default` akan digunakan.

```php
<?php
$favcolor = "red";

$text = match($favcolor) {
    "red" => "Your favorite color is red!",
    "blue" => "Your favorite color is blue!",
    "green" => "Your favorite color is green!",
    default => "Your favorite color is neither red, blue, nor green!",
};

echo $text;
?>
```

**Output:**

```text
Your favorite color is red!
```

### Code Snippet 2 – Mengelompokkan Beberapa Nilai

`match` dapat mencocokkan beberapa nilai sekaligus dengan menggunakan tanda koma. Dengan cara ini, beberapa kondisi dapat menghasilkan pesan yang sama tanpa harus menuliskan hasilnya berulang kali.

```php
<?php
$day = 3;

$text = match($day) {
    1, 2, 3, 4, 5 => "The week feels so long!",
    6, 0 => "Weekends are best!",
    default => "Invalid day",
};

echo $text;
?>
```

**Output:**

```text
The week feels so long!
```

### Code Snippet 3 – Menggunakan Default sebagai Kondisi Cadangan

Bagian `default` digunakan untuk menangani nilai yang tidak cocok dengan kondisi lainnya. Contoh ini memeriksa pilihan warna dan menampilkan pesan cadangan jika warna yang dimasukkan tidak tersedia.

```php
<?php
$color = "yellow";

$result = match($color) {
    "red" => "Warna merah dipilih",
    "blue" => "Warna biru dipilih",
    "green" => "Warna hijau dipilih",
    default => "Warna tidak tersedia",
};

echo $result;
?>
```

**Output:**

```text
Warna tidak tersedia
```

### Code Snippet 4 – Menentukan Kategori Nilai

Contoh ini menggunakan `match` untuk menentukan kategori berdasarkan nilai yang diberikan. Beberapa nilai dapat dikelompokkan agar menghasilkan kategori yang sama.

```php
<?php
$score = 85;

$result = match($score) {
    90, 100 => "Sangat Baik",
    80, 85 => "Baik",
    70, 75 => "Cukup",
    default => "Perlu Ditingkatkan",
};

echo $result;
?>
```

**Output:**

```text
Baik
```

### Code Snippet 5 – Menangani Kondisi yang Tidak Cocok

Jika tidak ada kondisi yang sesuai dan `default` tidak disediakan, expression `match` akan menghasilkan exception bernama `UnhandledMatchError`. Contoh berikut menggunakan `try` dan `catch` untuk menangani keadaan tersebut.

```php
<?php
$favcolor = "pink";

try {
    $text = match($favcolor) {
        "red" => "Your favorite color is red!",
        "blue" => "Your favorite color is blue!",
        "green" => "Your favorite color is green!",
    };

    echo $text;
} catch (\UnhandledMatchError $e) {
    echo "Tidak ada kondisi yang cocok.";
}
?>
```

**Output:**

```text
Tidak ada kondisi yang cocok.
```

## Security and Privacy

Penggunaan `match` perlu memperhatikan kesesuaian nilai dan tipe data karena expression ini menggunakan perbandingan ketat, serta menyediakan `default` agar nilai yang tidak cocok dapat ditangani dengan baik.

## Technical Summary

`match` merupakan expression PHP yang digunakan untuk membandingkan satu nilai dengan beberapa kondisi dan menghasilkan nilai berdasarkan kecocokan yang ditemukan. Fitur ini tersedia sejak PHP 8.0, menggunakan perbandingan ketat (`===`), berhenti secara otomatis setelah menemukan kecocokan, dan dapat mengelompokkan beberapa nilai dalam satu kondisi. Jika tidak ditemukan kondisi yang cocok dan tidak tersedia `default`, PHP akan menghasilkan `UnhandledMatchError`.

## Spesifications

| Keterangan | Penjelasan |
|---|---|
| Nama fitur | `match` expression |
| Bahasa pemrograman | PHP |
| Versi tersedia | PHP 8.0 |
| Jenis | Expression |
| Perbandingan | Strict comparison (`===`) |
| Hasil | Mengembalikan nilai |
| Kondisi cadangan | `default` |
| Penanganan tanpa kecocokan | `UnhandledMatchError` |

## Compability

`match` dapat digunakan pada PHP versi 8.0 atau yang lebih baru. Fitur ini memiliki fungsi yang mirip dengan `switch`, tetapi menggunakan perbandingan ketat, menghasilkan nilai, dan tidak memerlukan `break;` setelah kondisi yang cocok ditemukan.

## Reference

W3Schools. (n.d.). *PHP match expression*. https://www.w3schools.com/php/php_match.asp
