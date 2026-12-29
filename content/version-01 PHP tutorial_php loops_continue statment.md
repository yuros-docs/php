---
date: 2026-12-28T09:00:00+07:00
title: "PHP Continue Statement"
group: "PHP Continue Statement"
sorts: 1
terms: "programing"
owner: Fathimah Al Zahra
description: "Penjelasan statement continue di PHP beserta contohnya."
---

## General

Statement `continue` di PHP dipakai untuk melewati satu putaran perulangan, lalu lanjut ke putaran berikutnya.

`continue` bisa dipakai di perulangan:

- for
- while
- do...while
- foreach

### continue di for

Putaran yang sedang berjalan di perulangan `for` dilewati, lalu lanjut ke putaran berikutnya.

### continue di while

Sama seperti di `for`, putaran yang sedang berjalan di `while` dilewati.

### continue di do...while

`continue` juga bisa melewati satu putaran di `do...while`.

### continue di foreach

Di `foreach`, `continue` dipakai untuk melewati data tertentu dan lanjut ke data berikutnya.

## Attribute

| Bagian | Keterangan |
| --- | --- |
| `continue` | melewati satu putaran |
| `for` | perulangan dengan penghitung |
| `while` | berulang selama kondisi benar |
| `do...while` | dijalankan minimal satu kali |
| `foreach` | menelusuri isi array |

## Example

###  code 1

Kursi Rusak (for)

```php
<?php
for ($seat = 1; $seat <= 5; $seat++) {
    if ($seat == 3) {
        continue;
    }
    echo "Kursi $seat tersedia\n";
}
```

Output:

```
Kursi 1 tersedia
Kursi 2 tersedia
Kursi 4 tersedia
Kursi 5 tersedia
```

###  code 2

Angka Ganjil (while)

```php
<?php
$number = 0;

while ($number < 9) {
    $number++;
    if ($number % 2 == 0) {
        continue;
    }
    echo $number . "\n";
}
```

Output:

```
1
3
5
7
9
```

###  code 3

Libur Kuliah (do...while)

```php
<?php
$day = 0;

do {
    $day++;
    if ($day == 4) {
        continue;
    }
    echo "Kuliah hari ke-$day\n";
} while ($day < 5);
```

Output:

```
Kuliah hari ke-1
Kuliah hari ke-2
Kuliah hari ke-3
Kuliah hari ke-5
```

###  code  4

Stok Barang (foreach)

```php
<?php
$stock = ["Pulpen" => 12, "Buku" => 0, "Penghapus" => 5];

foreach ($stock as $item => $qty) {
    if ($qty == 0) {
        continue;
    }
    echo "$item: $qty\n";
}
```

Output:

```
Pulpen: 12
Penghapus: 5
```

###  code 5

Total Nilai Valid (foreach)

```php
<?php
$scores = [80, -1, 90, 75, 200];
$total = 0;

foreach ($scores as $score) {
    if ($score < 0 || $score > 100) {
        continue;
    }
    $total += $score;
}

echo "Total: $total\n";
```

Output:

```
Total: 245
```

## Security and Privacy

- Data dari pengguna tetap perlu divalidasi, melewati data yang salah dengan `continue` belum cukup untuk semua kasus.

## Technical Summary

Di `while` dan `do...while`, penghitung harus diubah sebelum `continue` supaya tidak terjadi perulangan tanpa henti.

## Spesifications

`continue` adalah bagian dari struktur kontrol bahasa PHP.

## Compability

| Teknologi | Keterangan |
| --- | --- |
| PHP 7 dan 8 | didukung |
| XAMPP atau server lokal | bisa dipakai untuk menjalankan |

## Reference

- The PHP Group. (n.d.). continue. PHP manual. https://www.php.net/manual/en/control-structures.continue.php
- W3Schools. (n.d.). PHP continue. https://www.w3schools.com/php/php_looping_continue.asp
