---
date: 2026-12-29T09:00:00+07:00
title: "PHP Interfaces"
group: "PHP"
sorts: 104
terms: "programing"
owner: Insan Muliananda Hafiizh
description: "Guide to PHP OOP interfaces and polymorphism across classes implementing shared contracts with five extra examples."
---

# PHP Interfaces

## General
*Interface* di PHP memungkinkan Anda menentukan metode apa saja yang wajib diimplementasikan oleh sebuah *class*. Dengan interface, berbagai *class* yang berbeda dapat digunakan dengan cara yang sama melalui kontrak metode yang seragam (polimorfisme).

## Attributes
| Kata Kunci / Aturan | Pengertian |
|---|---|
| `interface` | Kata kunci untuk mendeklarasikan sebuah interface |
| `implements` | Kata kunci yang digunakan oleh *class* untuk mengimplementasikan satu atau lebih interface |
| Tanpa properti | Interface tidak boleh memiliki properti (*properties*) |
| Visibilitas `public` | Semua metode di dalam interface harus bersifat `public` |
| Metode abstrak | Semua metode di interface tidak memiliki isi kode (otomatis bersifat abstrak) |
| Multi-implementasi | Sebuah *class* dapat mengimplementasikan banyak interface sekaligus (dipisah koma) sambil tetap mewarisi *class* lain |

## Examples

### Deklarasi dan Implementasi Dasar Interface
Interface dideklarasikan menggunakan kata kunci `interface`, dan *class* yang menggunakannya memakai kata kunci `implements` serta wajib mengimplementasikan seluruh metode di dalamnya.

#### Contoh asli
```php
<?php
interface Animal {
  public function makeSound();
}

class Cat implements Animal {
  public function makeSound() {
    echo "Meow";
  }
}

$animal = new Cat();$animal->makeSound();
?>
```

#### 5 contoh tambahan
**1.**
```php
<?php
interface Kendaraan {
  public function jalan();
}

class Motor implements Kendaraan {
  public function jalan() {
    echo "Motor melaju";
  }
}

$motor = new Motor();$motor->jalan();
?>
```

**2.**
```php
<?php
interface Pembayaran {
  public function bayar($jumlah);
}

class Tunai implements Pembayaran {
  public function bayar($jumlah) {
    echo "Bayar tunai: " . $jumlah;
  }
}

$transaksi = new Tunai();$transaksi->bayar(50000);
?>
```

**3.**
```php
<?php
interface Notifikasi {
  public function kirim();
}

class Email implements Notifikasi {
  public function kirim() {
    echo "Email terkirim";
  }
}

$notif = new Email();
$notif->kirim();
?>
```

**4.**
```php
<?php
interface BangunDatar {
  public function hitungLuas();
}

class Persegi implements BangunDatar {
  public $sisi = 4;
  public function hitungLuas() {
    return $this->sisi * $this->sisi;
  }
}

$kotak = new Persegi();
echo $kotak->hitungLuas();
?>
```

**5.**
```php
<?php
interface Cetak {
  public function tampilkan();
}

class Laporan implements Cetak {
  public function tampilkan() {
    echo "Mencetak laporan harian";
  }
}

$laporan = new Laporan();$laporan->tampilkan();
?>
```

### Polimorfisme dengan Beberapa Class yang Mengimplementasikan Interface yang Sama
Beberapa *class* yang berbeda dapat mengimplementasikan interface yang sama dan dijalankan melalui perulangan secara seragam.

#### Contoh asli
```php
<?php
// Interface definition
interface Animal {
  public function makeSound();
}

// Class definitions
class Cat implements Animal {
  public function makeSound() {
    echo " Meow ";
  }
}

class Dog implements Animal {
  public function makeSound() {
    echo " Bark ";
  }
}

class Mouse implements Animal {
  public function makeSound() {
    echo " Squeak ";
  }
}

// Create a list of animals
$cat = new Cat();
$dog = new Dog();$mouse = new Mouse();
$animals = array($cat, $dog,$mouse);

// Tell the animals to make a sound
foreach($animals as $animal) {$animal->makeSound();
}
?>
```

#### 5 contoh tambahan
**1.**
```php
<?php
interface AlatMusik {
  public function bunyi();
}

class Gitar implements AlatMusik {
  public function bunyi() {
    echo "Jreng ";
  }
}

class Drum implements AlatMusik {
  public function bunyi() {
    echo "Dug ";
  }
}

$daftar = array(new Gitar(), new Drum());
foreach ($daftar as $alat) {$alat->bunyi();
}
?>
```

**2.**
```php
<?php
interface Sapaan {
  public function sapa();
}

class Pagi implements Sapaan {
  public function sapa() {
    echo "Selamat pagi ";
  }
}

class Malam implements Sapaan {
  public function sapa() {
    echo "Selamat malam ";
  }
}

$waktu = array(new Pagi(), new Malam());
foreach ($waktu as $w) {$w->sapa();
}
?>
```

**3.**
```php
<?php
interface Ekspor {
  public function proses();
}

class EksporPDF implements Ekspor {
  public function proses() {
    echo "Simpan ke PDF ";
  }
}

class EksporCSV implements Ekspor {
  public function proses() {
    echo "Simpan ke CSV ";
  }
}

$format = array(new EksporPDF(), new EksporCSV());
foreach ($format as $f) {$f->proses();
}
?>
```

**4.**
```php
<?php
interface Lampu {
  public function nyalakan();
}

class LampuTeras implements Lampu {
  public function nyalakan() {
    echo "Lampu teras menyala ";
  }
}

class LampuKamar implements Lampu {
  public function nyalakan() {
    echo "Lampu kamar menyala ";
  }
}

$semuaLampu = array(new LampuTeras(), new LampuKamar());
foreach ($semuaLampu as $lampu) {$lampu->nyalakan();
}
?>
```

**5.**
```php
<?php
interface Transportasi {
  public function info();
}

class Bus implements Transportasi {
  public function info() {
    echo "Bus antar kota ";
  }
}

class Kereta implements Transportasi {
  public function info() {
    echo "Kereta api ";
  }
}

$armada = array(new Bus(), new Kereta());
foreach ($armada as $item) {$item->info();
}
?>
```

## Security and Privacy
Tidak ada dampak langsung terhadap keamanan atau privasi dari penggunaan interface. Penerapan kontrak metode yang jelas membantu menjaga struktur kode tetap teratur dan mencegah pemanggilan metode yang tidak terdefinisi.

## Technical Summary
Berbeda dengan *abstract class*, interface tidak dapat menyimpan properti maupun isi metode (sebelum PHP 8), namun memungkinkan pewarisan kontrak ganda (*multiple interface implementation*) pada satu *class*.

## Specifications
Bagian dari fitur Pemrograman Berorientasi Objek (OOP) standar bahasa PHP.

## Compatibility
Didukung penuh di PHP 5, PHP 7, dan PHP 8.

## References
W3Schools PHP OOP Interfaces: https://www.w3schools.com/php/php_oop_interfaces.asp