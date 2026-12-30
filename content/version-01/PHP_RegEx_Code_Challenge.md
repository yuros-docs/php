---
date: 2026-12-30T09:00:00+07:00
title: "Code Challenge"
group: "PHP"
sorts: 52
terms: "programming"
owner: 
- "Bella Safana Azzahra"
description: "This documentation explains PHP regular expressions, including pattern matching, text searching, and text replacement using preg_match() and preg_replace()."
---

# PHP Regular Expressions Code Challenge

## General

Regular Expressions atau Regex merupakan rangkaian karakter yang digunakan untuk membentuk pola pencarian pada sebuah teks. Dalam PHP, Regex dapat dimanfaatkan untuk menemukan kata, memeriksa susunan karakter, serta mengganti atau menghapus bagian tertentu dari sebuah teks.

Regular Expressions membantu proses pengolahan teks menjadi lebih praktis karena pengguna tidak harus mencari setiap karakter secara manual. Pola yang dibuat dapat digunakan untuk menemukan huruf, angka, simbol, maupun kombinasi karakter tertentu.

Pada PHP, terdapat beberapa fungsi yang dapat digunakan bersama Regular Expressions, di antaranya:

1. **preg_match()**: Digunakan untuk mencari kecocokan pola pada sebuah teks. Fungsi ini menghasilkan nilai `1` jika pola ditemukan dan `0` jika tidak ditemukan.
2. **preg_match_all()**: Digunakan untuk mencari seluruh kecocokan pola yang terdapat dalam sebuah teks.
3. **preg_replace()**: Digunakan untuk mencari pola tertentu dan menggantinya dengan teks lain. Fungsi ini juga dapat digunakan untuk menghapus karakter.
4. **preg_split()**: Digunakan untuk memisahkan teks menjadi beberapa bagian berdasarkan pola tertentu.

Dalam tantangan W3Schools, pengguna diminta menggunakan `preg_match()` untuk mencari kata W3Schools dalam teks `Visit W3Schools`, kemudian menggunakan `preg_replace()` untuk menghapus semua angka dari teks `a1b2c3`.

Hasil yang diharapkan adalah:

```text
1
abc
```

## Attribute

Regular Expressions bukan atribut HTML, melainkan pola karakter yang digunakan dalam pengolahan teks menggunakan PHP. Pola Regex memiliki beberapa bagian penting, yaitu:

1. **Delimiter**: Karakter pembatas yang mengapit pola Regex. Garis miring `/` merupakan delimiter yang umum digunakan.
2. **Pattern**: Pola karakter yang ingin dicari atau dicocokkan dalam sebuah teks.
3. **Modifier**: Tambahan yang mengatur cara pencarian dilakukan, misalnya membedakan atau mengabaikan huruf besar dan kecil.

Contoh struktur Regex:

```php
$pattern = "/w3schools/i";
```

Keterangan:

- `/` merupakan delimiter pembuka dan penutup.
- `w3schools` merupakan pola yang dicari.
- `i` merupakan modifier yang membuat pencarian tidak membedakan huruf besar dan kecil.

Beberapa modifier yang umum digunakan:

| Modifier | Fungsi |
|---|---|
| `i` | Melakukan pencarian tanpa membedakan huruf besar dan kecil. |
| `m` | Memungkinkan pola pencarian bekerja pada beberapa baris teks. |
| `u` | Mengaktifkan pencocokan pola dengan memperhatikan karakter UTF-8. |

Selain itu, Regex memiliki beberapa pola karakter yang dapat digunakan:

| Pola | Fungsi |
|---|---|
| `[abc]` | Mencari salah satu karakter a, b, atau c. |
| `[^abc]` | Mencari karakter selain a, b, atau c. |
| `[a-z]` | Mencari huruf kecil dari a sampai z. |
| `[A-Z]` | Mencari huruf kapital dari A sampai Z. |
| `[0-9]` | Mencari angka dari 0 sampai 9. |
| `.` | Mencocokkan satu karakter apa pun, kecuali baris baru secara default. |
| `\d` | Mencocokkan satu digit angka. |
| `\s` | Mencocokkan karakter spasi atau whitespace. |
| `\w` | Mencocokkan karakter kata, seperti huruf, angka, dan garis bawah. |

## Example

### Code Snippet 1: Mencari Kata Menggunakan preg_match()

```php
<?php
$text = "Visit W3Schools";
$pattern = "/w3schools/i";

echo preg_match($pattern, $text);
?>
```

**Output:**

```text
1
```

**Penjelasan:**

Fungsi `preg_match()` digunakan untuk mencari apakah pola tertentu terdapat dalam sebuah teks. Pola `/w3schools/i` mencari kata W3Schools tanpa membedakan huruf besar dan kecil. Karena kata tersebut ditemukan dalam teks, fungsi menghasilkan angka `1`.

### Code Snippet 2: Menghapus Angka Menggunakan preg_replace()

```php
<?php
$text = "a1b2c3";

$result = preg_replace("/[0-9]/", "", $text);

echo $result;
?>
```

**Output:**

```text
abc
```

**Penjelasan:**

Fungsi `preg_replace()` digunakan untuk mengganti bagian teks yang sesuai dengan pola tertentu. Pola `[0-9]` digunakan untuk menemukan seluruh angka dari 0 sampai 9. Angka tersebut kemudian diganti dengan teks kosong (`""`), sehingga hasil akhirnya hanya berupa huruf `abc`.

### Code Snippet 3: Menghitung Jumlah Kata yang Cocok Menggunakan preg_match_all()

```php
<?php
$text = "PHP adalah bahasa pemrograman. PHP mudah dipelajari.";
$pattern = "/PHP/";

echo preg_match_all($pattern, $text);
?>
```

**Output:**

```text
2
```

**Penjelasan:**

Fungsi `preg_match_all()` digunakan untuk menghitung seluruh kecocokan pola yang ditemukan dalam teks. Pada contoh ini, pola `/PHP/` mencari kata PHP. Karena kata tersebut muncul sebanyak dua kali, hasil yang ditampilkan adalah `2`.

### Code Snippet 4: Mengganti Kata Menggunakan preg_replace()

```php
<?php
$text = "Saya belajar Java";

$pattern = "/Java/";
$replacement = "PHP";

echo preg_replace($pattern, $replacement, $text);
?>
```

**Output:**

```text
Saya belajar PHP
```

**Penjelasan:**

Fungsi `preg_replace()` digunakan untuk mengganti kata yang sesuai dengan pola pencarian. Pada contoh tersebut, kata `Java` diganti menjadi `PHP`. Hasil penggantian kemudian ditampilkan menggunakan perintah `echo`.

### Code Snippet 5: Memisahkan Teks Menggunakan preg_split()

```php
<?php
$text = "apel,jeruk,mangga";

$result = preg_split("/,/", $text);

print_r($result);
?>
```

**Output:**

```text
Array
(
    [0] => apel
    [1] => jeruk
    [2] => mangga
)
```

**Penjelasan:**

Fungsi `preg_split()` digunakan untuk memisahkan teks berdasarkan pola tertentu. Pada contoh ini, pola `/,/` digunakan untuk menjadikan tanda koma sebagai pemisah. Hasilnya adalah sebuah array yang berisi tiga elemen, yaitu apel, jeruk, dan mangga.

## Security and Privacy

Regular Expressions dapat membantu memeriksa dan mengolah data yang dimasukkan pengguna. Namun, penggunaannya tetap harus memperhatikan keamanan dan privasi agar data tidak disalahgunakan atau menimbulkan kesalahan dalam aplikasi.

Beberapa hal yang perlu diperhatikan adalah:

1. **Validasi input:** Gunakan Regex untuk membantu memeriksa format data yang dimasukkan pengguna, seperti nomor telepon atau alamat email. Namun, validasi Regex tidak selalu cukup untuk memastikan suatu data benar.
2. **Menghindari pola yang terlalu rumit:** Pola Regex yang tidak efisien dapat menyebabkan proses pencarian menjadi sangat lambat, terutama ketika memproses teks berukuran besar.
3. **Melindungi data pribadi:** Hindari menampilkan informasi sensitif secara langsung ketika melakukan pencarian atau penggantian teks.
4. **Memeriksa hasil fungsi:** Perhatikan nilai yang dikembalikan oleh fungsi Regex. Misalnya, `preg_match()` dapat menghasilkan `1`, `0`, atau `false` jika terjadi kesalahan.
5. **Menggunakan pola yang tepat:** Pastikan pola pencarian sesuai dengan data yang diproses agar tidak menghapus atau mengganti bagian teks yang sebenarnya masih dibutuhkan.

## Technical Summary

Regular Expressions merupakan pola karakter yang digunakan untuk melakukan pencarian dan pengolahan teks dalam PHP.

Beberapa fungsi penting yang berkaitan dengan Regex adalah:

- `preg_match()`: Mencari kecocokan pola pertama dalam sebuah teks. Menghasilkan `1` jika ditemukan, `0` jika tidak ditemukan, atau `false` jika terjadi kesalahan.
- `preg_match_all()`: Mencari seluruh kecocokan pola dan menghitung jumlah hasil yang ditemukan.
- `preg_replace()`: Mengganti teks yang cocok dengan pola menggunakan teks pengganti.
- `preg_split()`: Memisahkan teks menjadi array berdasarkan pola tertentu.
- `preg_grep()`: Memfilter elemen array berdasarkan kecocokan dengan pola Regex.

Struktur dasar Regex pada PHP adalah:

```php
"/pattern/modifier"
```

Cara kerjanya dimulai dengan menentukan pola pencarian, kemudian fungsi Regex memeriksa teks yang diberikan. Jika ditemukan bagian yang sesuai dengan pola, fungsi akan menghasilkan kecocokan atau melakukan penggantian sesuai perintah yang digunakan.

Pada tantangan W3Schools, terdapat dua fungsi utama yang perlu dipahami:

1. `preg_match("/w3schools/i", "Visit W3Schools")` menghasilkan `1` karena kata W3Schools ditemukan tanpa memperhatikan perbedaan huruf besar dan kecil.
2. `preg_replace("/[0-9]/", "", "a1b2c3")` menghasilkan `abc` karena seluruh angka dihapus dari teks.

## Spesifications

Beberapa spesifikasi teknis yang berkaitan dengan Regular Expressions dalam PHP adalah:

1. **Bahasa pemrograman:** PHP (Hypertext Preprocessor).
2. **Teknologi Regex:** PCRE (Perl Compatible Regular Expressions).
3. **Jenis data:** Umumnya menggunakan string sebagai teks yang akan diperiksa.
4. **Fungsi utama:** Pencarian pola, pencocokan karakter, penggantian teks, dan pemisahan teks.
5. **Delimiter:** Digunakan untuk membatasi pola Regex, contohnya `/`.
6. **Modifier:** Digunakan untuk mengatur cara pencarian, seperti `i`, `m`, dan `u`.
7. **Fungsi pendukung:** `preg_match()`, `preg_match_all()`, `preg_replace()`, dan `preg_split()`.
8. **Kebutuhan instalasi:** Fungsi Regex PHP tersedia sebagai bagian dari PHP dan tidak memerlukan instalasi tambahan secara terpisah.

## Compability

Regular Expressions dapat digunakan dalam berbagai versi PHP yang mendukung fungsi PCRE. Selain itu, Regex dapat dikombinasikan dengan teknologi lain dalam pengembangan aplikasi web.

| Teknologi | Kompatibilitas | Keterangan |
|---|---|---|
| PHP 7 | Didukung | Mendukung fungsi Regex seperti `preg_match()` dan `preg_replace()`. |
| PHP 8 | Didukung | Mendukung fungsi Regex dengan dukungan PCRE. |
| HTML | Dapat dikombinasikan | PHP dapat memproses teks dari formulir HTML menggunakan Regex. |
| CSS | Dapat dikombinasikan | CSS dapat mengatur tampilan halaman yang menampilkan hasil pengolahan PHP. |
| JavaScript | Dapat dikombinasikan | JavaScript juga memiliki fitur Regular Expressions untuk pencarian dan pengolahan teks di browser. |
| MySQL | Dapat dikombinasikan | PHP dapat memeriksa atau mengolah teks sebelum data disimpan maupun diproses melalui database. |
| Apache | Didukung | Dapat menjalankan aplikasi PHP yang menggunakan Regex melalui konfigurasi server yang sesuai. |
| Nginx | Didukung | Dapat menjalankan aplikasi PHP melalui PHP-FPM atau konfigurasi yang sesuai. |

## Reference

W3Schools. (n.d.). *PHP regular expressions*. https://www.w3schools.com/php/php_regex.asp

W3Schools. (n.d.). *PHP regular expressions code challenge*. https://www.w3schools.com/php/php_challenges_regex.asp
