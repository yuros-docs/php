---
date: 2026-12-29T09:00:00+07:00
title: "PHP Traits"
group: "php"
sorts: 110
terms: "programing"
owner:
  - "Andini Aida Ramadhani"
description: "How to overcome single inheritance limitations in PHP Object-Oriented Programming (OOP) using Traits to reuse methods across multiple independent classes."
---

## General

PHP hanya mendukung **pewarisan tunggal (*single inheritance*)**, artinya sebuah kelas anak hanya dapat mewarisi sifat dari satu kelas induk saja. Fitur **Traits** digunakan untuk mendeklarasikan sekumpulan metode yang dapat digunakan kembali (*code reuse*) di berbagai kelas berbeda.

Berikut adalah kode asli dari dokumentasi W3Schools untuk membuat dan menggunakan `trait`:

```php
<?php
trait message1 {
  public function msg1() {
    echo "OOP is fun! ";
  }
}

class Welcome {
  use message1;
}

$obj = new Welcome();
$obj->msg1();
?>
```

## Attribute

Komponen dan aturan utama penggunaan *Traits* di PHP meliputi:

1. **Kata Kunci `trait` dan `use`:** `trait` digunakan untuk mendefinisikan blok trait, sedangkan `use` digunakan di dalam kelas untuk menyisipkan metode trait tersebut.
2. **Multiple Traits:** Satu kelas dapat memakai beberapa trait sekaligus dengan dipisahkan tanda koma (contoh: `use message1, message2;`).
3. **Prioritas & Resolusi Konflik:** Metode kelas saat ini menimpa metode trait, dan metode trait menimpa metode kelas induk. Konflik nama metode antar dua trait diselesaikan menggunakan operator `insteadof` dan `as`.

## Example

Berikut adalah lima contoh penerapan *Traits* pada pemrograman berorientasi objek di PHP beserta hasil keluarannya:

### code snipet 1

```php
<?php
trait PesanSapaan {
  public function sapa() {
    echo "OOP di PHP sangat menyenangkan!";
  }
}

class SelamatDatang {
  use PesanSapaan;
}

$obj = new SelamatDatang();
$obj->sapa();
?>
```

**Output:**
```text
OOP di PHP sangat menyenangkan!
```

### code snipet 2

```php
<?php
trait Pesan1 {
  public function halo() { echo "Halo "; }
}

trait Pesan2 {
  public function dunia() { echo "Dunia!"; }
}

class Ucapan {
  use Pesan1, Pesan2;
}

$u = new Ucapan();
$u->halo();
$u->dunia();
?>
```

**Output:**
```text
Halo Dunia!
```

### code snipet 3

```php
<?php
trait WaktuBuat {
  public function infoWaktu() {
    return "Dibuat hari ini";
  }
}

class Artikel { use WaktuBuat; }
class Komentar { use WaktuBuat; }

$a = new Artikel();
$k = new Komentar();
echo $a->infoWaktu() . " | " . $k->infoWaktu();
?>
```

**Output:**
```text
Dibuat hari ini | Dibuat hari ini
```

### code snipet 4

```php
<?php
trait HitungPajak {
  public function tambahPajak($harga) {
    return $harga + ($harga * 0.11);
  }
}

class Produk {
  use HitungPajak;
}

$p = new Produk();
echo "Harga setelah PPN: Rp" . $p->tambahPajak(100000);
?>
```

**Output:**
```text
Harga setelah PPN: Rp111000
```

### code snipet 5

```php
<?php
class Pengguna {
  public function peran() { return "Mahasiswa"; }
}

trait AksesPerpustakaan {
  public function pinjamBuku() { return "Boleh meminjam buku"; }
}

class Anggota extends Pengguna {
  use AksesPerpustakaan;
}

$ang = new Anggota();
echo $ang->peran() . " - " . $ang->pinjamBuku();
?>
```

**Output:**
```text
Mahasiswa - Boleh meminjam buku
```

## Security and Privacy

Berhati-hatilah saat mengubah tingkat visibilitas metode menggunakan operator `as` (misalnya mengubah `private` menjadi `public`) agar metode internal yang sensitif tidak terekspos keluar kelas. Batasi penggunaan properti di dalam trait untuk menghindari benturan *state* dengan kelas utama.

## Technical Summary

Di balik layar Zend Engine, *Traits* bekerja melalui mekanisme penyalinan kode pada waktu kompilasi (*compiler-assisted copy and paste*), menyalin tabel metode trait ke dalam kelas pengguna tanpa menciptakan tipe induk baru.

## Spesifications

* **Bahasa Pemrograman:** PHP 5.4.0 hingga PHP 8.x
* **Fitur Tambahan PHP 8.2+:** Mendukung deklarasi konstanta di dalam trait
* **Mekanisme Resolusi Konflik:** `insteadof` dan `as`

## Compability

| Versi PHP | Dukungan Traits Dasar | Dukungan Konstanta di dalam Trait | Keterangan |
| :--- | :--- | :--- | :--- |
| **PHP 5.3 dan sebelumnya** | Tidak Didukung | Tidak Didukung | Fitur Traits belum diperkenalkan. |
| **PHP 5.4 – PHP 7.4** | Didukung Penuh | Tidak Didukung | Mendukung metode, properti, `insteadof`, dan `as`. |
| **PHP 8.0 – PHP 8.1** | Didukung Penuh | Tidak Didukung | Mendukung tipe kembalian *union* dan atribut pada metode trait. |
| **PHP 8.2 – PHP 8.4+** | Didukung Penuh | Didukung Penuh | Konstanta dapat didefinisikan langsung di dalam trait. |

## Reference

- Refsnes Data. (2024). *PHP OOP - Traits*. W3Schools. https://w3schools.com
- The PHP Group. (2024). *Traits — Classes and Objects | PHP Manual*. PHP Official Documentation. https://php.net
