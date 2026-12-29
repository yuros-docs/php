---
date: 2026-12-29T04:21:00+07:00
title: "PHP Date and Time"
group: "PHP"
sorts: 81
terms: "programming"
owner: "Lulu Nafisha Lauda"
description: "A complete guide on PHP Date and Time functions, explaining how to format dates, set timezones, and create timestamps using date(), time(), mktime(), and strtotime()."
---

## General
**PHP Date and Time** adalah sekumpulan fungsi bawaan di **PHP** yang digunakan untuk memformat, menampilkan, dan memanipulasi tanggal serta waktu. Fungsi yang paling sering digunakan adalah **`date()`**, yang memformat *Unix timestamp* (jumlah detik sejak 1 Januari 1970) menjadi string tanggal atau waktu yang mudah dibaca oleh manusia.

## Attribute
Berikut adalah komponen dan fungsi utama untuk mengolah tanggal dan waktu di PHP:
1. **Format Tanggal dan Waktu (`date()`)**
   Fungsi `date(format, timestamp)` menggunakan karakter khusus seperti `Y` (tahun 4 digit), `m` (bulan), `d` (hari), `H` (jam 24 jam), `i` (menit), dan `s` (detik).
2. **Pengaturan Zona Waktu (`date_default_timezone_set()`)**
   Secara default, PHP menggunakan zona waktu server (biasanya UTC). Kamu dapat mengubahnya sesuai wilayah aplikasi, misalnya `"Asia/Jakarta"` untuk WIB.
3. **Membuat Timestamp (`mktime()` dan `strtotime()`)**
   `mktime()` membuat timestamp dari angka jam, menit, detik, bulan, tanggal, dan tahun. Sementara `strtotime()` mengubah teks bahasa Inggris (seperti `"tomorrow"` atau `"+3 days"`) menjadi timestamp.

## Example
Berikut adalah 5 contoh kode PHP yang mendemonstrasikan penggunaan *PHP Date and Time* beserta output-nya:

### code snipet 1
Menampilkan tanggal hari ini dengan format tahun-bulan-hari untuk log misi Daydream Inc.:

```php
<?php
echo "Log Misi: " . date("Y-m-d");
?>
```

**Output:**
```text
Log Misi: 2026-12-29
```

### code snipet 2
Mengatur zona waktu ke WIB (`Asia/Jakarta`) dan menampilkan waktu saat ini:

```php
<?php
date_default_timezone_set("Asia/Jakarta");
echo "Waktu patroli Hyunmoo Team 1: " . date("H:i:s");
?>
```

**Output:**
```text
Waktu patroli Hyunmoo Team 1: 04:21:00
```

### code snipet 3
Membuat waktu laporan spesifik menggunakan `mktime()` (jam, menit, detik, bulan, hari, tahun):

```php
<?php
$reportTime = mktime(9, 30, 0, 12, 29, 2026);
echo "Jadwal briefing: " . date("Y-m-d H:i", $reportTime);
?>
```

**Output:**
```text
Jadwal briefing: 2026-12-29 09:30
```

### code snipet 4
Mengubah teks relatif menjadi tanggal dengan `strtotime()` untuk menentukan tenggat investigasi:

```php
<?php
$deadline = strtotime("+3 days", strtotime("2026-12-29"));
echo "Tenggat laporan Agent Grapes: " . date("Y-m-d", $deadline);
?>
```

**Output:**
```text
Tenggat laporan Agent Grapes: 2027-01-01
```

### code snipet 5
Menampilkan nama hari dalam seminggu menggunakan karakter format `l` (huruf L kecil):

```php
<?php
$date = strtotime("2026-12-29");
echo "Hari operasi: " . date("l, d F Y", $date);
?>
```

**Output:**
```text
Hari operasi: Tuesday, 29 December 2026
```

## Security and Privacy
Saat menyimpan data waktu ke dalam database atau sistem log audit, sebaiknya selalu simpan dalam format **UTC** agar tidak terjadi kebingungan akibat perbedaan zona waktu pengguna atau *Daylight Saving Time*. Selain itu, validasi setiap input string tanggal dari pengguna sebelum dimasukkan ke `strtotime()` karena format yang tidak valid dapat mengembalikan `false` dan memicu kesalahan logika.

## Technical Summary
Pada PHP, waktu internal dihitung berdasarkan **Unix Timestamp** (integer 64-bit pada sistem modern sehingga aman dari masalah tahun 2038). Untuk kebutuhan manipulasi tanggal dan waktu yang lebih kompleks seperti perhitungan selisih zona waktu atau interval hari, PHP juga menyediakan pendekatan berorientasi objek melalui kelas `DateTime`, `DateTimeZone`, dan `DateInterval`.

## Spesifications
* **Fungsi `date(format, timestamp)`:** Memformat timestamp menjadi string tanggal/waktu yang terbaca.
* **Fungsi `date_default_timezone_set(timezone)`:** Menentukan zona waktu default untuk semua fungsi tanggal/waktu di skrip.
* **Fungsi `time()`:** Mengembalikan *Unix timestamp* saat ini dalam satuan detik.
* **Fungsi `mktime(hour, minute, second, month, day, year)`:** Membuat *Unix timestamp* dari nilai angka tertentu.
* **Fungsi `strtotime(time, baseTimestamp)`:** Mengonversi string tanggal/waktu berbahasa Inggris menjadi *Unix timestamp*.

## Compability
* Didukung pada seluruh versi **PHP** modern (**PHP 7.4, 8.0, 8.1, 8.2, 8.3, dan 8.4**) di berbagai sistem operasi (Linux, Windows, macOS).

## Reference
- W3Schools. (n.d.). *PHP Date and Time*. Retrieved December 29, 2026, from https://www.w3schools.com/php/php_date.asp
- PHP Manual. (n.d.). *Date/Time Functions*. Retrieved December 29, 2026, from https://www.php.net/manual/en/ref.datetime.php
