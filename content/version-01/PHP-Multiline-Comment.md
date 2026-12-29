---
date: 2026-12-28T21:51:16+07:00
title: "Komentar Multiline di PHP"
group: "PHP"
sorts: 17
terms: "programing"
owner: hasan sabiq
description: "Regarding the use of multi-line (block) comments in the PHP programming language."
---

## General

Dalam bahasa pemrograman PHP, **komentar multibaris** (sering disebut juga *block comment*) digunakan untuk menambahkan catatan, pwnjelasan, atau dokumentasi yang membentang lebih dari satu baris. Komentar ini diawali dengan `/*` dan ditutup dengan `*/`.

Saat skrip PHP dijalankan, seluruh teks yang berada di dalam blok `/* ... */` akan diabaikan oleh *parser* PHP dan tidak berpengaruh pada hasil keluaran. Selain untuk catatan panjang, komentar multibaris juga sering dimanfaatkan uuntuk menonaktifkan sementara beberapa baris kode saat proses *debugging*.

## Attribute

Berikut adalah alemen, sintaks, dan konsep utama yang berkaitan dengan komentar multibaris di PHP:

* `/*`: Penanda pembuka blok komentar multibaris.

* `*/`: Penanda penutup blok komentar multibaris.

* **Isi Komentar (*Comment Body*)**: Teks penjelasan,catatan perubahan, atau potongan kode yang dinonaktifkan di antara `/*` dan `*/`.

* **DocBlock (`/** ... */`)**: Variasi komentar blok yang umum dipakai untuk mwndokumentasikan fungsi, kelas, atau parameter (meskipun diperlakukan sebagai komentar oleh mesin PHP).

## Example

Berikut adalah 5 contoh kode PHP sederhana yang berbeda untuk mengilustrasikan penggunaan komentar multibaris:

### code snipet 1

Menuliskan catatan penjelasan beberrapa baris di awal skrip:

```php
<?php
/*
 * Skrip sederhana untuk menampilkan sapaan awal.
 * Dibuat sebagai latihan dasar PHP.
 */
echo "Halo, PHP!";
?>
```

### code snipet 2

Menonaktifkan semmentara beberapa baris kode saat menguji hasil:

```php
<?php
$harga = 15000;
/*
$pajak = $harga * 0.1;
$harga = $harga + $pajak;
*/
echo "Total: " . $harga;
?>
```

### code snipet 3

Menyisipkan komentar multibaris ditengah ekspresi matematika:

```php
<?php
$hasil = 10
/* dikalikan dua
   untuk pengujian nilai */
* 2;
echo $hasil;
?>
```

### code snipet 4

Menggabungkan komentar multibaris dengan komentar satuu baris (`//`) dalam satu fungsi:

```php
<?php
function hitungDiskon($total) {
    /*
     * Aturan diskon sementara:
     * potongan tetap sebesar 5000.
     */
    // Pastikan total tidak negatif
    return max(0, $total - 5000);
}
echo hitungDiskon(20000);
?>
```

### code snipet 5

Menulis ringkasan dokomentasi singkat sebelum deklarasi variabel konfigurasi:

```php
<?php
/*
 * Konfigurasi aplikasi dasar.
 * Ubah nilai sesuai lingkungan.
 */
$namaAplikasi = "Catatan Kuliah";
echo $namaAplikasi;
?>
```

## Security and Privacy

Dalam penggunaan komentar multibaris di PHP, perhatikan aspek keamanan dan privasi berikut:

* **Hindari Bocornya Informasi Rahasia:** Jangan menuliskan kredensial, *API key*, alamat server internal, atau catatan kerentanan di dalam komentar pada berkas yang dapat diakses publik.

* **Bersihkan Kode Sensitif yang Dikomentari:** Potongan kode lama yang memuat logika autentikasi atau *query* database sebaiknya dihipus (atau dipindahkan ke riwayat Git), bukan sekadar dibungkus `/* ... */`.

* **Perlindungan File Sumber:** Pastikan konfigurasi *web server* (Nginx/Apache) tidak mengizinkan pengunduhan langsung berkas `.php` sebagai teks biasa.

## Technical Summary

Secara teknis, *lexer* PHP memindai token `/*` dan meng abaikan seluruh karakter hingga menemukan pasangan `*/` pertama yang cocok. Komentar multibaris di PHP tidak dapat disarangkan (*nested*) secara langsung; jika di dalamnya terdapat `/*` lagi, blok akan tetap berakhir pada `*/` pertama dan berpotensi memicu *parse error* pada sisaa kode.

## Spesifications

* **Bahasa:** PHP

* **Topik:** Komentar Multibaris (*Multiline / Block Comments*)

* **Sintaks:** `/* ... */`

* **Dukungan Nesting:** Tidak didukung secara langsung

* **Lingkungan Eksekusi:** PHP CLI, Apache (`mod_php`), PHP-FPM

## Compability

Berikut adalah tabel kompatibilitas komentar multibaris PHP pada berbagai versi dan lingkungan:

| Teknologi / Platform | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **PHP 5.x** | Kompatibel Penuh | Sintaks `/* ... */` sudah tersedia sejak era awal PHP. |
| **PHP 7.x** | Kompatibel Penuh | Diabaikan saat kompilasi *opcode* tanpa penalti runtime. |
| **PHP 8.x** | Kompatibel Penuh | Tetap didukung penuh sebagai bagian dari tata bahasainti PHP. |
| **Static Analyzers / IDE** | Kompatibel Penuh | Dikenali untuk *syntax highlighting* dan dokumentasi blok. |

## Reference

- W3Schools. (n.d.). *PHP multiline comments*. W3Schools. https://www.w3schools.com/php/php_comments_multiline.asp
