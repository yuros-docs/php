---
date: 2026-12-28T09:18:00+07:00
title: "PHP Loops"
group: "PHP"
sorts: 41
terms: "programing"
owner: Amelia Rizkitha Lathifah
description: "Documentation and paraphrased explanation of PHP Loops overview including while, do...while, for, and foreach loop types without code examples."
---

## General

**PHP Loops** (perulangan dalam PHP) digunakan untuk mengeksekusi blok kode yang sama secara berulang-ulang selama suatu kondisi tertentu bernilai benar (*true*). Perulangan sangat berguna ketika kita ingin menjalankan tugas yang repetitif tanpa harus menulis kode yang sama berkali-kali.

Halaman ini merupakan pengantar umum mengenai jenis-jenis perulangan di PHP. Penjelasan mendalam beserta contoh kode untuk masing-masing jenis perulangan dibahas pada bab-bab terpisah berikutnya.

## Attribute

Di dalam PHP, terdapat empat jenis perulangan utama:

| Jenis Loop | Deskripsi |
| :--- | :--- |
| `while` | Menjalankan blok kode secara berulang selama kondisi yang ditentukan bernilai `true`. |
| `do...while` | Menjalankan blok kode **minimal satu kali**, lalu mengulangi perulangan selama kondisi bernilai `true`. |
| `for` | Menjalankan blok kode sebanyak jumlah iterasi yang telah ditentukan secara spesifik. |
| `foreach` | Menjalankan blok kode untuk setiap elemen yang terdapat di dalam sebuah *array*. |

## Example

Tidak terdapat bagian contoh kode (*Example*) pada halaman pengantar **PHP Loops** di W3Schools. Contoh implementasi masing-masing jenis perulangan disajikan secara terpisah pada materi **While Loop**, **Do While Loop**, **For Loop**, dan **Foreach Loop**.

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
