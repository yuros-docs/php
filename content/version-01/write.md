---
date: 2026-12-28
title: "PHP File Create and Write"
group: "PHP"
sorts: 3
terms: "programming"
owner: "Firsya Faridah"
description: "Creating, writing, overwriting, and appending files with PHP."
---

## General

PHP bisa membuat dan menulis file. Fungsi `fopen()` membuka file, dan jika file belum ada, file akan dibuat ketika dibuka dengan mode `"w"` atau `"a"`. Isinya ditulis dengan `fwrite()`, lalu file ditutup dengan `fclose()`. Nama file tanpa folder dicari relatif terhadap direktori kerja skrip, biasanya folder tempat skrip berada.

- **Mode `"w"`**: menulis dari awal. Isi lama terhapus.
- **Mode `"a"`**: menambah di akhir. Isi lama tetap ada.

Jika kode tidak berjalan, pastikan PHP punya izin menulis ke folder tersebut.

### Contoh dari W3Schools (Diadaptasi)

#### Membuat file

```php
<?php
$file = fopen("testfile.txt", "w") or die("Unable to open file!");
fclose($file);
?>
```

Hasil: file `testfile.txt` dibuat.

#### Menulis ke file

```php
<?php
$file = fopen("newfile.txt", "w") or die("Unable to open file!");
fwrite($file, "John Doe\n");
fwrite($file, "Jane Doe\n");
fclose($file);
?>
```

Hasil: file berisi dua nama.

#### Menimpa isi file

```php
<?php
$file = fopen("newfile.txt", "w") or die("Unable to open file!");
fwrite($file, "Mickey Mouse\n");
fwrite($file, "Minnie Mouse\n");
fclose($file);
?>
```

Hasil: dua nama lama terganti.

#### Menambah isi file

```php
<?php
$file = fopen("newfile.txt", "a") or die("Unable to open file!");
fwrite($file, "Donald Duck\n");
fwrite($file, "Goofy Goof\n");
fclose($file);
?>
```

Hasil: dua nama baru ada di bawah nama sebelumnya.

## Attribute

- Fungsi: `fopen()`, `fwrite()`, `fclose()`
- Mode: `"w"` dan `"a"`
- Tingkat materi: menengah

## Example

### Code snippet 1: Membuat catatan

```php
<?php
$file = fopen("catatan.txt", "w");
fwrite($file, "Belajar PHP");
fclose($file);
?>
```

Hasil: `catatan.txt` berisi "Belajar PHP".

### Code snippet 2: Daftar belanja

```php
<?php
file_put_contents("belanja.txt", "Beras\nTelur\n");
?>
```

Hasil: satu fungsi untuk membuka, menulis, dan menutup file.

### Code snippet 3: Mencatat log

```php
<?php
file_put_contents("log.txt", "Masuk\n");
file_put_contents("log.txt", "Keluar\n", FILE_APPEND);
?>
```

Hasil: `log.txt` berisi dua baris.

### Code snippet 4: Mengecek sebelum menulis

```php
<?php
if (!file_exists("data.txt")) {
    file_put_contents("data.txt", "Data awal");
    echo "File dibuat";
} else {
    echo "File sudah ada";
}
?>
```

Hasil: file yang sudah ada tidak tertimpa.

### Code snippet 5: Penghitung kunjungan

```php
<?php
$hitung = file_exists("angka.txt") ? (int) file_get_contents("angka.txt") : 0;
$hitung++;
file_put_contents("angka.txt", (string) $hitung);
echo "Kunjungan: $hitung";
?>
```

Hasil: angka bertambah setiap skrip dijalankan.

## Security and Privacy

Jangan memakai masukan pengguna langsung sebagai nama file. Jangan menyimpan data rahasia di folder yang bisa dibuka lewat browser.

## Technical Summary

- Mode `"w"` menghapus isi lama.
- `file_put_contents()` setara dengan `fopen()`, `fwrite()`, dan `fclose()` berurutan.

## Spesifications

Perilaku fungsi file dijelaskan dalam PHP Manual.

## Compability

- **PHP 5, PHP 7, PHP 8**: Didukung

## Reference

- W3Schools. (n.d.). *PHP file create/write*. https://www.w3schools.com/php/php_file_create.asp
