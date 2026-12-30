---
date: 2026-12-24T20:55:00+07:00
title: "PHP - AJAX Introduction"
group: "PHP - AJAX"
sorts: 132
terms: "programing"
owner: Azmia El Fakhira Averus
description: "Explanation of AJAX concepts, browser-server request flow, and underlying internet standards based on W3Schools."
---

## General
**AJAX** (*Asynchronous JavaScript and XML*) adalah teknik untuk membangun halaman web yang cepat dan dinamis dengan memperbarui bagian tertentu halaman secara asinkron melalui pertukaran data berukuran kecil dengan server di latar belakang, tanpa perlu memuat ulang seluruh halaman seperti pada web klasik. Contoh penerapan AJAX mencakup Google Maps, Gmail, YouTube, dan tab Facebook.

## Attribute
| Komponen / Standar | Deskripsi |
| :--- | :--- |
| **`XMLHttpRequest`** | Objek untuk bertukar data secara asinkron dengan server |
| **JavaScript / DOM** | Memproses data yang dikembalikan server serta menampilkan atau memperbarui konten halaman |
| **CSS** | Mengatur gaya visual data yang ditampilkan |
| **XML** | Format yang sering dipakai untuk mentransfer data (meski konsep AJAX tidak terbatas pada satu format) |

## Example

### code snipet 1

### code snipet 2

### code snipet 3

### code snipet 4

### code snipet 5

## Security and Privacy
- Pertukaran data asinkron di latar belakang tetap memerlukan autentikasi, otorisasi, serta validasi input di sisi server karena permintaan HTTP tetap dapat diamati atau dimanipulasi dari klien.
- Hindari mengekspos informasi sensitif pada respons yang diproses langsung oleh skrip browser.

## Technical Summary
- Alur kerja dimulai saat *event* terjadi di browser, lalu membuat objek `XMLHttpRequest` dan mengirim `HttpRequest` melalui internet ke server.
- Server memproses permintaan, membuat respons, mengirimkannya kembali ke browser, dan browser mengolahnya dengan JavaScript untuk memperbarui konten halaman.

## Spesifications
- Paradigma: Komunikasi asinkron berbasis standar internet (`XMLHttpRequest`, DOM, CSS, XML).
- Sifat: Independen terhadap browser dan platform.

## Compability
- Aplikasi berbasis AJAX dirancang agar bersifat *browser-independent* dan *platform-independent*.

## Reference
- W3Schools. (n.d.). PHP AJAX and MySQL. W3Schools. [https://www.w3schools.com/php/php_ajax_database.asp]
