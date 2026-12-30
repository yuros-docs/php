---
date: 2026-12-26T04:33:00+07:00
title: "PHP Constructor"
group: "php"
sorts: 100
terms: "programming"
owner: Noya Shafana Meshia Ave
description: "Documentation on using constructors in PHP OOP, covering __construct(), default parameter values, object property initialization, and Constructor Property Promotion."
---

## General

Constructor merupakan metode khusus dalam PHP yang dijalankan secara otomatis ketika sebuah objek dibuat menggunakan `new`. Constructor ditulis dengan nama `__construct()` dan digunakan untuk menginisialisasi properti objek, memberikan nilai awal, serta mempersiapkan objek agar dapat digunakan.

PHP juga mendukung nilai default parameter dan *Constructor Property Promotion* untuk menyederhanakan penulisan kode.

## Attribute

- `__construct()`: Metode khusus yang dijalankan secara otomatis saat objek dibuat.
- `$this`: Mengakses properti dan metode milik objek saat ini.
- `public`: Menentukan bahwa properti dapat diakses dari luar class.
- Default parameter: Memberikan nilai awal pada parameter jika argumen tidak disertakan.
- Constructor Property Promotion: Mendeklarasikan sekaligus menginisialisasi properti melalui parameter constructor.
- `new`: Membuat objek dari sebuah class.

## Example

Latihan 1–5 pada bagian PHP Constructor.

### Code Snippet 1 — Basic Constructor

```php
<?php
class Mahasiswa {
    public $nama;
    public $jurusan;

    function __construct($nama, $jurusan) {
        $this->nama = $nama;
        $this->jurusan = $jurusan;
    }

    function tampilkanData() {
        echo "Nama: " . $this->nama;
        echo "<br>Jurusan: " . $this->jurusan;
    }
}

$data = new Mahasiswa("Noya", "Ilmu Perpustakaan");
$data->tampilkanData();
?>
```

**Output:**

```text
Nama: Noya
Jurusan: Ilmu Perpustakaan
```

### Code Snippet 2 — Constructor with Multiple Properties

```php
<?php
class Buku {
    public $judul;
    public $penulis;

    function __construct($judul, $penulis) {
        $this->judul = $judul;
        $this->penulis = $penulis;
    }
}

$buku = new Buku("Laskar Pelangi", "Andrea Hirata");

echo $buku->judul . " - " . $buku->penulis;
?>
```

**Output:**

```text
Laskar Pelangi - Andrea Hirata
```

### Code Snippet 3 — Default Parameter

```php
<?php
class Anggota {
    public $nama;
    public $status;

    function __construct($nama, $status = "Aktif") {
        $this->nama = $nama;
        $this->status = $status;
    }
}

$anggota1 = new Anggota("Noya");
$anggota2 = new Anggota("Budi", "Nonaktif");

echo $anggota1->nama . ": " . $anggota1->status;
echo "<br>";
echo $anggota2->nama . ": " . $anggota2->status;
?>
```

**Output:**

```text
Noya: Aktif
Budi: Nonaktif
```

### Code Snippet 4 — Constructor for Calculating Total

```php
<?php
class Pesanan {
    public $harga;
    public $jumlah;

    function __construct($harga, $jumlah) {
        $this->harga = $harga;
        $this->jumlah = $jumlah;
    }

    function total() {
        return $this->harga * $this->jumlah;
    }
}

$pesanan = new Pesanan(18000, 3);

echo "Total: Rp" . $pesanan->total();
?>
```

**Output:**

```text
Total: Rp54000
```

### Code Snippet 5 — Constructor Property Promotion

```php
<?php
class MataKuliah {
    public function __construct(
        public string $nama,
        public int $sks
    ) {}
}

$mk = new MataKuliah("Katalogisasi", 3);

echo $mk->nama . " (" . $mk->sks . " SKS)";
?>
```

**Output:**

```text
Katalogisasi (3 SKS)
```

## Security and Privacy

- Validasi tipe dan nilai input sebelum dimasukkan ke dalam properti objek.
- Pastikan nilai harga dan jumlah transaksi tidak negatif jika tidak diperbolehkan.
- Gunakan visibilitas properti seperti `private` atau `protected` apabila data tidak boleh diakses langsung dari luar class.
- Hindari memasukkan data sensitif secara langsung ke dalam properti objek tanpa pengamanan yang sesuai.

## Technical Summary

- `__construct()` dijalankan secara otomatis ketika objek dibuat menggunakan `new`.
- Constructor digunakan untuk memberikan nilai awal pada properti objek.
- `$this` digunakan untuk mengakses properti dan metode milik objek saat ini.
- Default parameter memungkinkan parameter memiliki nilai awal jika argumen tidak diberikan.
- Constructor Property Promotion menggabungkan deklarasi properti dan parameter constructor dalam satu penulisan.
- Constructor Property Promotion tersedia mulai PHP 8.0.

## Specifications

- Bahasa: PHP.
- Konsep: Object-Oriented Programming (OOP).
- Fitur: Constructor, default parameter, dan Constructor Property Promotion.
- Versi: PHP 7.0+ untuk contoh constructor dasar; PHP 8.0+ untuk Constructor Property Promotion.
- Eksekusi: Membutuhkan lingkungan PHP seperti XAMPP atau server PHP lainnya.

## Compatibility

| Aspek | Keterangan |
|---|---|
| Teknologi/versi | PHP 7.x dan PHP 8.x |
| Status | Kompatibel dengan penyesuaian versi |
| Constructor dasar (`__construct()`) | Dapat digunakan pada PHP 5+ |
| Default parameter | Didukung oleh PHP 5+ |
| Constructor Property Promotion | Memerlukan PHP 8.0 atau lebih baru |
| Code Snippet 5 | Hanya dapat dijalankan pada PHP 8.0+ |

## Reference

- The PHP Group. (n.d.). *Constructors and destructors*. PHP Manual. https://www.php.net/manual/en/language.oop5.decon.php

- W3Schools. (n.d.). *PHP OOP constructors*. https://www.w3schools.com/php/php_oop_constructor.asp
