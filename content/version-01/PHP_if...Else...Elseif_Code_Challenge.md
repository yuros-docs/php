---
date: 2026-12-30T09:00:00+07:00
title: "Code Challenge"
group: "PHP"
sorts: 27
terms: "programming"
owner: 
- "Bella Safana Azzahra"
description: "This documentation explains PHP if-else conditional statements, including their syntax, examples, applications, and compatibility."
---

# PHP If Else Code Challenge

## General

Conditional Statements atau pernyataan kondisional merupakan struktur dalam bahasa pemrograman PHP yang digunakan untuk menjalankan perintah berdasarkan kondisi tertentu. Pernyataan ini memungkinkan program mengambil keputusan sesuai dengan hasil pemeriksaan suatu kondisi.

Salah satu bentuk pernyataan kondisional adalah `if...else`. Pernyataan `if` digunakan untuk menjalankan kode ketika kondisi bernilai benar (`true`), sedangkan `else` digunakan apabila kondisi tersebut bernilai salah (`false`).

Pada PHP, struktur `if...else` biasanya digunakan untuk memeriksa nilai variabel, membandingkan angka, menentukan kelulusan, dan membuat keputusan berdasarkan masukan pengguna.

Contoh sederhana:

```php
<?php
$score = 75;

if ($score >= 50) {
    echo "Pass";
} else {
    echo "Fail";
}
?>
```

**Output:**

```text
Pass
```

Pada contoh tersebut, variabel `$score` memiliki nilai 75. Karena nilai tersebut lebih besar atau sama dengan 50, kondisi menghasilkan `true`, sehingga program menampilkan tulisan `Pass`.

## Attribute

Pernyataan `if...else` bukan merupakan elemen HTML yang memiliki atribut khusus. Dalam PHP, struktur ini menggunakan beberapa bagian penting untuk menjalankan pemeriksaan kondisi.

Bagian-bagian tersebut meliputi:

1. **if:** Digunakan untuk memeriksa suatu kondisi. Kode di dalamnya dijalankan apabila kondisi bernilai benar.
2. **condition:** Ekspresi atau pernyataan yang diperiksa dan menghasilkan nilai `true` atau `false`.
3. **else:** Digunakan sebagai pilihan alternatif ketika kondisi pada `if` tidak terpenuhi.
4. **{ } (Curly Braces):** Kurung kurawal yang digunakan untuk membatasi kumpulan perintah yang termasuk dalam suatu kondisi.
5. **echo:** Perintah PHP untuk menampilkan teks atau nilai ke dalam output.
6. **Comparison Operators:** Operator pembanding yang digunakan untuk membandingkan dua nilai, seperti `==`, `!=`, `>`, `<`, `>=`, dan `<=`.

Bentuk umum penulisan `if...else` adalah:

```php
if (condition) {
    // Kode dijalankan jika kondisi benar
} else {
    // Kode dijalankan jika kondisi salah
}
```

## Example

### Code Snippet 1: Menentukan Kelulusan

```php
<?php
$score = 75;

if ($score >= 50) {
    echo "Pass";
} else {
    echo "Fail";
}
?>
```

**Output:**

```text
Pass
```

**Penjelasan:** Program memeriksa apakah nilai `$score` lebih besar atau sama dengan 50. Karena nilainya 75, kondisi terpenuhi sehingga program menampilkan `Pass`. Contoh ini sesuai dengan instruksi utama pada PHP If Else Code Challenge dari W3Schools.

### Code Snippet 2: Menentukan Kelulusan Berdasarkan Nilai

```php
<?php
$score = 40;

if ($score >= 50) {
    echo "Anda Lulus";
} else {
    echo "Anda Tidak Lulus";
}
?>
```

**Output:**

```text
Anda Tidak Lulus
```

**Penjelasan:** Variabel `$score` memiliki nilai 40. Karena nilai tersebut kurang dari 50, kondisi pada `if` bernilai salah. Oleh karena itu, program menjalankan bagian `else` dan menampilkan `Anda Tidak Lulus`.

### Code Snippet 3: Memeriksa Bilangan Genap atau Ganjil

```php
<?php
$number = 8;

if ($number % 2 == 0) {
    echo "Bilangan Genap";
} else {
    echo "Bilangan Ganjil";
}
?>
```

**Output:**

```text
Bilangan Genap
```

**Penjelasan:** Operator `%` digunakan untuk memperoleh sisa hasil pembagian. Jika sebuah angka dibagi 2 dan sisanya 0, angka tersebut termasuk bilangan genap. Karena angka 8 memenuhi kondisi tersebut, program menampilkan `Bilangan Genap`.

### Code Snippet 4: Memeriksa Kategori Usia

```php
<?php
$age = 17;

if ($age >= 18) {
    echo "Anda Sudah Dewasa";
} else {
    echo "Anda Belum Dewasa";
}
?>
```

**Output:**

```text
Anda Belum Dewasa
```

**Penjelasan:** Program memeriksa apakah nilai variabel `$age` lebih besar atau sama dengan 18. Karena usia yang dimasukkan adalah 17, kondisi tidak terpenuhi dan program menjalankan perintah pada bagian `else`.

### Code Snippet 5: Memeriksa Ketersediaan Stok

```php
<?php
$stock = 10;

if ($stock > 0) {
    echo "Barang Tersedia";
} else {
    echo "Stok Habis";
}
?>
```

**Output:**

```text
Barang Tersedia
```

**Penjelasan:** Variabel `$stock` menunjukkan jumlah barang yang tersedia. Program memeriksa apakah jumlah stok lebih dari 0. Karena stok berjumlah 10, kondisi bernilai benar dan program menampilkan `Barang Tersedia`. Jika jumlah stok 0 atau kurang, bagian `else` akan dijalankan.

## Security and Privacy

Penggunaan pernyataan `if...else` dapat membantu program memeriksa kondisi sebelum menjalankan suatu perintah. Namun, pemeriksaan kondisi saja belum cukup untuk menjamin keamanan aplikasi.

Beberapa hal yang perlu diperhatikan dalam penggunaannya adalah:

1. **Validasi input:** Periksa data yang dimasukkan pengguna sebelum digunakan dalam proses program.
2. **Pemeriksaan kondisi:** Pastikan kondisi yang digunakan sesuai dengan tujuan agar program tidak menghasilkan keputusan yang keliru.
3. **Perlindungan data:** Hindari menampilkan informasi pribadi atau data rahasia secara langsung melalui perintah `echo`.
4. **Penanganan kesalahan:** Siapkan kondisi alternatif untuk menangani data yang tidak sesuai atau tidak tersedia.
5. **Keamanan aplikasi:** Jangan hanya mengandalkan pemeriksaan pada sisi tampilan. Validasi dan pemeriksaan keamanan harus dilakukan pada sisi server PHP.

## Technical Summary

Pernyataan `if...else` merupakan salah satu struktur kontrol dalam PHP yang digunakan untuk menentukan perintah berdasarkan kondisi tertentu.

Cara kerjanya adalah sebagai berikut:

1. Program membaca kondisi yang terdapat di dalam tanda kurung `()`.
2. PHP mengevaluasi kondisi tersebut menjadi `true` atau `false`.
3. Jika kondisi bernilai `true`, perintah pada bagian `if` akan dijalankan.
4. Jika kondisi bernilai `false`, perintah pada bagian `else` akan dijalankan.
5. Setelah salah satu bagian selesai dijalankan, program melanjutkan proses ke perintah berikutnya.

Selain `if...else`, PHP juga memiliki bentuk pernyataan kondisional lainnya:

- **if:** Menjalankan kode hanya ketika kondisi bernilai benar.
- **if...else:** Memilih satu dari dua kemungkinan berdasarkan kondisi.
- **if...elseif...else:** Memeriksa beberapa kondisi secara berurutan.
- **switch:** Memilih salah satu blok kode berdasarkan nilai yang dibandingkan dengan beberapa pilihan.

## Spesifications

Beberapa spesifikasi teknis yang berkaitan dengan penggunaan `if...else` dalam PHP adalah:

1. **Bahasa pemrograman:** PHP (Hypertext Preprocessor).
2. **Jenis struktur:** Conditional Statement atau struktur percabangan.
3. **Fungsi utama:** Menjalankan perintah berdasarkan hasil pemeriksaan kondisi.
4. **Nilai kondisi:** Menghasilkan nilai Boolean, yaitu `true` atau `false`.
5. **Operator:** Dapat menggunakan operator perbandingan dan operator logika.
6. **Penulisan kode:** Menggunakan kata kunci `if` dan `else`, tanda kurung, serta kurung kurawal untuk membatasi blok kode.
7. **Output:** Dapat menampilkan hasil menggunakan `echo` atau `print`.
8. **Lingkungan eksekusi:** Membutuhkan PHP yang berjalan melalui server atau lingkungan PHP yang mendukung eksekusi skrip.

## Compability

Pernyataan `if...else` merupakan bagian dasar dari bahasa PHP sehingga dapat digunakan bersama berbagai teknologi yang mendukung PHP.

| Teknologi | Kompatibilitas | Keterangan |
|---|---|---|
| PHP 7 | Didukung | Mendukung penggunaan struktur `if...else`. |
| PHP 8 | Didukung | Mendukung pernyataan kondisional `if...else`. |
| HTML | Didukung | Kode PHP dapat disisipkan ke dalam dokumen HTML untuk menghasilkan halaman dinamis. |
| CSS | Dapat dikombinasikan | CSS digunakan untuk mengatur tampilan hasil yang dihasilkan PHP melalui HTML. |
| JavaScript | Dapat dikombinasikan | JavaScript dapat digunakan bersama halaman yang dihasilkan PHP untuk menambahkan interaksi pada browser. |
| MySQL | Dapat dikombinasikan | PHP dapat menggunakan kondisi `if...else` untuk memeriksa data yang diperoleh dari database. |
| Apache | Didukung | Dapat menjalankan aplikasi PHP melalui konfigurasi server yang sesuai. |
| Nginx | Didukung | Dapat menjalankan PHP melalui PHP-FPM atau konfigurasi yang sesuai. |

## Reference

W3Schools. (n.d.). *PHP if...else statements*. https://www.w3schools.com/php/php_if_else_if.asp

W3Schools. (n.d.). *PHP if else code challenge*. https://www.w3schools.com/php/php_challenges_if_else.asp

W3Schools. (n.d.). *PHP syntax*. https://www.w3schools.com/php/php_syntax.asp
