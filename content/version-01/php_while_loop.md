---
date: 2026-12-28T00:23:00+07:00
title: Perulangan while pada PHP (PHP while Loop)
group: PHP
sorts: 42
terms: "programming" , php, loop, while, break, continue, endwhile
owner: Muhammad Syafiq Misy'al
description: A comprehensive guide on using `while` loops in PHP, controlling flow with `break` and `continue`, the alternative `endwhile` syntax, and step increments.
---

## General

Perulangan **`while`** dalam PHP digunakan untuk mengeksekusi suatu blok kode secara berulang-ulang selama kondisi yang ditentukan bernilai benar (`true`). Kondisi tersebut selalu diperiksa di awal sebelum setiap iterasi dijalankan—artinya, apabila sejak awal kondisi sudah bernilai salah (`false`), blok kode di dalam `while` tidak akan dijalankan sama sekali.

Kondisi dalam perulangan `while` tidak selalu harus berupa penghitung angka (*counter*), melainkan dapat berupa ekspresi logika apa pun yang menghasilkan nilai `true` atau `false` (seperti status pembacaan baris data atau pengecekan status operasi). Apabila menggunakan variabel penghitung (`$i`), pastikan untuk selalu memperbarui nilainya di dalam blok perulangan agar tidak terjadi perulangan tanpa henti (*infinite loop*).

## Attribute

Berikut adalah komponen sintaks, pernyataan pengendali, serta variasi penulisan dalam materi **PHP while Loop**:

* **Sintaks Standar (`while (condition) { ... }`)**: Mengevaluasi ekspresi `condition`; selama bernilai `true`, kode di dalam kurung kurawal akan terus dieksekusi.
* **Pernyataan `break`**: Digunakan untuk menghentikan dan keluar dari seluruh perulangan `while` seketika itu juga, meskipun kondisi utama `while` masih bernilai `true`.
* **Pernyataan `continue`**: Digunakan untuk melompati sisa kode pada iterasi saat ini dan langsung melanjutkan evaluasi ke iterasi berikutnya.
* **Sintaks Alternatif (`while (condition): ... endwhile;`)**: Gaya penulisan alternatif menggunakan tanda titik dua (`:`) dan ditutup dengan `endwhile;`, yang sangat berguna saat menyisipkan perulangan PHP di tengah templat HTML agar lebih mudah dibaca.
* **Pengaturan Kelipatan Langkah (*Step Increment*, misalnya `$i += 10`)**: Mengubah nilai variabel penghitung dengan kelipatan tertentu selain `1` (seperti menghitung kelipatan sepuluh hingga `100`).

## Example

Berikut adalah 5 contoh implementasi perulangan **`while`** di PHP lengkap dengan output eksekusinya.

### Code Snippet 1: Perulangan `while` Dasar Menghitung Angka 1 hingga 5

Mencetak nilai `$i` selama `$i < 6` dan menaikkan nilai `$i` sebesar `1` (`$i++`) di setiap akhir iterasi.

```php
<?php
$i = 1; // Inisialisasi counter
while ($i < 6) { // Cek kondisi
  echo $i . " "; // Eksekusi kode
  $i++; // Naikkan counter
}
?>
```

**Output:**
```text
1 2 3 4 5
```

### Code Snippet 2: Menghentikan Perulangan Lebih Awal dengan `break`

Menghentikan perulangan secara paksa ketika nilai `$i` mencapai `3`, sehingga angka `3`, `4`, dan `5` tidak dicetak.

```php
<?php
$i = 1;
while ($i < 6) {
  if ($i == 3) break;
  echo $i . " ";
  $i++;
}
?>
```

**Output:**
```text
1 2
```

### Code Snippet 3: Melewati Iterasi Tertentu dengan `continue`

Melompati pencetakan angka `3` ketika `$i == 3` dan langsung melanjutkan ke angka `4`, `5`, dan `6`.

```php
<?php
$i = 0;
while ($i < 6) {
  $i++;
  if ($i == 3) continue;
  echo $i . " ";
}
?>
```

**Output:**
```text
1 2 4 5 6
```

### Code Snippet 4: Menggunakan Sintaks Alternatif `while ... endwhile`

Menulis perulangan `while` dengan sintaks titik dua (`:`) dan `endwhile;` untuk menghasilkan output yang sama seperti contoh pertama.

```php
<?php
$i = 1;
while ($i < 6):
  echo $i . " ";
  $i++;
endwhile;
?>
```

**Output:**
```text
1 2 3 4 5
```

### Code Snippet 5: Menghitung Kelipatan 10 hingga 100 (`Step 10`)

Menaikkan variabel penghitung sebesar `10` pada setiap putaran perulangan menggunakan operator penugasan `$i += 10`.

```php
<?php
$i = 0;
while ($i < 100) {
  $i += 10;
  echo "$i\n";
}
?>
```

**Output:**
```text
10
20
30
40
50
60
70
80
90
100
```

## Security and Privacy

* **Pencegahan Infinite Loop (*Denial of Service* / CPU Exhaustion)**: Kesalahan umum pada perulangan `while` adalah lupa menaikkan nilai counter (`$i++`) atau meletakkan pernyataan `continue` sebelum baris `$i++` (yang menyebabkan nilai `$i` terjebak selamanya pada angka yang sama). Pada lingkungan server produksi, *infinite loop* akan menghabiskan alokasi CPU serta memori hingga memicu error *Maximum execution time exceeded*. Selalu pastikan kondisi terminasi pasti tercapai atau pasang batas iterasi maksimum (*safety guard*).
* **Pembatasan Ukuran Input Eksternal**: Jika batas akhir kondisi `while` ditentukan oleh parameter input dari pengguna (misalnya `$_GET['limit']`), wajib lakukan pembatasan nilai maksimal (contoh: `$limit = min((int)$_GET['limit'], 1000);`) agar penyerang tidak dapat memicu jutaan iterasi yang melumpuhkan server.

## Technical Summary

* **Pre-Test Loop**: Perulangan `while` termasuk kategori *pre-test loop* (pengecekan kondisi dilakukan sebelum masuk ke badan perulangan), berbeda dengan `do...while` yang merupakan *post-test loop* (menjalankan kode minimal satu kali sebelum memeriksa kondisi).
* **Posisi Increment Sebelum `continue`**: Seperti terlihat pada *Code Snippet 3*, saat menggunakan `continue` di dalam perulangan `while`, baris peningkatan counter (`$i++`) **harus ditempatkan sebelum** pernyataan `continue`. Jika diletakkan setelahnya, eksekusi akan melompati baris `$i++` dan menciptakan *infinite loop*.
* **Kompatibilitas Break Bertingkat**: Pernyataan `break` dan `continue` di PHP dapat menerima argumen numerik opsional (seperti `break 2;`) untuk keluar dari beberapa tingkat perulangan bersarang (*nested loops*) sekaligus.

## Specifications

| Komponen Teknis | Spesifikasi |
| :--- | :--- |
| **Bahasa Pemrograman** | PHP (Semua versi mulai PHP 3 hingga PHP 8.x) |
| **Sintaks Standar** | `while (expression) { statements }` |
| **Sintaks Alternatif** | `while (expression): statements endwhile;` |
| **Kata Kunci Kontrol** | `break` (hentikan loop), `continue` (lewati iterasi saat ini) |
| **Waktu Evaluasi Kondisi** | Di awal sebelum setiap iterasi (*Pre-test*) |

## Compatibility

Tabel berikut merangkum kompatibilitas perulangan `while` beserta kata kunci pendukungnya di seluruh versi PHP:

| Versi PHP | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **PHP 8.0 / 8.1 / 8.2 / 8.3+** | Kompatibel Penuh | Mendukung sintaks standar, `endwhile;`, `break`, dan `continue`. |
| **PHP 7.0 - 7.4** | Kompatibel Penuh | Penggunaan `continue` di dalam blok `switch` yang berada di dalam `while` mulai menghasilkan peringatan di PHP 7.3+ agar tidak tertukar dengan `break`. |
| **PHP 5.x** | Kompatibel Penuh | Mendukung penuh seluruh struktur perulangan `while` dan `endwhile;`. |

## Reference

* Refsnes Data. (2026). *PHP while Loop*. W3Schools. https://www.w3schools.com/php/php_looping_while.asp
