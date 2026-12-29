---
date: 2026-12-24T09:00:00+07:00
title: "PHP Echo / Print"
group: "PHP"
sorts: 23
terms: "programing"
owner: Sarah Nabila Ramadhanti
description: "Documentation for PHP echo and print language constructs used to output text, HTML markup, and variables with single or double quotes."
---

## General
Dalam PHP, terdapat dua cara dasar untuk menampilkan data ke layar, yaitu menggunakan **`echo`** dan **`print`**[cite: 38]. Keduanya merupakan *language construct* (pernyataan bawaan PHP), bukan fungsi[cite: 38]. Perbedaan utamanya adalah `echo` tidak memiliki nilai kembali (*return value*) namun dapat menerima beberapa parameter sekaligus, sedangkan `print` mengembalikan nilai `1` (sehingga dapat digunakan dalam ekspresi) namun hanya dapat menerima satu argumen[cite: 38].

## Attribute
Berikut adalah komponen, operator, dan sintaks utama yang terdokumentasi pada halaman PHP Echo / Print:
* **`echo` / `echo()`**: Menampilkan satu atau lebih string/variabel; tanda kurung hanya berfungsi jika diberi satu nilai (`echo("a", "b");` akan menghasilkan *error*)
* **`print` / `print()`**: Menampilkan satu string/variabel dan mengembalikan nilai `1`
* **Tanda kutip ganda (`"..."`)**: Memungkinkan interpolasi variabel langsung di dalam string
* **Tanda kutip tunggal (`'...'`)**: Tidak menginterpolasi variabel sehingga variabel harus digabungkan dengan operator konkatenasi titik (`.`)
* **Operator titik (`.`)**: Operator penggabung string (*concatenation*) yang wajib digunakan saat menyisipkan variabel bersama tanda kutip tunggal[cite: 37, 38, 39, 41, 42]

## Example
Berikut adalah 5 contoh kode berbeda yang diambil dari dokumentasi PHP Echo / Print di W3Schools:

### code snipet 1
Penggunaan dasar pernyataan `echo` dengan dan tanpa tanda kurung[cite: 39].

echo "Hello";
echo("Hello");

### code snipet 2
Menampilkan teks beserta *markup* HTML dan penggunaan beberapa parameter terpisah koma pada `echo`[cite: 40].

echo "<h2>PHP is Fun!</h2>";
echo "Hello world!<br>";
echo "I'm about to learn PHP!<br>";
echo "This ", "string ", "was ", "made ", "with multiple parameters.";

### code snipet 3
Menampilkan teks dan variabel menggunakan `echo` dengan tanda kutip tunggal serta operator titik (`.`)[cite: 41].

$txt1 = "Learn PHP";
$txt2 = "W3Schools.com";

echo '<h2>' . $txt1 . '</h2>';
echo '<p>Study PHP at ' . $txt2 . '</p>';

### code snipet 4
Penggunaan dasar pernyataan `print` dengan dan tanpa tanda kurung serta menampilkan *markup* HTML[cite: 42, 43].

print "Hello";
print("Hello");
print "<h2>PHP is Fun!</h2>";
print "Hello world!<br>";
print "I'm about to learn PHP!";

### code snipet 5
Menampilkan variabel menggunakan `print` dengan tanda kutip tunggal dan operator titik (`.`)[cite: 37].

$txt1 = "Learn PHP";
$txt2 = "W3Schools.com";

print '<h2>' . $txt1 . '</h2>';
print '<p>Study PHP at ' . $txt2 . '</p>';

## Security and Privacy
Karena `echo` dan `print` dapat mengirimkan *markup* HTML secara langsung ke *browser*[cite: 40, 43], menampilkan data yang berasal dari input pengguna tanpa sanitasi atau *escaping* (misalnya dengan `htmlspecialchars()`) berisiko memicu kerentanan *Cross-Site Scripting* (XSS). Selain itu, hindari mencetak informasi sensitif server, variabel lingkungan, maupun pesan kesalahan teknis secara langsung ke layar pengguna.

## Technical Summary
Baik `echo` maupun `print` dapat ditulis dengan atau tanpa tanda kurung[cite: 38, 39, 42]. Pada `echo`, tanda kurung hanya berlaku untuk satu nilai saja, sehingga penulisan banyak parameter seperti `echo("a", "b");` merupakan kesalahan sintaks[cite: 38, 39]. Untuk penyisipan variabel, string bertanda kutip ganda (`"..."`) secara otomatis menyisipkan nilai variabel, sedangkan string bertanda kutip tunggal (`'...'`) memerlukan operator penggabung `.`[cite: 37, 41].

## Spesifications
* **Bahasa Pemrograman**: PHP
* **Tipe Konstruksi**: *Language constructs* (bukan fungsi)
* **Pernyataan Output**: `echo` (tanpa nilai kembali, multi-parameter), `print` (nilai kembali `1`, satu argumen)
* **Operator String**: `.` (*concatenation* untuk tanda kutip tunggal)[cite: 37, 38, 39, 41]

## Compability
Berikut adalah kompatibilitas `echo` dan `print` dengan lingkungan dan teknologi web terkait:

| Teknologi / Komponen | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| PHP Server / Runtime | Kompatibel | Didukung sebagai pernyataan bawaan (*language construct*) |
| HTML Markup Output | Kompatibel | Dapat langsung mencetak tag HTML seperti `<h2>`, `<p>`, dan `<br>` |
| Double-Quoted Strings (`"..."`) | Kompatibel | Mendukung interpolasi variabel langsung di dalam string |
| Single-Quoted Strings (`'...'`) | Kompatibel | Memerlukan operator `.` untuk menyisipkan variabel |
| Multi-Parameter dengan Tanda Kurung (`echo("a", "b")`) | Tidak Kompatibel | Menghasilkan *error* sintaks; hanya mendukung satu argumen bila memakai kurung[cite: 37, 38, 39, 40, 41, 43] |

## Reference
- W3Schools. (n.d.). PHP echo and print functions. W3Schools Online Web Tutorials. https://www.w3schools.com/php/php_echo_print.asp
- The PHP Group. (n.d.). echo. PHP Manual. https://www.php.net/manual/en/function.echo.php
  
