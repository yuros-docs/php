---
date: 2026-12-28T12:00:00+07:00
title: "PHP Operators"
group: "PHP"
sorts: 51
terms: "programming"
owner: "Davina Shafa Malika"
description: "Operator groups in PHP for calculating, comparing, and combining values"
---

## General

**Operator** adalah simbol atau kata khusus untuk melakukan operasi pada variabel dan nilai.

### Jenis Operator
- **Aritmatika:** `+`, `-`, `*`, `/`, `%` (sisa bagi), `**` (pangkat).
- **Penugasan:** `=`, `+=`, `-=`, `*=`, `/=`, `%=`.
- **Perbandingan:** `==` (nilai sama), `===` (nilai dan tipe sama), `!=`, `<>`, `!==`, `>`, `<`, `>=`, `<=`, dan `<=>` (*spaceship*, hasilnya negatif, nol, atau positif).
- **Increment/decrement:** `++$x` dan `--$x` mengubah nilai dulu baru dipakai, sedangkan `$x++` dan `$x--` kebalikannya.
- **Logika:** `and`, `&&`, `or`, `||`, `xor`, `!`.
- **String:** `.` menggabungkan teks, `.=` menambahkan teks ke variabel.
- **Array:** `+` (gabungan), `==`, `===`, `!=`, `<>`, `!==`.
- **Kondisional:** `?:` (*ternary*) memilih nilai berdasarkan kondisi, dan `??` memberi nilai cadangan jika variabel tidak ada atau `null`.

## Attribute

| Informasi | Keterangan |
|---|---|
| Topik | Operators |
| Bahasa | PHP |
| Tingkat | Pemula |
| Prasyarat | Variabel dan tipe data |
| Jalur materi | PHP TUTORIAL → PHP Operators → Operators |

## Example

### Code snippet 1: Total Belanja
```php
<?php
$harga = 5000;
$jumlah = 3;
echo $harga * $jumlah; // 15000
?>
```

### Code snippet 2: Ganjil atau Genap
```php
<?php
$angka = 7;
echo $angka % 2 == 0 ? "Genap" : "Ganjil"; // Ganjil
?>
```

### Code snippet 3: Perbandingan Nilai dan Tipe
```php
<?php
var_dump(10 == "10");  // bool(true)
var_dump(10 === "10"); // bool(false)
?>
```

### Code snippet 4: Menggabungkan Teks
```php
<?php
$sapaan = "Halo, ";
$sapaan .= "Rina";
echo $sapaan; // Halo, Rina
?>
```

### Code snippet 5: Nama Cadangan
```php
<?php
$nama = $_GET["nama"] ?? "Tamu";
echo htmlspecialchars($nama); // Tamu, jika parameter tidak ada
?>
```

## Security and Privacy

- Untuk data penting, pakai `===` agar tidak terjadi konversi tipe yang tidak diharapkan.
- Input seperti `$_GET` harus disaring atau di-*escape* sebelum ditampilkan.
- Kata sandi diperiksa dengan `password_verify()`, bukan `==`.

## Technical Summary

- `&&` dan `||` memiliki prioritas lebih tinggi daripada `=`, sedangkan `and` dan `or` lebih rendah.

## Specifications

- Bahasa: PHP
- `<=>` dan `??` tersedia sejak PHP 7

## Compatibility

| Teknologi | Dukungan | Keterangan |
|---|---|---|
| PHP 8 | Ya | Aturan perbandingan teks dan angka berbeda dari PHP 7 |
| PHP 7 | Ya | Mendukung `<=>` dan `??` |
| Apache dan Nginx | Ya | Lewat interpreter PHP |

## Reference

- The PHP Group. (n.d.). *Operators*. PHP Manual. Retrieved December 28, 2026, from https://www.php.net/manual/en/language.operators.php
- W3Schools. (n.d.). *PHP operators*. Retrieved December 28, 2026, from https://www.w3schools.com/php/php_operators.asp
