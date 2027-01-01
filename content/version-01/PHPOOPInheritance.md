---
date: 2026-12-28T09:00:00+07:00
title: "PHP OOP Inheritance"
group: "PHP"
sorts: 1o2
terms: "programming"
owner: Nayla-Farah-Nursetyowati
description: "Pewarisan class di PHP dengan contoh sederhana"
---

## General
*Inheritance* (pewarisan) membuat sebuah class turunan memakai properti dan method dari class induk. Dengan begitu, kode yang sama tidak perlu ditulis ulang, dan class turunan tetap dapat menambah atau mengubah perilaku.

## Attribute

| Nama | Fungsi |
|---|---|
| `extends` | Menurunkan class dari class induk |
| `public` | Dapat diakses dari mana saja |
| `protected` | Dapat diakses di class itu dan turunannya |
| `private` | Hanya dapat diakses di class tempat ia dideklarasikan |
| `parent::` | Memanggil anggota class induk |
| `final` | Mencegah class diturunkan atau method diganti |
| `instanceof` | Memeriksa apakah objek termasuk suatu class |

## Example

Semua contoh dijalankan dengan PHP 8.3.6 (CLI). Snippet 5 sengaja menghasilkan error.

###  code snipet 1
extends: mewarisi properti dan method

```php
<?php
class Hewan {
    public $nama = "Kucing";
    public function info() { echo "Hewan: {$this->nama}\n"; }
}
class Kucing extends Hewan {}

(new Kucing())->info();
```

Output:

```text
Hewan: Kucing
```

###  code snipet 2
protected: diakses dari class turunan, tidak dari luar

```php
<?php
class Hewan {
    protected $suara = "Meong";
}
class Kucing extends Hewan {
    public function bersuara() { echo $this->suara, "\n"; }
}

$k = new Kucing();
$k->bersuara();
try {
    echo $k->suara;
} catch (Error $e) {
    echo $e->getMessage(), "\n";
}
```

Output:

```text
Meong
Cannot access protected property Kucing::$suara
```

###  code snipet 3
Overriding: mengganti method induk

```php
<?php
class Hewan {
    public function bersuara() { echo "...\n"; }
}
class Anjing extends Hewan {
    public function bersuara() { echo "Guk\n"; }
}

(new Hewan())->bersuara();
(new Anjing())->bersuara();
```

Output:

```text
...
Guk
```

###  code snipet 4
parent::__construct(): memakai constructor induk

```php
<?php
class Orang {
    public function __construct(public string $nama) {}
}
class Siswa extends Orang {
    public function __construct(string $nama, public string $kelas) {
        parent::__construct($nama);
    }
}

$s = new Siswa("Budi", "10A");
echo "{$s->nama} - {$s->kelas}\n";
var_dump($s instanceof Orang);
```

Output:

```text
Budi - 10A
bool(true)
```

###  code snipet 5
final: melarang method diganti

```php
<?php
class Induk {
    final public function kode() { return "A1"; }
}
class Anak extends Induk {
    public function kode() { return "B2"; }
}
```

Output:

```text
Fatal error: Cannot override final method Induk::kode() in 5.php on line 6
```

## Security and Privacy
- Pakai `private` untuk data sensitif agar tidak diakses langsung oleh class turunan.
- `protected` dan `private` bukan pengaman data rahasia, hanya pembatas akses dalam kode.
- `final` dapat mencegah perilaku penting, seperti validasi, diganti oleh turunan.
- Jangan menampilkan pesan error mentah kepada pengguna di server produksi.

## Technical Summary
- Sebuah class PHP hanya dapat memiliki satu induk. Gunakan *trait* untuk berbagi method antar class.
- Constructor induk tidak dipanggil otomatis jika turunan punya constructor sendiri.
- Method pengganti harus kompatibel dengan tanda tangan method induk dan tidak boleh lebih tertutup aksesnya.

## Spesifications

| Teknologi | Keterangan |
|---|---|
| Bahasa | PHP |
| Versi uji | 8.3.6 |
| Paradigma | Object-Oriented Programming |

## Compability

| Fitur | PHP 7.4 | PHP 8.0+ |
|---|---|---|
| `extends`, `protected`, `final` method | Didukung | Didukung |
| *Constructor property promotion* (snippet 4) | Tidak didukung | Didukung |

## Reference

- PHP Documentation Group. (n.d.). *Object inheritance*. PHP Manual. https://www.php.net/manual/en/language.oop5.inheritance.php
- W3Schools. (n.d.). *PHP inheritance code challenge*. https://www.w3schools.com/php/php_challenges_oop_inheritance.asp
