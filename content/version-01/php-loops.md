---
date: 2026-12-28T09:18:00+07:00
title: "PHP Loops"
group: "PHP"
sorts: 41
terms: "programing"
owner: Amelia Rizkitha Lathifah
description: "Documentation and paraphrased explanation of PHP Loops including while, do...while, for, and foreach loop types with 5 custom code examples."
---

## General

**PHP Loops** (perulangan dalam PHP) digunakan untuk mengeksekusi blok kode yang sama secara berulang-ulang selama suatu kondisi tertentu bernilai benar (*true*). Perulangan sangat berguna ketika kita ingin menjalankan tugas yang repetitif tanpa harus menulis kode yang sama berkali-kali.

Halaman ini merupakan pengantar umum mengenai empat jenis perulangan utama di PHP beserta contoh implementasi dasarnya.

## Attribute

Di dalam PHP, terdapat empat jenis perulangan utama:

| Jenis Loop | Deskripsi |
| :--- | :--- |
| `while` | Menjalankan blok kode secara berulang selama kondisi yang ditentukan bernilai `true`. |
| `do...while` | Menjalankan blok kode **minimal satu kali**, lalu mengulangi perulangan selama kondisi bernilai `true`. |
| `for` | Menjalankan blok kode sebanyak jumlah iterasi yang telah ditentukan secara spesifik. |
| `foreach` | Menjalankan blok kode untuk setiap elemen yang terdapat di dalam sebuah *array*. |

## Example

Berikut adalah 5 contoh kode orisinal implementasi **PHP Loops** yang mencakup keempat jenis perulangan di PHP.

#### code snipet 1 — Perulangan `while` (Menghitung Antrean)
Menjalankan blok kode selama kondisi `$nomorAntrean <= 4` masih bernilai benar:
```php
<?php
$nomorAntrean = 1;

while ($nomorAntrean <= 4) {
    echo "Memanggil antrean nomor: " . $nomorAntrean . "\n";
    $nomorAntrean++;
}
?>
```

#### code snipet 2 — Perulangan `do...while` (Minimal Satu Kali)
Blok kode tetap dieksekusi satu kali meskipun kondisinya bernilai salah sejak awal:
```php
<?php
$sisaSaldo = 0;

do {
    echo "Saldo saat ini: Rp" . $sisaSaldo . "\n";
    $sisaSaldo += 5000;
} while ($sisaSaldo < 0);
?>
```

#### code snipet 3 — Perulangan `for` (Mencetak Kelipatan Angka)
Digunakan saat jumlah perulangan sudah diketahui secara pasti:
```php
<?php
for ($i = 2; $i <= 10; $i += 2) {
    echo "Bilangan genap: " . $i . "\n";
}
?>
```

#### code snipet 4 — Perulangan `foreach` (Indexed Array)
Menampilkan setiap elemen di dalam sebuah array satu per satu:
```php
<?php
$koleksiBuku = ["Filosofi Teras", "Atomic Habits", "Laskar Pelangi"];

foreach ($koleksiBuku as $judul) {
    echo "Judul buku: " . $judul . "\n";
}
?>
```

#### code snipet 5 — Perulangan `foreach` (Associative Array)
Menampilkan pasangan *key* dan *value* dari array asosiatif:
```php
<?php
$stokBarang = [
    "Pulpen" => 15,
    "Buku Tulis" => 8,
    "Penghapus" => 20
];

foreach ($stokBarang as $barang => $jumlah) {
    echo $barang . ": " . $jumlah . " pcs\n";
}
?>
```

## Security and Privacy

Saat menggunakan perulangan di PHP pada aplikasi nyata, pastikan kondisi terminasi (*exit condition*) selalu dapat tercapai agar tidak terjadi *infinite loop* (perulangan tanpa batas) yang dapat menghabiskan sumber daya memori atau CPU server (*Denial of Service* secara tidak sengaja).

## Technical Summary

- Perulangan (*loop*) PHP mengeksekusi blok kode berulang kali selama kondisi terpenuhi.
- PHP menyediakan empat jenis perulangan: `while`, `do...while`, `for`, dan `foreach`.
- Pilih `for` jika jumlah iterasi sudah pasti, `foreach` untuk iterasi *array*, `while` untuk pengecekan kondisi di awal, dan `do...while` jika blok kode wajib dijalankan minimal satu kali.

## Spesifications

- **Bahasa / Standar:** PHP (PHP 5 / PHP 7 / PHP 8+)
- **Konsep:** Control Structures & Loops (`while`, `do...while`, `for`, `foreach`)

## Compability

| Jenis Loop | PHP 5.x | PHP 7.x | PHP 8.x |
| :--- | :--- | :--- | :--- |
| `while`, `do...while`, `for`, `foreach` | Didukung | Didukung | Didukung |

## Reference

- W3Schools. (n.d.). *PHP Loops*. W3Schools Online Web Tutorials. https://www.w3schools.com/php/php_looping.asp
- PHP Manual. (n.d.). *Control Structures*. The PHP Group. https://www.php.net/manual/en/language.control-structures.php
