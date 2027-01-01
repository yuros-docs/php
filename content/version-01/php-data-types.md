---
date: 2026-12-29T04:07:00+07:00
title: "PHP Data Types"
group: "PHP"
sorts: 21
terms: "programming"
owner: "lulu-nafisha-lauda"
description: "A complete guide on PHP Data Types, explaining String, Integer, Float, Boolean, Array, Object, and NULL with practical examples using var_dump()."
---

## General
**PHP Data Types** adalah pengelompokan jenis nilai yang dapat disimpan dan diolah oleh sebuah variabel di dalam bahasa pemrograman **PHP**. Karena PHP merupakan bahasa yang bertipe dinamis (*loosely typed*), kamu tidak perlu mendeklarasikan tipe data secara eksplisit saat membuat variabel, PHP akan menentukannya secara otomatis berdasarkan nilai yang diberikan.

## Attribute
Berikut adalah tipe data utama yang didukung oleh PHP:
1. **Tipe Skalar (*Scalar Types*)**
   Meliputi **String** (teks), **Integer** (bilangan bulat), **Float / Double** (bilangan desimal), dan **Boolean** (`true` atau `false`).
2. **Tipe Majemuk (*Compound Types*)**
   Meliputi **Array** (menyimpan banyak nilai dalam satu variabel) dan **Object** (instance dari sebuah class).
3. **Tipe Khusus (*Special Types*)**
   Meliputi **NULL** (variabel tanpa nilai) dan **Resource** (referensi ke sumber daya eksternal seperti koneksi database atau file).

## Example
Berikut adalah 5 contoh kode PHP yang mendemonstrasikan penggunaan *PHP Data Types* beserta output-nya menggunakan `var_dump()`:

### code snipet 1
Tipe data **String** untuk menyimpan nama organisasi dan agen:

```php
<?php
$company = "Daydream Inc.";
$employee = "Baek Saheon";

var_dump($company);
echo "\n";
var_dump($employee);
?>
```

**Output:**
```text
string(13) "Daydream Inc."
string(12) "Baek Saheon"
```

### code snipet 2
Tipe data **Integer** dan **Float** untuk menyimpan nomor lantai dan skor tingkat bahaya anomali:

```php
<?php
$floor = 3;
$riskScore = 8.75;

var_dump($floor);
echo "\n";
var_dump($riskScore);
?>
```

**Output:**
```text
int(3)
float(8.75)
```

### code snipet 3
Tipe data **Boolean** untuk menandai status keamanan misi:

```php
<?php
$isCleared = true;
$isDanger = false;

var_dump($isCleared);
echo "\n";
var_dump($isDanger);
?>
```

**Output:**
```text
bool(true)
bool(false)
```

### code snipet 4
Tipe data **Array** untuk menyimpan daftar anggota tim Hyunmoo Team 1:

```php
<?php
$squad = array("Agent Choi", "Agent Bronze", "Agent Grapes");
var_dump($squad);
?>
```

**Output:**
```text
array(3) {
  [0]=>
  string(10) "Agent Choi"
  [1]=>
  string(12) "Agent Bronze"
  [2]=>
  string(12) "Agent Grapes"
}
```

### code snipet 5
Tipe data **Object** dan **NULL** untuk merepresentasikan data misi dan variabel yang dikosongkan:

```php
<?php
class Mission {
    public $team = "Hyunmoo Team 1";
}

$activeMission = new Mission();
$pendingNote = null;

var_dump($activeMission);
echo "\n";
var_dump($pendingNote);
?>
```

**Output:**
```text
object(Mission)#1 (1) {
  ["team"]=>
  string(14) "Hyunmoo Team 1"
}
NULL
```

## Security and Privacy
Karena PHP bersifat *loosely typed*, selalu gunakan **perbandingan ketat (`===` dan `!==`)** alih-alih perbandingan longgar (`==`) saat memvalidasi input pengguna atau autentikasi. Selain itu, lakukan validasi dan *type casting* secara eksplisit (misalnya `(int)` atau `filter_var()`) untuk mencegah celah keamanan akibat *type juggling* di PHP.

## Technical Summary
Di balik layar (Zend Engine), setiap variabel PHP direpresentasikan oleh struktur internal bernama `zval` (*Zend value*) yang menyimpan nilai data sekaligus informasi tipe datanya. Fungsi bawaan `var_dump()` dapat digunakan kapan saja saat proses *debugging* untuk memeriksa tipe data dan nilai asli dari sebuah variabel secara akurat.

## Spesifications
* **Pemeriksaan Tipe:** Gunakan fungsi `var_dump($var)` untuk melihat tipe data dan nilainya, atau `gettype($var)` untuk mendapatkan nama tipe datanya sebagai string.
* **Tipe Skalar:** `string`, `int`, `float`, dan `bool`.
* **Tipe Majemuk:** `array` dan `object`.
* **Tipe Khusus:** `null` dan `resource`.
* **Type Casting:** Mendukung konversi manual seperti `(string)`, `(int)`, `(float)`, `(bool)`, dan `(array)`.

## Compability
| Platform / Versi PHP | Dukungan |
| :--- | :--- |
| PHP 5.x | Didukung (sebagian fitur baru belum tersedia) |
| PHP 7.x | Didukung penuh |
| PHP 8.x | Didukung penuh |
| Windows / macOS / Linux | Didukung penuh (XAMPP, Laragon, dll.) |

## Reference
- W3Schools. (n.d.). *PHP Data Types*. Retrieved December 29, 2026, from https://www.w3schools.com/php/php_datatypes.asp
- PHP Manual. (n.d.). *Types*. Retrieved December 29, 2026, from https://www.php.net/manual/en/language.types.php
