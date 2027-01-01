---
date: 2026-12-29T09:00:00+07:00
title: "PHP Filters Advanced"
group: "PHP"
sorts: 89
terms: "programing"
owner: Syifa Nayla Putri
description: "Dokumentasi validasi dan sanitasi data lanjutan dengan filter PHP"
---

## General

Fungsi `filter_var()` dipakai untuk memeriksa (*validate*) atau membersihkan (*sanitize*) data. Pada penggunaan lanjutan, filter diberi opsi atau *flag* agar aturannya lebih spesifik, misalnya membatasi rentang angka atau jenis alamat IP.

## Attribute

| Atribut | Penjelasan |
|---|---|
| `filter_var()` | Menyaring satu nilai dengan filter tertentu |
| `FILTER_VALIDATE_INT` | Memeriksa bilangan bulat |
| `min_range`, `max_range` | Batas terendah dan tertinggi |
| `FILTER_VALIDATE_IP` | Memeriksa alamat IP |
| `FILTER_FLAG_IPV6` | Hanya menerima IPv6 |
| `FILTER_VALIDATE_URL` | Memeriksa format URL |
| `FILTER_FLAG_QUERY_REQUIRED` | URL wajib memiliki *query string* |
| `FILTER_SANITIZE_SPECIAL_CHARS` | Mengubah karakter khusus HTML menjadi entitas |
| `FILTER_FLAG_STRIP_HIGH` | Membuang karakter dengan nilai byte di atas 127 |

## Example

### code snipet 1

Memeriksa bilangan dalam rentang tertentu.

```php
<?php
$opsi = ["options" => ["min_range" => 1, "max_range" => 100]];
foreach ([75, 150] as $umur) {
    $hasil = filter_var($umur, FILTER_VALIDATE_INT, $opsi);
    echo $umur, $hasil === false ? " di luar rentang" : " dalam rentang", PHP_EOL;
}
```

Output:

```text
75 dalam rentang
150 di luar rentang
```

### code snipet 2

Memeriksa alamat IPv6.

```php
<?php
foreach (["2001:db8::1", "192.168.1.1"] as $ip) {
    $valid = filter_var($ip, FILTER_VALIDATE_IP, FILTER_FLAG_IPV6) !== false;
    echo $ip, $valid ? " adalah IPv6" : " bukan IPv6", PHP_EOL;
}
```

Output:

```text
2001:db8::1 adalah IPv6
192.168.1.1 bukan IPv6
```

### code snipet 3

Memastikan URL memiliki *query string*.

```php
<?php
$daftar = ["https://example.com/cari?q=kamus", "https://example.com"];
foreach ($daftar as $url) {
    $valid = filter_var($url, FILTER_VALIDATE_URL, FILTER_FLAG_QUERY_REQUIRED) !== false;
    echo $url, $valid ? " punya query string" : " tidak punya query string", PHP_EOL;
}
```

Output:

```text
https://example.com/cari?q=kamus punya query string
https://example.com tidak punya query string
```

### code snipet 4

Membersihkan teks dari karakter khusus.

```php
<?php
$teks = "<b>Café Buku</b>";
echo filter_var($teks, FILTER_SANITIZE_SPECIAL_CHARS, FILTER_FLAG_STRIP_HIGH), PHP_EOL;
```

Output:

```text
&#60;b&#62;Caf Buku&#60;/b&#62;
```

### code snipet 5

Membedakan angka `0` yang valid dengan hasil gagal.

```php
<?php
$stok = filter_var("0", FILTER_VALIDATE_INT, ["options" => ["min_range" => 0]]);
var_dump($stok);
var_dump($stok == false);
var_dump($stok === false);
```

Output:

```text
int(0)
bool(true)
bool(false)
```

## Security and Privacy

- Validasi data di server, meskipun sudah divalidasi di browser.
- URL yang lolos validasi belum tentu aman, jadi periksa juga skema dan domainnya.
- Validasi dan sanitasi tidak menggantikan *prepared statement* untuk query database.
- Hindari mencatat data pribadi, seperti alamat IP, tanpa keperluan yang jelas.

## Technical Summary

- *Validate* memeriksa data, sedangkan *sanitize* mengubah data.
- Gunakan `=== false` atau `!== false` untuk memeriksa kegagalan.
- `FILTER_FLAG_STRIP_HIGH` juga membuang huruf beraksen seperti `é`.

## Spesifications

| Spesifikasi | Keterangan |
|---|---|
| Bahasa | PHP |
| Lingkungan uji | PHP 8.3.6 (CLI) |
| Ekstensi PHP | Filter |
| Ekstensi file | `.php` |

## Compability

| Teknologi | Keterangan |
|---|---|
| Apache dan Nginx | Dapat menjalankan kode PHP ini lewat konfigurasi yang sesuai |
| Formulir HTML | Data kiriman dapat diperiksa dengan `filter_input()` |
| MySQL | Data tervalidasi tetap dikirim dengan *prepared statement* |
| UTF-8 | `FILTER_FLAG_STRIP_HIGH` membuang karakter non-ASCII |

## Reference

- W3Schools. (n.d.). *PHP filters advanced*. Retrieved December 29, 2026, from https://www.w3schools.com/php/php_filter_advanced.asp
