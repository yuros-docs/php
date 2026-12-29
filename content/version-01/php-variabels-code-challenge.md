---
date: 2026-12-27T01:46:00+07:00
title: "PHP Indexed Arrays Code Challenge"
group: "php"
sorts: 7
terms: "programming"
owner: "Aylaffaiqa"
description: "Terjemahan materi PHP Indexed Arrays Code Challenge beserta contoh penerapan kode dan output-nya."
---

## General

**PHP Indexed Arrays Code Challenge** menguji manipulasi dasar *indexed array* di PHP—mulai dari inisialisasi daftar berindeks nol, pembaruan elemen berdasarkan nomor indeks, hingga iterasi menggunakan `foreach` untuk menampilkan setiap nilai di baris baru.

## Attribute

- **Judul Halaman:** PHP Indexed Arrays Code Challenge
- **Bahasa Pemrograman:** PHP
- **Topik Utama:** *Indexed array*, mutasi indeks (`$fruits[1]`), loop `foreach`, `implode()`
- **Penulis / Penguji:** Aylaffaiqa
- **Tanggal Pembaruan:** 2026-12-27
- **Format Keluaran:** Markdown (`.md`) dengan blok kode dan blok `**Output**`

## Example

### code snipet 1

Penyelesaian dasar sesuai langkah tantangan dengan mengubah indeks ke-`1` lalu mencetak via `foreach`:

```php
<?php
$fruits = ["Apple", "Banana", "Cherry"];
$fruits[1] = "Mango";
foreach ($fruits as $fruit) {
    echo $fruit . "\n";
}
?>
```

**Output**

```text
Apple
Mango
Cherry
```

### code snipet 2

Mengubah elemen kedua pada *indexed array* daftar kota:

```php
<?php
$cities = ["Jakarta", "Bandung", "Surabaya"];
$cities[1] = "Yogyakarta";
foreach ($cities as $city) {
    echo $city . "\n";
}
?>
```

**Output**

```text
Jakarta
Yogyakarta
Surabaya
```

### code snipet 3

Menampilkan nomor indeks bersama nilai elemen menggunakan `foreach ($arr as $index => $val)`:

```php
<?php
$colors = ["Merah", "Kuning", "Biru"];
$colors[1] = "Hijau";
foreach ($colors as $index => $color) {
    echo "$index: $color\n";
}
?>
```

**Output**

```text
0: Merah
1: Hijau
2: Biru
```

### code snipet 4

Menambahkan elemen baru ke akhir array setelah memperbarui indeks:

```php
<?php
$drinks = ["Kopi", "Teh", "Susu"];
$drinks[1] = "Cokelat";
$drinks[] = "Matcha";
foreach ($drinks as $drink) {
    echo $drink . "\n";
}
?>
```

**Output**

```text
Kopi
Cokelat
Susu
Matcha
```

### code snipet 5

Mengumpulkan hasil iterasi `foreach` lalu menggabungkannya dengan `implode()`:

```php
<?php
$items = ["Apple", "Banana", "Cherry"];
$items[1] = "Mango";
$lines = [];
foreach ($items as $item) {
    $lines[] = $item;
}
echo implode("\n", $lines);
?>
```

**Output**

```text
Apple
Mango
Cherry
```

## Security and Privacy

Menampilkan nilai array ke konteks web menggunakan `echo` sebaiknya dilengkapi `htmlspecialchars()` jika elemen berasal dari input pengguna agar terhindar dari *Cross-Site Scripting (XSS)*. Untuk indeks dinamis, validasi batas indeks sebelum penugasan untuk mencegah *warning* atau perubahan kunci yang tidak diinginkan.

## Technical Summary

*Indexed array* di PHP memetakan kunci integer berurutan (bawaan mulai dari `0`). Penugasan `$arr[1] = "Mango"` menimpa nilai di tempat (*in-place*), sedangkan `foreach` menyalin nilai elemen secara aman tanpa mengubah posisi pointer internal array aslinya.

## Spesifications

* **Deklarasi:** `["Apple", "Banana", "Cherry"]`
* **Akses & Mutasi Indeks:** `$fruits[1] = "Mango"`
* **Append Elemen:** `$drinks[] = "Matcha"`
* **Iterasi & Penggabungan:** `foreach`, `implode("\n", $lines)`

## Compability

| Teknologi / Target | Tingkat Kompatibilitas | Catatan |
| --- | --- | --- |
| PHP 7.x / 8.x (CLI, FPM, Web Server) | Penuh | Sintaks *short array* `[]` dan `foreach` didukung penuh |
| Output Terminal / CLI | Penuh | Karakter `\n` menghasilkan baris baru langsung |
| Output Browser HTML | Parsial | Gunakan `<pre>` atau `<br>` jika ingin baris baru tampil di HTML |

## Reference

* The PHP Group. (2025). *Arrays*. PHP Manual. https://www.php.net/manual/en/language.types.array.php
* The PHP Group. (2025). *foreach*. PHP Manual. https://www.php.net/manual/en/control-structures.foreach.php
* W3Schools. (2025). *PHP indexed arrays*. W3Schools Online Web Tutorials. https://www.w3schools.com/php/php_arrays_indexed.asp
