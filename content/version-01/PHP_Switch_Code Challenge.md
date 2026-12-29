---
date: 2026-12-27T13:25:00+07:00
title: "PHP Code Challenge: Switch"
group: "PHP"
sorts: 67
terms: "programing"
owner: Rio Surya Saputra
description: "Latihan switch di PHP"
---

## General
Halaman ini berisi latihan tentang `switch`, yaitu perintah untuk memilih satu blok kode berdasarkan nilai sebuah ekspresi. Setiap pilihan ditulis dengan `case`, diakhiri `break` agar tidak berlanjut ke case berikutnya, dan `default` dipakai bila tidak ada yang cocok. Berikut lima latihan buatan sendiri beserta jawabannya.

## Attribute
- `switch`
- `case`
- `break`
- `default`

## Example
### code snipet 1: Nama hari

```php
<?php
$hari = 2;
switch ($hari) {
    case 1: echo "Senin"; break;
    case 2: echo "Selasa"; break;
    default: echo "Hari lain";
}
```

**Output:**

```text
Selasa
```

### code snipet 2: Dua case, satu hasil

```php
<?php
$hari = "Minggu";
switch ($hari) {
    case "Sabtu":
    case "Minggu":
        echo "Libur";
        break;
    default:
        echo "Masuk";
}
```

**Output:**

```text
Libur
```

### code snipet 3: Memakai default

```php
<?php
$warna = "ungu";
switch ($warna) {
    case "merah": echo "Berhenti"; break;
    case "hijau": echo "Jalan"; break;
    default: echo "Warna tidak dikenal";
}
```

**Output:**

```text
Warna tidak dikenal
```

### code snipet 4: Akibat tanpa break

```php
<?php
$level = 1;
switch ($level) {
    case 1: echo "Satu\n";
    case 2: echo "Dua\n"; break;
    case 3: echo "Tiga\n";
}
```

**Output:**

```text
Satu
Dua
```

### code snipet 5: Kalkulator sederhana

```php
<?php
$a = 8; $b = 2; $op = "/";
switch ($op) {
    case "+": echo $a + $b; break;
    case "-": echo $a - $b; break;
    case "*": echo $a * $b; break;
    case "/": echo $a / $b; break;
}
```

**Output:**

```text
4
```

## Security and Privacy
Sediakan `default` untuk menangani masukan yang tidak dikenal.

## Technical Summary
`switch` memakai perbandingan longgar (==), sedangkan `match` di PHP 8 memakai perbandingan ketat.

## Spesifications
PHP; dijalankan lewat command line.

## Compability
| Teknologi | Dukungan / padanan |
|---|---|
| JavaScript | switch |
| Java | switch |
| Kotlin | when |
| Rust | match |

## Reference
- W3Schools. (2026). *PHP Code Challenge: Switch*. https://www.w3schools.com/php/php_challenges_switch.asp
