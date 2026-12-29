---
date: 2026-12-28T00:18:00+07:00
title: Array Terindeks pada PHP (PHP Indexed Arrays)
group: PHP
sorts: 8
terms: programming, php, arrays, indexed array, foreach, var_dump
owner: Muhammad Syafiq Misy'al
description: A comprehensive guide on creating, accessing, modifying values, and iterating through indexed arrays in the PHP programming language.
---

## General

Dalam pemrograman PHP, **Indexed Arrays (Array Terindeks)** adalah jenis struktur data array di mana setiap elemen atau item di dalamnya memiliki nomor indeks numerik sebagai penanda posisi. Secara otomatis, penomoran indeks di PHP dimulai dari angka nol (`0`).

Artinya, elemen pertama pada array menempati indeks `0`, elemen kedua menempati indeks `1`, elemen ketiga menempati indeks `2`, dan seterusnya secara berurutan. Struktur ini sangat berguna untuk menyimpan daftar nilai yang berurutan, seperti daftar nama merek mobil, nama buah, atau kumpulan angka.

## Attribute

Berikut adalah konsep, fungsi, serta operasi dasar yang dibahas dalam materi **PHP Indexed Arrays**:

* **Pembuatan Indexed Array (`array(...)` atau `[...]`)**: Mendeklarasikan array dengan memberikan daftar nilai yang dipisahkan koma; PHP secara otomatis menetapkan indeks numerik mulai dari `0` (misalnya `$cars = array("Volvo", "BMW", "Toyota");`).
* **Inspeksi Struktur Array (`var_dump()`)**: Fungsi bawaan PHP untuk menampilkan informasi detail struktur variabel, meliputi tipe data, jumlah total elemen, indeks masing-masing elemen, serta panjang karakter setiap nilai string.
* **Pengaksesan Elemen (`$array[index]`)**: Mengambil nilai spesifik dari dalam array dengan menyebutkan nomor indeksnya di dalam tanda kurung siku `[]` (contoh: `$cars[0]` mengambil item pertama).
* **Pengubahan Nilai Elemen (`$array[index] = value`)**: Memperbarui isi elemen pada posisi indeks tertentu dengan menugaskan nilai baru ke indeks tersebut (contoh: `$cars[1] = "Ford"`).
* **Perulangan Array (`foreach ($array as $x)`)**: Struktur kontrol perulangan yang dirancang khusus untuk menelusuri dan mencetak seluruh elemen di dalam array dari indeks pertama hingga terakhir secara otomatis tanpa perlu menghitung panjang array secara manual.

## Example

Berikut adalah 5 contoh implementasi **PHP Indexed Arrays** lengkap dengan output eksekusinya.

### Code Snippet 1: Membuat dan Menampilkan Struktur Indexed Array dengan `var_dump()`

Membuat array `$cars` berisi tiga merek mobil dan memeriksa tipe data serta nomor indeksnya menggunakan `var_dump()`.

```php
<?php
$cars = array("Volvo", "BMW", "Toyota");
var_dump($cars);
?>
```

**Output:**
```text
array(3) {
  [0]=>
  string(5) "Volvo"
  [1]=>
  string(3) "BMW"
  [2]=>
  string(6) "Toyota"
}
```

### Code Snippet 2: Mengakses Item Array Menggunakan Nomor Indeks

Mengambil dan mencetak item pertama (`indeks 0`) serta item ketiga (`indeks 2`) dari array `$cars`.

```php
<?php
$cars = array("Volvo", "BMW", "Toyota");
echo "Mobil pertama: " . $cars[0] . "\n";
echo "Mobil ketiga: " . $cars[2];
?>
```

**Output:**
```text
Mobil pertama: Volvo
Mobil ketiga: Toyota
```

### Code Snippet 3: Mengubah Nilai Item Array pada Indeks Tertentu

Mengganti nilai elemen kedua (`$cars[1]`) yang semula `"BMW"` menjadi `"Ford"`, lalu menampilkan perubahan seluruh isi array.

```php
<?php
$cars = array("Volvo", "BMW", "Toyota");
$cars[1] = "Ford";
var_dump($cars);
?>
```

**Output:**
```text
array(3) {
  [0]=>
  string(5) "Volvo"
  [1]=>
  string(4) "Ford"
  [2]=>
  string(6) "Toyota"
}
```

### Code Snippet 4: Menelusuri Seluruh Item Array dengan Perulangan `foreach`

Menggunakan perulangan `foreach` untuk membaca dan mencetak setiap nilai elemen di dalam array `$cars` secara berurutan.

```php
<?php
$cars = array("Volvo", "BMW", "Toyota");

foreach ($cars as $x) {
  echo "$x\n";
}
?>
```

**Output:**
```text
Volvo
BMW
Toyota
```

### Code Snippet 5: Menambahkan Item Baru di Akhir Array (`$cars[]`) dan Menghitung Jumlahnya (`count()`)

Menggunakan sintaks kurung siku kosong `[]` untuk menambahkan elemen baru ke indeks berikutnya secara otomatis serta menghitung total elemen dengan `count()`.

```php
<?php
$fruits = ["Apple", "Banana", "Orange"];
$fruits[] = "Pineapple"; // Otomatis masuk ke indeks [3]

echo "Total buah: " . count($fruits) . "\n";
foreach ($fruits as $index => $fruit) {
  echo "Indeks $index: $fruit\n";
}
?>
```

**Output:**
```text
Total buah: 4
Indeks 0: Apple
Indeks 1: Banana
Indeks 2: Orange
Indeks 3: Pineapple
```

## Security and Privacy

* **Validasi Batas Indeks (*Undefined Array Key Prevention*)**: Mengakses nomor indeks yang tidak ada di dalam array (misalnya mengakses `$cars[5]` pada array yang hanya memiliki 3 elemen) akan memicu peringatan *Warning: Undefined array key 5* di PHP 8+. Selalu periksa keberadaan indeks menggunakan `isset($cars[$index])` atau `array_key_exists()` sebelum memproses data dari input pengguna untuk mencegah kebocoran jalur direktori (*path disclosure*) melalui pesan *error* PHP.
* **Sanitasi Output dari Array (`htmlspecialchars()`)**: Apabila elemen di dalam *indexed array* berasal dari masukan pengguna atau basis data, pastikan untuk membungkus nilai `$x` dengan `htmlspecialchars($x, ENT_QUOTES, 'UTF-8')` saat mencetaknya ke halaman HTML dengan `echo` guna mencegah kerentanan *Cross-Site Scripting* (XSS).

## Technical Summary

* **Implementasi Hash Table Internal**: Di balik layar mesin Zend Engine PHP, seluruh array—termasuk *indexed array*—diimplementasikan sebagai *ordered hash map*. PHP tetap melacak penomoran indeks integer secara otomatis dan menyediakan optimasi khusus (*packed arrays* sejak PHP 7) untuk array berindeks berurutan agar konsumsi memori jauh lebih hemat dan eksekusi jauh lebih cepat.
* **Sintaks Pendek (`[...]`) vs `array(...)`**: Sejak PHP 5.4, pengembang dapat menggunakan sintaks kurung siku ringkas `["Volvo", "BMW", "Toyota"]` yang berperilaku 100% identik dengan fungsi konstruktor `array("Volvo", "BMW", "Toyota")`.
* **Celah Indeks (*Sparse Indexing*)**: Jika Anda menghapus elemen menggunakan `unset($cars[1])`, PHP tidak otomatis menggeser nomor indeks elemen setelahnya (indeks tetap `0` dan `2`). Untuk mengurutkan ulang indeks menjadi `0` dan `1`, gunakan fungsi `array_values($cars)`.

## Specifications

| Komponen Teknis | Spesifikasi |
| :--- | :--- |
| **Bahasa Pemrograman** | PHP (Versi 5.x, 7.x, hingga PHP 8.x) |
| **Sintaks Deklarasi** | `array("a", "b", "c")` atau `["a", "b", "c"]` |
| **Basis Penomoran Indeks** | *Zero-based indexing* (dimulai dari `0`) |
| **Perulangan Standar** | `foreach ($array as $value)` atau `foreach ($array as $key => $value)` |
| **Fungsi Inspeksi & Utilitas** | `var_dump()`, `print_r()`, `count()`, `array_push()`, `array_values()` |

## Compatibility

Tabel berikut merangkum kompatibilitas **PHP Indexed Arrays** terhadap berbagai versi PHP dan teknologi terkait:

| Teknologi / Versi PHP | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **PHP 8.0 / 8.1 / 8.2 / 8.3+** | Kompatibel Penuh | Mendukung seluruh operasi *indexed array*, dengan peningkatan performa *packed array* dan pesan error ketat untuk indeks tak terdefinisi. |
| **PHP 7.0 - 7.4** | Kompatibel Penuh | Memperkenalkan struktur internal *Zend Array* baru yang memangkas penggunaan memori hingga lebih dari 50% dibanding PHP 5. |
| **PHP 5.4 - 5.6** | Kompatibel Penuh | Memperkenalkan dukungan sintaks pendek `[...]` sebagai alternatif `array(...)`. |
| **JSON (`json_encode`)** | Kompatibel Penuh | *Indexed array* dengan urutan indeks rapat (`0, 1, 2...`) otomatis dikonversi menjadi *JSON Array* (`["Volvo","BMW","Toyota"]`). |

## Reference

* Refsnes Data. (2026). *PHP Indexed Arrays*. W3Schools. https://www.w3schools.com/php/php_arrays_indexed.asp