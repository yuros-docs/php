---
date: 2026-12-29T09:17:00+07:00
title: "PHP Functions Code Challenge"
group: "php"
sorts: 1
terms: "programing"
owner: Rizziq Akbar
description: "Documentation for the PHP Functions coding challenge covering function declaration, parameters, string interpolation with newline, and multiple invocations."
---

## General
Tantangan *Functions* pada PHP melatih pembuatan fungsi bernama `greet` dengan satu parameter `$name` yang mencetak `Hello ` diikuti nilai `$name` dan karakter baris baru (`\n`), lalu memanggilnya dua kali dengan `"Anna"` dan `"Ben"` sehingga menghasilkan dua baris keluaran: `Hello Anna` dan `Hello Ben`.

## Attribute

| Konstruksi / Elemen | Jenis | Deskripsi |
| :--- | :--- | :--- |
| `function greet($name)` | Function declaration | Mendefinisikan fungsi bernama `greet` yang menerima satu argumen `$name`. |
| `$name` | Parameter | Variabel lokal yang menampung nilai saat fungsi dipanggil. |
| `echo` | Language construct | Mencetak keluaran teks ke *output stream*. |
| `\n` | Escape sequence | Karakter baris baru; diproses sebagai *newline* di dalam string kutip ganda (`"..."`). |
| `greet("Anna")` | Function call | Menjalankan fungsi dengan argumen string `"Anna"`. |

## Example

### 1. Solusi Lengkap Tantangan Functions
Mendefinisikan `greet()` lalu memanggilnya untuk `"Anna"` dan `"Ben"`.

```php
<?php
function greet($name) {
    echo "Hello $name\n";
}

greet("Anna");
greet("Ben");
```

### 2. Penggabungan String Eksplisit dengan Operator `.`
Alternatif pencetakan menggunakan konkatenasi string.

```php
<?php
function greet($name) {
    echo 'Hello ' . $name . "\n";
}

greet("Anna");
greet("Ben");
```

### 3. Nilai Bawaan (Default Parameter)
Menyediakan nama cadangan bila argumen tidak diberikan.

```php
<?php
function greet($name = "Guest") {
    echo "Hello $name\n";
}

greet();
greet("Anna");
```

### 4. Deklarasi Tipe Parameter (Strict / Scalar Type)
Membatasi `$name` agar bertipe `string` untuk kejelasan kontrak fungsi.

```php
<?php
declare(strict_types=1);

function greet(string $name): void {
    echo "Hello $name\n";
}

greet("Anna");
greet("Ben");
```

### 5. Mengembalikan String Dibanding Mencetak Langsung
Memisahkan format teks dari *output* agar mudah diuji.

```php
<?php
function formatGreeting(string $name): string {
    return "Hello $name\n";
}

echo formatGreeting("Anna");
echo formatGreeting("Ben");
```

## Security and Privacy
Jika nilai `$name` berasal dari input pengguna pada konteks web (HTML), lakukan *escaping* dengan `htmlspecialchars()` sebelum mencetaknya untuk mencegah serangan XSS.

## Technical Summary
`function greet($name)` mendaftarkan simbol fungsi pada *symbol table* PHP; setiap pemanggilan mendorong *frame* argumen baru dan mengeksekusi `echo` dengan interpolasi `\n` pada string kutip ganda.

## Spesifications
PHP Language Specification — User-defined functions, parameters, and double-quoted string escape sequences (`\n`).

## Compability

| Teknologi / Target | Status Kompatibilitas | Catatan |
| :--- | :--- | :--- |
| PHP 7.x / 8.x (CLI) | Didukung penuh | `\n` tampil sebagai baris baru langsung di terminal. |
| PHP 7.x / 8.x (Web / Browser) | Parsial | `\n` tetap ada di *source* HTML; gunakan `<br>` atau `nl2br()` untuk baris baru visual. |
| Static Analysis / IDE | Didukung penuh | Mendukung *type hints* dan *return types* pada PHP modern. |

## Reference
- W3Schools. (n.d.). *PHP Functions*. Retrieved December 29, 2026, from https://www.w3schools.com/php/php_functions.asp
- PHP Manual. (n.d.). *User-defined functions*. Retrieved December 29, 2026, from https://www.php.net/manual/en/functions.user-defined.php
