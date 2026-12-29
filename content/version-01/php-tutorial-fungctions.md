---
date: 2026-12-27T09:00:00+07:00
title: "PHP Functions"
group: "PHP"
sorts: 25
terms: "programing"
owner: "Ghina Tsawab"
description: "A guide to PHP functions, covering declaration, calling, parameters, default values, return values, pass by reference, variadic arguments, and type declarations."
---

## General

PHP punya lebih dari 1000 fungsi bawaan, dan kita juga bisa membuat fungsi sendiri. Fungsi adalah sekumpulan perintah yang hanya berjalan ketika **dipanggil**, bukan otomatis saat halaman dimuat ([W3Schools, n.d.](https://www.w3schools.com/php/php_functions.asp)).

## Attribute

- **Membuat fungsi:** pakai kata `function`, lalu nama (diawali huruf atau garis bawah) dan isi di dalam `{ }`. Nama fungsi tidak membedakan huruf besar dan kecil untuk A sampai Z ([PHP Manual: User-defined functions](https://www.php.net/manual/en/functions.user-defined.php)).
- **Memanggil fungsi:** tulis namanya diikuti `()`.
- **Parameter:** data yang dikirim ke dalam fungsi.
- **Nilai default:** dipakai jika argumen tidak diisi, dan harus berupa ekspresi konstan ([PHP Manual: Function arguments](https://www.php.net/manual/en/functions.arguments.php)).
- **Return:** mengakhiri fungsi dan mengembalikan nilai ([PHP Manual: Returning values](https://www.php.net/manual/en/functions.returning-values.php)).
- **Pass by reference (`&`):** fungsi bisa mengubah variabel asli milik pemanggil ([PHP Manual: Function arguments](https://www.php.net/manual/en/functions.arguments.php)).
- **Variadic (`...`):** menerima argumen sebanyak apa pun sebagai array. Hanya boleh satu dan harus di urutan terakhir ([PHP Manual: Function arguments](https://www.php.net/manual/en/functions.arguments.php)).
- **Deklarasi tipe:** sejak PHP 7.0, tipe skalar pada parameter dan tipe nilai kembalian bisa ditentukan ([PHP Manual: New features 7.0](https://www.php.net/manual/en/migration70.new-features.php)). `declare(strict_types=1);` membuat aturannya ketat dan harus ditulis paling awal. Aturan ketat berlaku pada pemanggilan dari file yang mengaktifkannya ([PHP Manual: Type declarations](https://www.php.net/manual/en/language.types.declarations.php)).

## Example

### code snipet 1: Membuat Fungsi
**1. Salam**
```php
<?php
function salam() {
  echo "Halo!";
}

salam();
?>
```

Output: `Halo!`

**2. Nama buah**
```php
<?php
function buah() {
  echo "Apel";
}

buah();
?>
```

Output: `Apel`

**3. Ucapan pagi**
```php
<?php
function pagi() {
  echo "Selamat pagi";
}

pagi();
?>
```

Output: `Selamat pagi`

**4. Nama kampus**
```php
<?php
function kampus() {
  echo "Ini kampusku";
}

kampus();
?>
```

Output: `Ini kampusku`

**5. Penutup**
```php
<?php
function selesai() {
  echo "Terima kasih";
}

selesai();
?>
```

Output: `Terima kasih`

### code snipet 2: Memanggil Fungsi
**1. Sekali**
```php
<?php
function apel() {
  echo "Apel ";
}

apel();
?>
```

Output: `Apel`

**2. Dua kali**
```php
<?php
function jeruk() {
  echo "Jeruk ";
}

jeruk();
jeruk();
?>
```

Output: `Jeruk Jeruk`

**3. Dalam perulangan**
```php
<?php
function bintang() {
  echo "*";
}

for ($i = 0; $i < 5; $i++) {
  bintang();
}
?>
```

Output: `*****`

**4. Huruf besar tetap bisa**
```php
<?php
function halo() {
  echo "Halo";
}

HALO();
?>
```

Output: `Halo`

**5. Fungsi memanggil fungsi**
```php
<?php
function nama() {
  echo "Mangga";
}
function kalimat() {
  echo "Saya suka ";
  nama();
}

kalimat();
?>
```

Output: `Saya suka Mangga`

### code snipet 3: Parameter
**1. Nama**
```php
<?php
function sapa($nama) {
  echo "Halo $nama";
}

sapa("Budi");
?>
```

Output: `Halo Budi`

**2. Dua parameter**
```php
<?php
function stok($buah, $jumlah) {
  echo "$buah ada $jumlah";
}

stok("Apel", 5);
?>
```

Output: `Apel ada 5`

**3. Luas**
```php
<?php
function luas($p, $l) {
  echo $p * $l;
}

luas(4, 3);
?>
```

Output: `12`

**4. Harga**
```php
<?php
function harga($buah, $rp) {
  echo "$buah Rp$rp";
}

harga("Melon", 12000);
?>
```

Output: `Melon Rp12000`

**5. Kuadrat**
```php
<?php
function kuadrat($n) {
  echo $n * $n;
}

kuadrat(6);
?>
```

Output: `36`

### code snipet 4: Nilai Default
**1. Buah**
```php
<?php
function makan($buah = "Apel") {
  echo "Makan $buah";
}

makan();
?>
```

Output: `Makan Apel`

**2. Default diganti**
```php
<?php
function minum($jus = "Jeruk") {
  echo "Jus $jus";
}

minum("Mangga");
?>
```

Output: `Jus Mangga`

**3. Jumlah**
```php
<?php
function beli($n = 1) {
  echo "Beli $n";
}

beli();
?>
```

Output: `Beli 1`

**4. Diskon**
```php
<?php
function bayar($harga, $diskon = 1000) {
  echo $harga - $diskon;
}

bayar(5000);
?>
```

Output: `4000`

**5. Kelas**
```php
<?php
function kelas($k = "3B") {
  echo "Kelas $k";
}

kelas();
?>
```

Output: `Kelas 3B`

### code snipet 5: Return
**1. Tambah**
```php
<?php
function tambah($a, $b) {
  return $a + $b;
}

echo tambah(2, 3);
?>
```

Output: `5`

**2. Kurang**
```php
<?php
function kurang($a, $b) {
  return $a - $b;
}

echo kurang(10, 4);
?>
```

Output: `6`

**3. Gabung teks**
```php
<?php
function gabung($a, $b) {
  return $a . " " . $b;
}

echo gabung("Buah", "Naga");
?>
```

Output: `Buah Naga`

**4. Total harga**
```php
<?php
function total($harga, $n) {
  return $harga * $n;
}

echo total(3000, 4);
?>
```

Output: `12000`

**5. Genap atau ganjil**
```php
<?php
function cek($n) {
  return $n % 2 == 0 ? "Genap" : "Ganjil";
}

echo cek(7);
?>
```

Output: `Ganjil`

### code snipet 6: Pass by Reference
**1. Tambah 5**
```php
<?php
function ubah(&$x) {
  $x += 5;
}

$data = 2;
ubah($data);
echo $data;
?>
```

Output: `7`

**2. Stok berkurang**
```php
<?php
function ubah(&$x) {
  $x -= 1;
}

$data = 10;
ubah($data);
echo $data;
?>
```

Output: `9`

**3. Gandakan**
```php
<?php
function ubah(&$x) {
  $x *= 2;
}

$data = 8;
ubah($data);
echo $data;
?>
```

Output: `16`

**4. Ganti nama**
```php
<?php
function ubah(&$x) {
  $x = "Pir";
}

$data = "Apel";
ubah($data);
echo $data;
?>
```

Output: `Pir`

**5. Tambah teks**
```php
<?php
function ubah(&$x) {
  $x .= " manis";
}

$data = "Kiwi";
ubah($data);
echo $data;
?>
```

Output: `Kiwi manis`

### code snipet 7: Variadic
**1. Jumlah angka**
```php
<?php
function jumlah(...$n) {
  return array_sum($n);
}

echo jumlah(1, 2, 3);
?>
```

Output: `6`

**2. Banyak buah**
```php
<?php
function daftar(...$buah) {
  echo implode(", ", $buah);
}

daftar("Apel", "Jeruk", "Kiwi");
?>
```

Output: `Apel, Jeruk, Kiwi`

**3. Menghitung argumen**
```php
<?php
function hitung(...$x) {
  return count($x);
}

echo hitung("a", "b", "c", "d");
?>
```

Output: `4`

**4. Terbesar**
```php
<?php
function terbesar(...$n) {
  return max($n);
}

echo terbesar(4, 9, 2);
?>
```

Output: `9`

**5. Dengan parameter biasa**
```php
<?php
function keranjang($pemilik, ...$buah) {
  echo "$pemilik: " . count($buah) . " buah";
}

keranjang("Sari", "Apel", "Pir");
?>
```

Output: `Sari: 2 buah`

### code snipet 8: Deklarasi Tipe
**1. int**
```php
<?php
declare(strict_types=1);

function tambah(int $a, int $b): int {
  return $a + $b;
}

echo tambah(4, 5);
?>
```

Output: `9`

**2. float**
```php
<?php
declare(strict_types=1);

function setengah(int $n): float {
  return $n / 2;
}

echo setengah(5);
?>
```

Output: `2.5`

**3. string**
```php
<?php
declare(strict_types=1);

function sapa(string $nama): string {
  return "Hai $nama";
}

echo sapa("Dani");
?>
```

Output: `Hai Dani`

**4. bool**
```php
<?php
declare(strict_types=1);

function matang(string $warna): bool {
  return $warna === "kuning";
}

var_dump(matang("kuning"));
?>
```

Output: `bool(true)`

**5. Tipe salah ditolak**
```php
<?php
declare(strict_types=1);

function kali(int $n): int {
  return $n * 2;
}

try {
  kali("5");
} catch (TypeError $e) {
  echo "Tipe salah";
}
?>
```

Output: `Tipe salah`

## Security and Privacy

Referensi yang dipakai tidak membahas keamanan dan privasi untuk topik ini.

## Technical Summary

- Fungsi hanya berjalan ketika dipanggil, bukan otomatis saat halaman dimuat.
- Nama fungsi tidak membedakan huruf besar dan kecil.
- `return` mengakhiri fungsi dan mengembalikan nilai.
- `&` membuat fungsi bisa mengubah variabel asli milik pemanggil.
- Parameter variadic (`...`) hanya boleh satu dan harus di urutan terakhir.
- `declare(strict_types=1);` harus ditulis paling awal.

## Spesifications

| Item | Keterangan |
|---|---|
| Bahasa | PHP |
| Fungsi bawaan | Lebih dari 1000 ([W3Schools](https://www.w3schools.com/php/php_functions.asp)) |
| Tipe skalar dan tipe kembalian | Sejak [PHP 7.0](https://www.php.net/manual/en/migration70.new-features.php) |

## Compability

| Fitur | Versi PHP |
|---|---|
| Tipe skalar pada parameter dan tipe nilai kembalian | [7.0 ke atas](https://www.php.net/manual/en/migration70.new-features.php) |
| Tipe `void` dan tipe *nullable* | [7.1 ke atas](https://www.php.net/manual/en/language.types.declarations.php) |

## Reference

- W3Schools. (n.d.). *PHP functions*. [https://www.w3schools.com/php/php_functions.asp](https://www.w3schools.com/php/php_functions.asp)
- The PHP Documentation Group. (n.d.). *User-defined functions*. PHP Manual. [https://www.php.net/manual/en/functions.user-defined.php](https://www.php.net/manual/en/functions.user-defined.php)
- The PHP Documentation Group. (n.d.). *Function arguments*. PHP Manual. [https://www.php.net/manual/en/functions.arguments.php](https://www.php.net/manual/en/functions.arguments.php)
- The PHP Documentation Group. (n.d.). *Returning values*. PHP Manual. [https://www.php.net/manual/en/functions.returning-values.php](https://www.php.net/manual/en/functions.returning-values.php)
- The PHP Documentation Group. (n.d.). *Type declarations*. PHP Manual. [https://www.php.net/manual/en/language.types.declarations.php](https://www.php.net/manual/en/language.types.declarations.php)
- The PHP Documentation Group. (n.d.). *New features (PHP 7.0)*. PHP Manual. [https://www.php.net/manual/en/migration70.new-features.php](https://www.php.net/manual/en/migration70.new-features.php)

