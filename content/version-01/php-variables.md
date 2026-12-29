---
date: 2026-12-29T13:07:00+07:00
title: "PHP Variables"
group: "PHP"
sorts: 72
terms: "programing"
owner: Sarah Nabila Ramadhanti
description: "Documentation for PHP variables covering naming rules, assignment, multiple assignment, loose typing, data types, and var_dump() inspection."
---

## General
Variabel pada PHP berfungsi sebagai wadah untuk menyimpan informasi dan dibuat secara otomatis saat nilai pertama kali diberikan kepadanya[cite: 45, 46]. Aturan penamaannya mensyaratkan awalan `$`, diawali huruf atau garis bawah (`_`), tidak boleh diawali angka, hanya berisi karakter alfanumerik dan `_`, serta bersifat *case-sensitive*[cite: 45, 46].

## Attribute
Berikut adalah aturan, konstruksi, dan tipe data utama yang terdokumentasi pada halaman PHP Variables:
* **Prefix `$`**: Tanda wajib di awal nama variabel
* **Case Sensitivity**: `$age` dan `$AGE` dianggap sebagai dua variabel berbeda
* **Assignment (`=`)**: Menetapkan nilai ke variabel sekaligus menentukan tipe datanya secara dinamis
* **Output (`echo`)**: Menampilkan nilai variabel atau hasil operasi ke layar
* **Inspeksi (`var_dump()`)**: Menampilkan tipe data sekaligus nilai variabel
* **Tipe Data Terdukung**: `string`, `int`, `float`, `bool`, `array`, `object`, `null`, dan `resource`[cite: 45, 46, 47, 50, 51]

## Example
Berikut adalah 5 contoh kode berbeda yang diambil dari dokumentasi PHP Variables di W3Schools:

### code snipet 1
Membuat variabel dengan nilai angka dan teks serta memberikan satu nilai ke beberapa variabel sekaligus[cite: 44, 46].

$x = 5;
$y = "John";
$a = $b = $c = "Fruit";

### code snipet 2
Menampilkan nilai variabel menggunakan interpolasi tanda kutip ganda dan konkatenasi tanda kutip tunggal[cite: 47, 48].

$txt = "W3Schools.com";
echo "I love $txt!";
echo 'I love ' . $txt . '!';

### code snipet 3
Menjumlahkan dua variabel numerik menggunakan `echo`[cite: 48].

$x = 5;
$y = 4;
echo $x + $y;

### code snipet 4
Mengasosiasikan tipe data secara otomatis berdasarkan nilai yang diberikan[cite: 49, 50].

$x = 5;        // integer
$y = "John";     // string
echo $x;
echo $y;

### code snipet 5
Memeriksa tipe data dan nilai berbagai variabel menggunakan `var_dump()`[cite: 51].

var_dump(5);
var_dump("John");
var_dump(3.14);
var_dump(true);
var_dump([2, 3, 56]);
var_dump(NULL);

## Security and Privacy
PHP merupakan bahasa *loosely typed*, sehingga pencampuran tipe data tanpa validasi dapat menimbulkan perilaku tak terduga pada logika autentikasi, perbandingan, atau perhitungan[cite: 49, 50]. Penggunaan `var_dump()` sebaiknya dibatasi pada lingkungan pengembangan karena dapat mengekspos struktur data internal maupun nilai sensitif, dan setiap variabel berbasis input pengguna wajib disanitasi sebelum dicetak ke *output*[cite: 47, 51].

## Technical Summary
PHP tidak memiliki perintah khusus untuk mendeklarasikan variabel sebelum pengisian nilai pertama[cite: 46]. Bahasa ini mengaitkan tipe data secara otomatis sesuai nilai yang disimpan, sementara sejak PHP 7 tersedia *type declarations* (termasuk mode *strict* dan *non-strict*) untuk memicu *Fatal Error* jika terjadi ketidaksesuaian tipe pada deklarasi fungsi[cite: 49, 50].

## Spesifications
* **Bahasa Pemrograman**: PHP (termasuk catatan fitur *type declarations* PHP 7+)[cite: 49, 50]
* **Sintaks Variabel**: `$nama_variabel` (alfanumerik + `_`, *case-sensitive*)[cite: 45, 46]
* **Fungsi Utilitas Terkait**: `echo`, `var_dump()`[cite: 47, 51]
* **Kategori Tipe Data**: Skalar (`string`, `int`, `float`, `bool`), Komposit (`array`, `object`), Khusus (`null`, `resource`)[cite: 50, 51]

## Compability
Berikut adalah kompatibilitas penggunaan variabel dan fitur terkait pada ekosistem PHP:

| Teknologi / Komponen | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| PHP Server Runtime | Kompatibel | Mendukung penugasan dinamis, *multiple assignment*, dan `var_dump()` |
| Strict & Non-Strict Type Declarations (PHP 7+) | Kompatibel Bersyarat | Memerlukan dukungan versi PHP 7 atau lebih baru untuk validasi tipe ketat |
| HTML Output Rendering | Kompatibel | Nilai variabel dapat diinterpolasi atau digabungkan untuk respons HTML |
| Case-Insensitive Identifier Rules | Tidak Kompatibel | Nama variabel di PHP tetap peka huruf besar/kecil[cite: 45, 46, 47, 49, 50, 51] |

## Reference
- W3Schools. (n.d.). PHP variables. W3Schools Online Web Tutorials. https://www.w3schools.com/php/php_variables.asp
- The PHP Group. (n.d.). Language reference: Variables. PHP Manual. https://www.php.net/manual/en/language.variables.php
  
