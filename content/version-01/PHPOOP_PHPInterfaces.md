---
date: 2026-12-29T09:00:00+07:00
title: "PHP OOP Interfaces"
group: "PHP"
sorts: 104
terms: "programing"
owner: Syifa Nayla Putri
description: "Dokumentasi penggunaan interface pada PHP berorientasi objek"
---

## General

*Interface* adalah semacam kontrak yang menentukan metode publik apa saja yang wajib dimiliki sebuah kelas, tanpa mengatur isi metodenya. Kelas yang berbeda bisa memakai interface yang sama dengan cara kerja masing-masing, yang disebut *polymorphism*.

## Attribute

| Atribut | Penjelasan |
|---|---|
| `interface` | Kata kunci untuk membuat interface |
| `implements` | Menyatakan bahwa kelas memakai suatu interface |
| `public` | Semua metode interface harus publik |
| `const` | Interface boleh memiliki konstanta |
| `instanceof` | Memeriksa apakah objek memenuhi suatu interface |

## Example

### code snipet 1

Membuat dan memakai interface.

```php
<?php
interface Koleksi {
    public function info();
}
class Buku implements Koleksi {
    public function info() {
        echo "Buku bisa dipinjam", PHP_EOL;
    }
}
(new Buku())->info();
```

Output:

```text
Buku bisa dipinjam
```

### code snipet 2

*Polymorphism* dengan dua kelas.

```php
<?php
interface Koleksi {
    public function jenis();
}
class Buku implements Koleksi {
    public function jenis() { return "Buku"; }
}
class Majalah implements Koleksi {
    public function jenis() { return "Majalah"; }
}
foreach ([new Buku(), new Majalah()] as $item) {
    echo $item->jenis(), PHP_EOL;
}
```

Output:

```text
Buku
Majalah
```

### code snipet 3

Satu kelas memakai dua interface.

```php
<?php
interface BisaDipinjam {
    public function pinjam(string $nama): string;
}
interface BisaDibaca {
    public function baca(): string;
}
class Novel implements BisaDipinjam, BisaDibaca {
    public function pinjam(string $nama): string { return "Dipinjam oleh $nama"; }
    public function baca(): string { return "Sedang dibaca"; }
}
$n = new Novel();
echo $n->pinjam("Rani"), PHP_EOL;
echo $n->baca(), PHP_EOL;
```

Output:

```text
Dipinjam oleh Rani
Sedang dibaca
```

### code snipet 4

Mewarisi kelas sekaligus memakai interface.

```php
<?php
interface Cetak {
    public function cetak(): string;
}
class Dokumen {
    public function __construct(protected string $judul) {}
}
class Laporan extends Dokumen implements Cetak {
    public function cetak(): string { return "Mencetak: {$this->judul}"; }
}
$l = new Laporan("Data Anggota");
echo $l->cetak(), PHP_EOL;
var_dump($l instanceof Cetak);
```

Output:

```text
Mencetak: Data Anggota
bool(true)
```

### code snipet 5

Konstanta di dalam interface.

```php
<?php
interface Aturan {
    const MAKS_HARI = 7;
    public function batas(): string;
}
class Pinjaman implements Aturan {
    public function batas(): string { return "Maksimal " . self::MAKS_HARI . " hari"; }
}
echo (new Pinjaman())->batas(), PHP_EOL;
```

Output:

```text
Maksimal 7 hari
```

## Security and Privacy

- Interface hanya menjamin metodenya ada, bukan bahwa isinya aman.
- Setiap kelas tetap harus memvalidasi data yang diterimanya.
- Hindari membuka metode yang mengembalikan data sensitif lewat interface.
- Jangan menyimpan kata sandi atau *API key* sebagai konstanta interface.

## Technical Summary

- Kelas wajib mengisi semua metode interface, kecuali kelas tersebut *abstract*.
- Satu kelas boleh memakai banyak interface, tetapi hanya mewarisi satu kelas.
- Metode interface tidak memiliki isi.
- Berbeda dengan *abstract class*, interface tidak menyimpan properti biasa.

## Spesifications

| Spesifikasi | Keterangan |
|---|---|
| Bahasa | PHP |
| Lingkungan uji | PHP 8.3.6 (CLI) |
| Paradigma | *Object Oriented Programming* |
| Ekstensi file | `.php` |

## Compability

| Teknologi | Keterangan |
|---|---|
| PHP 8.4 ke atas | Interface juga dapat mensyaratkan properti melalui *property hooks* |
| Composer (PSR) | Banyak standar PSR didefinisikan sebagai interface |
| Java dan C# | Memiliki konsep interface yang serupa |
| TypeScript | Memiliki `interface` untuk memeriksa tipe |

## Reference

- W3Schools. (n.d.). *PHP OOP interfaces*. Retrieved December 29, 2026, from https://www.w3schools.com/php/php_oop_interfaces.asp
