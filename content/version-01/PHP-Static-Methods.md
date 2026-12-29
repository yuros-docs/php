---
date: 2026-12-24T09:00:00+07:00
title: "PHP OOP - Static Methods"
group: "PHP"
sorts: 108
terms: "programing"
owner: Insan Muliananda Hafiizh
description: "Guide to declaring and calling PHP static methods using ::, self::, and parent:: with five extra examples."
---

# PHP OOP - Static Methods

## General
Metode statis di PHP adalah metode yang dapat dipanggil secara langsung tanpa perlu membuat instansiasi objek (`new ClassName()`) terlebih dahulu. Metode ini dideklarasikan menggunakan kata kunci `static` dan diakses menggunakan operator resolusi cakupan (`::`).

## Attributes
| Sintaks / Kata Kunci | Pengertian |
|---|---|
| `static` | Kata kunci untuk mendeklarasikan metode statis di dalam *class* |
| `ClassName::methodName()` | Sintaks untuk memanggil metode statis dari luar *class* |
| `self::methodName()` | Sintaks untuk memanggil metode statis milik *class* itu sendiri dari dalam *class* |
| `parent::methodName()` | Sintaks untuk memanggil metode statis milik *parent class* dari dalam *child class* |

## Examples

### Deklarasi dan Pemanggilan Dasar Static Method
Metode statis dideklarasikan dengan `public static function` dan dipanggil langsung dengan `NamaClass::namaMetode()`.

#### Contoh asli
```php
<?php
class greeting {
  public static function welcome() {
    echo "Hello World!";
  }
}

// Call static method
greeting::welcome();
?>
```

#### 5 contoh tambahan
**1.**
```php
<?php
class Sapaan {
  public static function halo() {
    echo "Halo PHP!";
  }
}

Sapaan::halo();
?>
```

**2.**
```php
<?php
class Matematika {
  public static function tambah($a, $b) {
    return $a + $b;
  }
}

echo Matematika::tambah(10, 5);
?>
```

**3.**
```php
<?php
class Aplikasi {
  public static function versi() {
    echo "Versi 1.0";
  }
}

Aplikasi::versi();
?>
```

**4.**
```php
<?php
class FormatTeks {
  public static function hurufBesar($teks) {
    return strtoupper($teks);
  }
}

echo FormatTeks::hurufBesar("belajar oop");
?>
```

**5.**
```php
<?php
class Pesan {
  public static function sukses() {
    echo "Data berhasil disimpan";
  }
}

Pesan::sukses();
?>
```

### Memanggil Static Method dari Dalam Class (`self::`) dan dari Class Lain
Sebuah *class* dapat memiliki metode statis dan non-statis sekaligus, serta memanggil metode statisnya sendiri menggunakan `self::` atau dari *class* lain menggunakan `NamaClass::`.

#### Contoh asli
```php
<?php
class greeting {
  public static function welcome() {
    echo "Hello World!";
  }

  public function __construct() {
    self::welcome();
  }
}

new greeting();
?>
```

#### 5 contoh tambahan
**1.**
```php
<?php
class Salam {
  public static function ucap() {
    echo "Selamat datang";
  }

  public function __construct() {
    self::ucap();
  }
}

new Salam();
?>
```

**2.**
```php
<?php
class Kalkulator {
  public static function kali($a, $b) {
    return $a * $b;
  }

  public function hitung() {
    echo self::kali(3, 4);
  }
}

$k = new Kalkulator();
$k->hitung();
?>
```

**3.**
```php
<?php
class Salam {
  public static function ucap() {
    echo "Halo dari class Salam";
  }
}

class Pengguna {
  public function pesan() {
    Salam::ucap();
  }
}

$user = new Pengguna();
$user->pesan();
?>
```

**4.**
```php
<?php
class Sistem {
  public static function info() {
    echo "Sistem aktif";
  }

  public function mulai() {
    self::info();
  }
}

$s = new Sistem();
$s->mulai();
?>
```

**5.**
```php
<?php
class Helper {
  public static function garis() {
    echo "---";
  }
}

class Cetak {
  public function tampil() {
    Helper::garis();
    echo "Isi";
    Helper::garis();
  }
}

$c = new Cetak();
$c->tampil();
?>
```

### Memanggil Static Method dari Child Class (`parent::`)
Untuk memanggil metode statis dari *child class*, gunakan kata kunci `parent::` di dalam *child class* tersebut. Metode statis pada *parent class* harus bersifat `public` atau `protected`.

#### Contoh asli
```php
<?php
class domain {
  protected static function getWebsiteName() {
    return "W3Schools.com";
  }
}

class domainW3 extends domain {
  public $websiteName;
  public function __construct() {
    $this->websiteName = parent::getWebsiteName();
  }
}

$domainW3 = new domainW3;
echo $domainW3 -> websiteName;
?>
```

#### 5 contoh tambahan
**1.**
```php
<?php
class Sekolah {
  protected static function getNamaSekolah() {
    return "SMA Nusantara";
  }
}

class Siswa extends Sekolah {
  public $namaSekolah;
  public function __construct() {
    $this->namaSekolah = parent::getNamaSekolah();
  }
}

$siswa = new Siswa();
echo $siswa->namaSekolah;
?>
```

**2.**
```php
<?php
class Negara {
  protected static function getKode() {
    return "+62";
  }
}

class Telepon extends Negara {
  public $kodeNegara;
  public function __construct() {
    $this->kodeNegara = parent::getKode();
  }
}

$telp = new Telepon();
echo $telp->kodeNegara;
?>
```

**3.**
```php
<?php
class Induk {
  protected static function getPesan() {
    return "Pesan dari Induk";
  }
}

class Anak extends Induk {
  public $isi;
  public function __construct() {
    $this->isi = parent::getPesan();
  }
}

$anak = new Anak();
echo $anak->isi;
?>
```

**4.**
```php
<?php
class Toko {
  protected static function getNamaToko() {
    return "Toko Buku Maju";
  }
}

class Kasir extends Toko {
  public $toko;
  public function __construct() {
    $this->toko = parent::getNamaToko();
  }
}

$kasir = new Kasir();
echo $kasir->toko;
?>
```

**5.**
```php
<?php
class Server {
  protected static function getHost() {
    return "localhost";
  }
}

class Koneksi extends Server {
  public $host;
  public function __construct() {
    $this->host = parent::getHost();
  }
}

$kon = new Koneksi();
echo $kon->host;
?>
```

## Security and Privacy
Tidak ada dampak langsung terhadap keamanan atau privasi. Namun, hindari menyimpan data sensitif yang bersifat statis dan global jika dapat diakses lintas permintaan (*request*) tanpa kontrol akses yang tepat.

## Technical Summary
Metode statis terikat pada *class* itu sendiri bukan pada instansiasi objek (`$this` tidak tersedia di dalam metode statis), sehingga cocok untuk fungsi utilitas atau pembantu yang tidak memerlukan state objek individual.

## Specifications
Bagian dari spesifikasi Pemrograman Berorientasi Objek (OOP) standar bahasa PHP (`Scope Resolution Operator ::`).

## Compatibility
Didukung penuh di PHP 5, PHP 7, dan PHP 8.

## References
W3Schools PHP OOP Static Methods: https://www.w3schools.com/php/php_oop_static_methods.asp