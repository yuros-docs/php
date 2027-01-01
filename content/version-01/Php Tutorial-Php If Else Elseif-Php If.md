---
date: 2026-12-29T08:35:00+07:00
title: "PHP If Statements"
group: "PHP If... Else... Elseif"
sorts: 28
terms: "programming"
owner: Safarah Nadia Shifa
description: "An overview of conditional if statements, strict comparison operators, and logical expressions in PHP."
---

## General
Pernyataan `if` di PHP digunakan untuk menjalankan sekumpulan kode hanya jika suatu kondisi terpenuhi (bernilai `true`). Fitur ini adalah fondasi utama pengambilan keputusan dalam aplikasi web—mulai dari mengecek apakah pengguna sudah login, memvalidasi nilai input, hingga menentukan pesan yang tampil di layar.

Di dalam kondisi `if`, kita dapat memakai operator perbandingan (`==`, `===`, `!=`, `<`, `>`) maupun menggabungkan beberapa syarat sekaligus dengan operator logika (`&&`, `||`, `!`).

## Attribute
- **Sintaks dasar**: `if (kondisi) { /* kode */ }`.
- **Perbandingan ketat `===`**: Memeriksa kesamaan nilai sekaligus tipe data.
- **Operator logika**: `&&` (DAN), `||` (ATAU), `!` (BUKAN).
- **Sintaks alternatif**: Di dalam file template HTML, bisa ditulis sebagai `if (kondisi): ... endif;`.

## Example

### code snipet 1
Contoh dasar pernyataan `if`.
```php
<?php
$jam = 10;
if ($jam < 12) {
    echo "Selamat pagi!";
}
?>
```

### code snipet 2
Membandingkan nilai dan tipe data dengan operator ketat `===`.
```php
<?php
$angka = 5;
if ($angka === 5) {
    echo "Nilainya 5 dan bertipe integer.";
}
?>
```

### code snipet 3
Menggabungkan dua kondisi dengan operator logika `&&`.
```php
<?php
$umur = 20;
$punyaKartu = true;

if ($umur >= 18 && $punyaKartu) {
    echo "Diizinkan masuk.";
}
?>
```

### code snipet 4
Menggunakan operator `||` untuk salah satu kondisi benar.
```php
<?php
$hari = "Sabtu";
if ($hari == "Sabtu" || $hari == "Minggu") {
    echo "Hari libur!";
}
?>
```

### code snipet 5
Sintaks singkat `if` untuk satu baris perintah.
```php
<?php
$nilai = 85;
if ($nilai >= 75) echo "Lulus!";
?>
```

## Security and Privacy
Saat memeriksa kata sandi, token, atau hak akses di dalam `if`, selalu utamakan operator ketat `===` dibanding `==` untuk mencegah celah *type juggling* di PHP (misalnya `"0e123"` dianggap sama dengan `"0"` pada perbandingan longgar).

## Technical Summary
PHP mengevaluasi ekspresi kondisi secara *lazy* (short-circuit evaluation). Pada `$a && $b`, jika `$a` sudah bernilai `false`, PHP tidak akan mengevaluasi `$b`. Sifat ini sering dipakai untuk memastikan sebuah variabel ada (`isset()`) sebelum nilainya dibaca.

## Spesifications
- **Bahasa**: PHP (rekomendasi PHP 8.x)
- **Tipe kondisi**: Boolean (atau nilai yang dievaluasi sebagai truthy/falsy)
- **Operator terkait**: `==`, `===`, `!=`, `!==`, `<`, `>`, `<=`, `>=`, `&&`, `||`

## Compability

| Lingkungan / Versi | Status Dukungan | Keterangan |
| --- | --- | --- |
| PHP 8.x | Didukung penuh | Direkomendasikan untuk produksi |
| PHP 7.4 | Didukung penuh | Kompatibel dengan seluruh contoh |
| Windows (XAMPP/Laragon) | Didukung penuh | Siap dijalankan lokal |
| Linux (Apache/Nginx + PHP-FPM) | Didukung penuh | Standar server web |

## Reference
- PHP Group. (n.d.). *if—Control structures*. Retrieved December 28, 2026, from https://www.php.net/manual/en/control-structures.if.php
- W3Schools. (n.d.). *PHP if statements*. Retrieved December 28, 2026, from https://www.w3schools.com/php/php_if_else.asp
