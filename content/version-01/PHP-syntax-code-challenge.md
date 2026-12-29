---
date: 2026-12-28T12:00:00+07:00
title: "PHP Syntax Code Challenge"
group: "PHP"
sorts: 69
terms: "programing"
owner: "Davina Shafa Malika"
description: "A short coding challenge for practicing basic PHP syntax"
---

## General

Tantangan ini menguji sintaks dasar PHP: tag pembuka, `echo`, dan variabel.

### Instruksi
Di antara tag `<?php` dan `?>`:

1. Cetak `Hello World!` pada baris tersendiri dengan `echo`.
2. Buat variabel `$color` bernilai `red`.
3. Cetak `My car is red` di baris berikutnya memakai variabel tersebut.

### Jawaban
```php
<?php
// Write your PHP code below
echo "Hello World!<br>";
$color = "red";
echo "My car is $color";
?>
```

Hasil:

```text
Hello World!
My car is red
```

## Attribute

| Informasi | Keterangan |
|---|---|
| Topik | Code Challenge Syntax |
| Bahasa | PHP |
| Tingkat | Pemula |
| Prasyarat | Dasar HTML |
| Jalur materi | PHP TUTORIAL → PHP Syntax → Code Challenge |

## Example

###  code snipet 1: Menampilkan Sapaan
```php
<?php
echo "Selamat pagi!";
?>
```

###  code snipet 2: Memakai Variabel
```php
<?php
$nama = "Rina";
echo "Nama saya $nama";
?>
```

###  code snipet 3: Dua Baris Teks
```php
<?php
echo "Kelas XI<br>";
echo "Jurusan RPL";
?>
```

###  code snipet 4: Menggabungkan Teks
```php
<?php
$buah = "mangga";
echo "Saya suka " . $buah . ".";
?>
```

###  code snipet 5: PHP di Dalam HTML
```php
<!DOCTYPE html>
<html>
<body>
  <h1><?php echo "Jadwal Hari Ini"; ?></h1>
</body>
</html>
```

## Security and Privacy

- Tantangan ini tidak memakai data pengguna. Jika menampilkan input pengguna, gunakan `htmlspecialchars()`.

## Technical Summary

- Pernyataan PHP diakhiri titik koma.
- Variabel di dalam tanda kutip ganda diganti nilainya, sedangkan di kutip tunggal tidak.
- `<br>` membuat baris baru pada tampilan browser.

## Spesifications

- Bahasa: PHP
- Kebutuhan: server dengan interpreter PHP

## Compability

| Teknologi | Dukungan | Keterangan |
|---|---|---|
| PHP 7 dan 8 | Ya | Sintaks dasar sama |
| HTML | Ya | PHP bisa disisipkan |
| Browser | Ya | Menerima hasil olahan server |

## Reference

- The PHP Group. (n.d.). *Basic syntax*. PHP Manual. Retrieved December 28, 2026, from https://www.php.net/manual/en/language.basic-syntax.php
- W3Schools. (n.d.). *PHP syntax code challenge*. Retrieved December 28, 2026, from https://www.w3schools.com/php/php_challenges_syntax.asp
