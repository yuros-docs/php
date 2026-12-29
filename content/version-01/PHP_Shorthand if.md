---
date: 2026-12-27T11:20:00+07:00
title: "PHP Shorthand if"
group: "PHP"
sorts: 32
terms: "programing"
owner: Rio Surya Saputra
description: "Penulisan singkat if di PHP"
---

## General
Percabangan sederhana di PHP bisa ditulis dalam satu baris.

- Jika hanya satu pernyataan: `if (kondisi) pernyataan;`
- *Ternary operator*: `kondisi ? nilai_jika_benar : nilai_jika_salah`
- Ternary bisa disimpan ke variabel atau langsung dicetak.

## Attribute
- `if` satu baris
- `? :` ternary
- `?:` bentuk singkat
- `??` null coalescing

## Example
### code snipet 1: if satu baris

```php
<?php
$a = 5;
if ($a < 10) echo "Kurang dari 10";
```

**Output:**

```text
Kurang dari 10
```

### code snipet 2: Ternary untuk kelulusan

```php
<?php
$nilai = 75;
echo $nilai >= 70 ? "Lulus" : "Tidak lulus";
```

**Output:**

```text
Lulus
```

### code snipet 3: Menyimpan hasil ternary

```php
<?php
$umur = 20;
$status = $umur >= 17 ? "Dewasa" : "Anak";
echo $status;
```

**Output:**

```text
Dewasa
```

### code snipet 4: Ganjil atau genap

```php
<?php
$n = 7;
echo "$n adalah bilangan " . ($n % 2 == 0 ? "genap" : "ganjil");
```

**Output:**

```text
7 adalah bilangan ganjil
```

### code snipet 5: Ternary bertingkat

```php
<?php
$skor = 65;
echo $skor >= 80 ? "A" : ($skor >= 60 ? "B" : "C");
```

**Output:**

```text
B
```

## Security and Privacy
Gunakan `htmlspecialchars()` bila hasil yang dicetak berasal dari pengguna.

## Technical Summary
Ternary bertingkat wajib diberi kurung sejak PHP 8.

## Spesifications
PHP; dijalankan lewat command line.

## Compability
| Teknologi | Dukungan / padanan |
|---|---|
| JavaScript | ternary ? : |
| Java | ternary ? : |
| Kotlin | if sebagai ekspresi |
| Python | a if kondisi else b |

## Reference
- W3Schools. (2026). *PHP Shorthand if*. https://www.w3schools.com/php/php_if_shorthand.asp
