---
date: 2026-12-28T23:50:00+07:00
title: "PHP OOP - Classes and Objects"
group: "PHP OOP"
sorts: 96
terms: "programing"
owner: Sinta Nurjannah 
description: "A relaxed and practical guide to understanding the concepts of Class and Object in object-oriented programming in PHP complete with code examples and output." 
---

## General
Dalam pemrograman berorientasi objek (OOP) di PHP, **Class** dan **Object** adalah dua pondasi utama. Bayangkan sebuah *class* itu seperti cetakan atau cetak biru (*blueprint*) dari suatu benda—misalnya "Buah" atau "Mobil". Cetakan ini belum berwujud, tapi sudah menentukan sifat dan kemampuan apa saja yang dimiliki benda tersebut.

Nah, **Object** adalah hasil jadi dari cetakan itu. Jika *class*-nya adalah "Buah", maka *object*-nya bisa berupa Apel, Pisang, atau Mangga. Semua *object* ini punya kerangka yang sama (misalnya sama-sama punya nama dan warna), tapi nilai di dalamnya bisa berbeda-beda.

## Attribute
Beberapa istilah dan komponen penting yang bakal sering kamu temui saat bekerja dengan *class* dan *object* di PHP:

- **`class`**: Kata kunci untuk mendefinisikan sebuah cetakan baru.
- **Properties**: Variabel yang hidup di dalam *class* untuk menyimpan data atau ciri-ciri (contoh: `$nama`, `$warna`).
- **Methods**: Fungsi di dalam *class* yang mengatur apa saja yang bisa dilakukan oleh *object* (contoh: `setNama()`, `getWarna()`).
- **`new`**: Kata kunci untuk mencetak *object* baru dari sebuah *class*.
- **`$this`**: Variabel spesial di dalam *class* yang merujuk ke *object* yang sedang aktif saat ini.
- **`instanceof`**: Operator untuk mengecek apakah sebuah *object* benar-benar dibuat dari *class* tertentu.

## Example

### Contoh 1: Membuat Class, Property, dan Method Dasar
Kita buat *class* `Buah` yang punya properti `$nama` dan `$warna`, serta *method* untuk mengisi dan mengambil nilainya.
```php
<?php
class Buah {
    public $nama;
    public $warna;

    function setNama($nama) {
        $this->nama = $nama;
    }

    function getNama() {
        return $this->nama;
    }
}

$apel = new Buah();
$pisang = new Buah();

$apel->setNama("Apel");
$pisang->setNama("Pisang");

echo $apel->getNama() . "\n";
echo $pisang->getNama();
?>
```
**Output:**
```text
Apel
Pisang
```

### Contoh 2: Menggunakan Banyak Method dalam Satu Object
Menambahkan pengaturan warna agar data *object* jadi lebih lengkap.
```php
<?php
class Buah {
    public $nama;
    public $warna;

    function setInfo($nama, $warna) {
        $this->nama = $nama;
        $this->warna = $warna;
    }

    function tampilkanInfo() {
        return "Buah: " . $this->nama . ", Warna: " . $this->warna;
    }
}

$mangga = new Buah();
$mangga->setInfo("Mangga", "Kuning");

echo $mangga->tampilkanInfo();
?>
```
**Output:**
```text
Buah: Mangga, Warna: Kuning
```

### Contoh 3: Mengubah Nilai Property dari Dalam Class (`$this`)
Memanfaatkan `$this` untuk memodifikasi data milik *object* itu sendiri secara langsung.

```php
<?php
class Produk {
    public $nama;
    public $harga;

    function setHarga($harga) {
        $this->harga = $harga;
    }

    function beriDiskon($persen) {
        $potongan = ($this->harga * $persen) / 100;
        $this->harga -= $potongan;
    }
}

$kaos = new Produk();
$kaos->nama = "Kaos Polos";
$kaos->setHarga(100000);
$kaos->beriDiskon(20);

echo $kaos->nama . " setelah diskon: Rp " . $kaos->harga;
?>
```
**Output:**
```text
Kaos Polos setelah diskon: Rp 80000
```

### Contoh 4: Mengubah Nilai Property dari Luar Class
Jika properti bersifat `public`, kita juga bisa langsung mengakses atau mengubah nilainya dari luar *class* tanpa harus lewat *method*.
```php
<?php
class Mobil {
    public $merk;
    public $tahun;
}

$mobilSaya = new Mobil();
$mobilSaya->merk = "Toyota";
$mobilSaya->tahun = 2024;

echo "Mobil saya merk " . $mobilSaya->merk . " keluaran tahun " . $mobilSaya->tahun . ".";
?>
```
**Output:**
```text
Mobil saya merk Toyota keluaran tahun 2024.
```

### Contoh 5: Mengecek Asal Object dengan `instanceof`
Berguna ketika kode sudah besar dan kita ingin memastikan sebuah variabel memang berasal dari *class* yang kita harapkan.
```php
<?php
class Hewan {
    public $nama;
}

$kucing = new Hewan();
$kucing->nama = "Milo";

var_dump($kucing instanceof Hewan);
?>
```
**Output:**
```text
bool(true)
```

## Security and Privacy
- **Jangan Sembarangan `public`:** Pada contoh dasar di atas, semua properti memakai `public` agar mudah dipahami. Namun di aplikasi nyata, biasakan memakai `private` atau `protected` untuk data penting (seperti saldo atau password) supaya tidak bisa diubah sembarangan dari luar *class*.
- **Enkapsulasi & Validasi:** Dengan menyembunyikan properti dan hanya mengizinkan perubahan lewat *method* (misalnya `setHarga()`), kamu bisa menyelipkan validasi (seperti memastikan harga tidak bernilai minus) sebelum data benar-benar disimpan.

## Technical Summary
Di dalam mesin PHP (Zend Engine), *class* dikompilasi menjadi struktur definisi di memori, sementara setiap *object* yang dibuat dengan `new` disimpan sebagai *handle* (referensi) ke tabel properti masing-masing. Artinya, saat kamu menyalin variabel *object* (`$b = $a`), keduanya sebenarnya menunjuk ke *object* yang sama di memori, bukan membuat duplikat baru.

## Spesifications
- **Paradigma:** Object-Oriented Programming (OOP)
- **Aturan Penamaan:** Nama *class* bersifat *case-insensitive* (tidak membedakan huruf besar/kecil), tetapi disarankan memakai format *PascalCase* (contoh: `DataPengguna`).
- **Aksesibilitas (*Visibility*):** Mendukung `public`, `protected`, dan `private`.
- **Tipe Data:** `object`

## Compability
Tabel berikut menunjukkan evolusi dan dukungan fitur *class* serta *object* di berbagai versi PHP:

| Fitur OOP Dasar | PHP 5.x | PHP 7.x | PHP 8.0+ | PHP 8.2+ |
| :--- | :---: | :---: | :---: | :---: |
| `class`, `new`, `$this` | Didukung | Didukung | Didukung | Didukung |
| Operator `instanceof` | Didukung | Didukung | Didukung | Didukung |
| Typed Properties (`public string $nama`) | Tidak | Didukung (7.4+) | Didukung | Didukung |
| Dynamic Properties (properti dadakan) | Didukung | Didukung | Didukung | *Deprecated* (Usang) |

## Reference
- W3Schools. (2026). *PHP OOP - Classes and Objects*. Diakses pada 28 Desember 2026 dari https://www.w3schools.com/php/php_oop_classes_objects.asp