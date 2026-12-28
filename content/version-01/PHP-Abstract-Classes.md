---
date: 2026-12-29T04:28:00+07:00
title: "PHP Abstract Classes"
group: "PHP"
sorts: 94
terms: "programming"
owner: "Lulu Nafisha Lauda"
description: "A concise guide to PHP Abstract Classes and abstract methods, explaining how parent classes enforce method signatures on child classes."
---

## General
**PHP Abstract Classes** adalah *class* induk (*parent class*) yang tidak dapat diinstansiasi secara langsung menjadi objek, melainkan digunakan sebagai kerangka dasar (*blueprint*) untuk diwariskan kepada *child class*. Di dalamnya dapat terdapat **abstract method**, yaitu metode yang hanya dideklarasikan nama dan parameternya saja tanpa isi kode, sehingga *child class* wajib mengimplementasikannya.

## Attribute
Berikut adalah aturan utama dalam menggunakan *abstract class* dan *abstract method* di PHP:
1. **Kata Kunci `abstract`**
   Dideklarasikan menggunakan kata kunci `abstract` sebelum `class` maupun sebelum `function` yang ingin dijadikan abstrak.
2. **Tidak Bisa Diinstansiasi Langsung**
   Perintah `new NamaAbstractClass()` akan menghasilkan error; objek hanya boleh dibuat dari *child class* yang mewarisinya (`extends`).
3. **Wajib Diimplementasikan di Child Class**
   Semua *abstract method* di *parent class* wajib didefinisikan ulang di *child class* dengan nama, jumlah argumen wajib, dan *visibility* yang sama atau lebih longgar (`public` / `protected`).

## Example
Berikut adalah 5 contoh kode **PHP Abstract Classes** bertema GSGW beserta output-nya:

### code snipet 1
Membuat *abstract class* `Agent` dengan satu *abstract method* `report()`:

```php
<?php
abstract class Agent {
  public $name;
  public function __construct($name) {
    $this->name = $name;
  }
  abstract public function report() : string;
}

class HyunmooAgent extends Agent {
  public function report() : string {
    return "Agen $this->name siap bertugas di Hyunmoo Team 1!";
  }
}

$agent1 = new HyunmooAgent("Grapes");
echo $agent1->report();
?>
```

**Output:**
```text
Agen Grapes siap bertugas di Hyunmoo Team 1!
```

### code snipet 2
*Abstract method* dengan parameter untuk menentukan lokasi misi:

```php
<?php
abstract class Division {
  abstract public function deploy($location) : string;
}

class FieldTeam extends Division {
  public function deploy($location) : string {
    return "Tim lapangan diterjunkan ke $location.";
  }
}

$team = new FieldTeam();
echo $team->deploy("cerita hantu");
?>
```

**Output:**
```text
Tim lapangan diterjunkan ke cerita hantu.
```

### code snipet 3
*Child class* menambahkan argumen opsional pada *abstract method*:

```php
<?php
abstract class MissionReport {
  abstract protected function summary($codename);
}

class DaydreamReport extends MissionReport {
  public function summary($codename, $status = "Aman") {
    return "Kode Misi: $codename | Status: $status";
  }
}

$report = new DaydreamReport();
echo $report->summary("Roe Deer");
?>
```

**Output:**
```text
Kode Misi: Roe Deer | Status: Aman
```

### code snipet 4
Dua *child class* berbeda yang mengimplementasikan *abstract class* yang sama:

```php
<?php
abstract class Entity {
  abstract public function role() : string;
}

class Investigator extends Entity {
  public function role() : string {
    return "Menyelidiki anomali";
  }
}

class Researcher extends Entity {
  public function role() : string {
    return "Mencatat script manual cerita hantu";
  }
}

$a = new Investigator();
$b = new Archivist();
echo $a->role() . "\n" . $b->role();
?>
```

**Output:**
```text
Menyelidiki anomali
Mencatat script manual cerita hantu
```

### code snipet 5
Menggabungkan *method* biasa (*non-abstract*) dan *abstract method* dalam satu *abstract class*:
```php
<?php
abstract class BaseHQ {
  public function alert() {
    return "[PERINGATAN HQ]";
  }
  abstract public function message() : string;
}

class SeoulHQ extends BaseHQ {
  public function message() : string {
    return $this->alert() . " Semua unit harap kembali ke markas.";
  }
}

$hq = new SeoulHQ();
echo $hq->message();
?>
```

**Output:**
```text
[PERINGATAN HQ] Semua unit harap kembali ke markas.
```

## Security and Privacy
Penggunaan *abstract class* membantu menjaga konsistensi arsitektur aplikasi dengan memaksa setiap *child class* mengimplementasikan metode keamanan atau validasi penting sebelum dapat digunakan. Pastikan metode sensitif tetap menggunakan *visibility* `protected` jika tidak boleh dipanggil sembarangan dari luar *class*.

## Technical Summary
Di PHP (mulai versi 5 ke atas), *abstract class* adalah mekanisme pemrograman berorientasi objek (OOP) untuk mencapai abstraksi parsial. Sebuah *abstract class* boleh berisi properti, *method* biasa yang sudah memiliki implementasi, serta satu atau lebih *abstract method* yang hanya berisi *signature* fungsi.

## Spesifications
* **Deklarasi Class:** `abstract class NamaClass { ... }`.
* **Deklarasi Method:** `abstract public|protected function namaMethod();` (tidak boleh `private`).
* **Pewarisan:** Menggunakan kata kunci `extends` oleh *child class*.
* **Return Type:** Mendukung deklarasi tipe kembalian eksplisit (seperti `: string`) pada PHP 7.0+.

## Compability
* Didukung pada **PHP 5, PHP 7, dan PHP 8+** di berbagai platform (Windows, macOS, Linux) termasuk lingkungan lokal seperti Laragon dan XAMPP.

## Reference
- W3Schools. (n.d.). *PHP OOP Abstract Classes*. Retrieved December 29, 2026, from https://www.w3schools.com/php/php_oop_abstract.asp
- PHP Documentation. (n.d.). *Class Abstraction*. Retrieved December 29, 2026, from https://www.php.net/manual/en/language.oop5.abstract.php
