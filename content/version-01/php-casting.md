---
date: 2026-12-29T09:00:00+07:00
title: "PHP Casting"
group: "PHP"
sorts: 13
terms: "programing"
owner: Insan Muliananda Hafiizh
description: "Guide to PHP type casting operators for strings, integers, floats, booleans, arrays, and objects with five extra examples."
---

# PHP Casting

## General
Terkadang Anda perlu mengubah sebuah variabel dari satu tipe data ke tipe data lainnya, atau menginginkan variabel memiliki tipe data tertentu. Di PHP, proses ini disebut *casting* dan dilakukan menggunakan pernyataan operator tipe data di dalam tanda kurung.

## Attributes
| Operator Casting | Pengertian |
|---|---|
| `(string)` | Mengonversi nilai variabel menjadi tipe data String |
| `(int)` | Mengonversi nilai variabel menjadi tipe data Integer |
| `(float)` | Mengonversi nilai variabel menjadi tipe data Float (bilangan desimal) |
| `(bool)` | Mengonversi nilai variabel menjadi tipe data Boolean (`true` atau `false`) |
| `(array)` | Mengonversi nilai variabel menjadi tipe data Array |
| `(object)` | Mengonversi nilai variabel menjadi tipe data Object (`stdClass`) |
| `(unset)` | Mengonversi variabel menjadi `NULL` (sudah usang/*deprecated* di PHP 7.2 dan dihapus di PHP 8.0) |

## Examples

### Cast ke String (`(string)`)
Untuk melakukan *casting* menjadi tipe data string, gunakan pernyataan `(string)`.

#### Contoh asli
```php
$a = 5;       // Integer
$b = 5.34;    // Float
$c = "hello"; // String
$d = true;    // Boolean
$e = NULL;    // NULL

$a = (string) $a;
$b = (string) $b;
$c = (string) $c;
$d = (string) $d;
$e = (string) $e;

//To verify the type of any object in PHP, use the var_dump() function:
var_dump($a);
var_dump($b);
var_dump($c);
var_dump($d);
var_dump($e);
```

#### 5 contoh tambahan
**1.**
```php
$umur = 21;
$umur = (string) $umur;
var_dump($umur);
```

**2.**
```php
$harga = 15.75;
$harga = (string) $harga;
var_dump($harga);
```

**3.**
```php
$aktif = false;
$aktif = (string) $aktif;
var_dump($aktif);
```

**4.**
```php
$kosong = NULL;
$kosong = (string) $kosong;
var_dump($kosong);
```

**5.**
```php
$kode = 1001;
$teksKode = (string) $kode;
echo "Kode: " . $teksKode;
```

### Cast ke Integer (`(int)`)
Untuk melakukan *casting* menjadi tipe data integer, gunakan pernyataan `(int)`. Bagian desimal pada float akan dibuang dan teks yang diawali angka akan diambil angkanya.

#### Contoh asli
```php
$a = 5;       // Integer
$b = 5.34;    // Float
$c = "25 kilometers"; // String
$d = "kilometers 25"; // String
$e = "hello"; // String
$f = true;    // Boolean
$g = NULL;    // NULL

$a = (int) $a;
$b = (int) $b;
$c = (int) $c;
$d = (int) $d;
$e = (int) $e;
$f = (int) $f;
$g = (int) $g;
```

#### 5 contoh tambahan
**1.**
```php
$nilai = 89.95;
$nilai = (int) $nilai;
var_dump($nilai);
```

**2.**
```php
$jarak = "40 meter";
$jarak = (int) $jarak;
var_dump($jarak);
```

**3.**
```php
$teks = "harga 5000";
$teks = (int) $teks;
var_dump($teks);
```

**4.**
```php
$status = true;
$status = (int) $status;
var_dump($status);
```

**5.**
```php
$data = NULL;
$data = (int) $data;
var_dump($data);
```

### Cast ke Float (`(float)`)
Untuk melakukan *casting* menjadi tipe data float (bilangan desimal), gunakan pernyataan `(float)`.

#### Contoh asli
```php
$a = 5;       // Integer
$b = 5.34;    // Float
$c = "25 kilometers"; // String
$d = "kilometers 25"; // String
$e = "hello"; // String
$f = true;    // Boolean
$g = NULL;    // NULL

$a = (float) $a;
$b = (float) $b;
$c = (float) $c;
$d = (float) $d;
$e = (float) $e;
$f = (float) $f;
$g = (float) $g;
```

#### 5 contoh tambahan
**1.**
```php
$jumlah = 12;
$jumlah = (float) $jumlah;
var_dump($jumlah);
```

**2.**
```php
$berat = "3.5 kg";
$berat = (float) $berat;
var_dump($berat);
```

**3.**
```php
$kata = "apel";
$kata = (float) $kata;
var_dump($kata);
```

**4.**
```php
$benar = true;
$benar = (float) $benar;
var_dump($benar);
```

**5.**
```php
$kosong = NULL;
$kosong = (float) $kosong;
var_dump($kosong);
```

### Cast ke Boolean (`(bool)`)
Untuk melakukan *casting* menjadi tipe data boolean, gunakan pernyataan `(bool)`. Nilai `0`, `0.0`, string kosong `""`, `"0"`, `NULL`, dan array kosong akan menjadi `false`, sedangkan nilai lainnya menjadi `true`.

#### Contoh asli
```php
$a = 5;       // Integer
$b = 5.34;    // Float
$c = 0;       // Integer
$d = -1;      // Integer
$e = 0.1;     // Float
$f = "hello"; // String
$g = "";      // String
$h = true;    // Boolean
$i = NULL;    // NULL

$a = (bool) $a;
$b = (bool) $b;
$c = (bool) $c;
$d = (bool) $d;
$e = (bool) $e;
$f = (bool) $f;
$g = (bool) $g;
$h = (bool) $h;
$i = (bool) $i;
```

#### 5 contoh tambahan
**1.**
```php
$angkaNol = 0;
$angkaNol = (bool) $angkaNol;
var_dump($angkaNol);
```

**2.**
```php
$angkaNegatif = -5;
$angkaNegatif = (bool) $angkaNegatif;
var_dump($angkaNegatif);
```

**3.**
```php
$teksKosong = "";
$teksKosong = (bool) $teksKosong;
var_dump($teksKosong);
```

**4.**
```php
$teksIsi = "belajar";
$teksIsi = (bool) $teksIsi;
var_dump($teksIsi);
```

**5.**
```php
$nilaiNull = NULL;
$nilaiNull = (bool) $nilaiNull;
var_dump($nilaiNull);
```

### Cast ke Array (`(array)`) dan Object (`(object)`)
Untuk mengubah tipe data lain menjadi array gunakan `(array)`, dan untuk mengubahnya menjadi object gunakan `(object)`.

#### Contoh asli
```php
$a = 5;       // Integer
$b = 5.34;    // Float
$c = "hello"; // String
$d = true;    // Boolean
$e = NULL;    // NULL

$a = (array) $a;
$b = (array) $b;
$c = (array) $c;
$d = (array) $d;
$e = (array) $e;
```

#### 5 contoh tambahan
**1.**
```php
$angka = 10;
$arr = (array) $angka;
var_dump($arr);
```

**2.**
```php
$nama = "Budi";
$arrNama = (array) $nama;
var_dump($arrNama);
```

**3.**
```php
$kosong = NULL;
$arrKosong = (array) $kosong;
var_dump($arrKosong);
```

**4.**
```php
$buah = array("apel", "jeruk", "mangga");
$objBuah = (object) $buah;
var_dump($objBuah);
```

**5.**
```php
$siswa = array("nama" => "Ani", "umur" => 17);
$objSiswa = (object) $siswa;
echo $objSiswa->nama;
```

## Security and Privacy
Melakukan *type casting* secara eksplisit (seperti `(int)` pada parameter ID dari input pengguna) membantu memastikan tipe data sesuai harapan sebelum diproses, namun tidak menggantikan validasi dan sanitasi data secara menyeluruh atau *prepared statements* pada kueri database.

## Technical Summary
Operator casting di PHP mengevaluasi ekspresi dan menghasilkan salinan nilai dengan tipe data target tanpa mengubah aturan dasar sistem tipe dinamis PHP.

## Specifications
Bagian dari spesifikasi inti bahasa PHP (PHP Type Juggling dan Type Casting).

## Compatibility
Operator `(string)`, `(int)`, `(float)`, `(bool)`, `(array)`, dan `(object)` didukung di seluruh versi PHP 5, PHP 7, dan PHP 8. Operator `(unset)` sudah dihapus mulai PHP 8.0.

## References
W3Schools PHP Type Casting: https://www.w3schools.com/php/php_casting.asp
