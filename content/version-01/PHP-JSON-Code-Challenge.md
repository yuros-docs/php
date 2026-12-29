---
date: 2026-12-28T09:00:00+07:00
title: "PHP JSON Code Challenge"
group: "PHP"
sorts: 91
terms: "programing"
owner: Nur Adelia Sispa
description: "Explanation of JSON processing in PHP along with example code."
---

## General

JSON (JavaScript Object Notation) adalah format teks untuk menyimpan dan bertukar data. PHP menyediakan `json_encode()` untuk mengubah data PHP menjadi JSON, dan `json_decode()` untuk mengubah JSON menjadi data PHP.

Secara bawaan, objek JSON diubah menjadi objek PHP. Jika parameter kedua diisi `true`, hasilnya menjadi array asosiatif. Code Challenge adalah latihan menulis kode untuk menguji pemahaman materi ini.

## Attribute

| Istilah | Penjelasan |
|---|---|
| `json_encode()` | Data PHP menjadi JSON |
| `json_decode()` | JSON menjadi data PHP |
| `true` | Hasil decode berupa array asosiatif |
| `->` | Mengakses properti objek |
| `json_last_error_msg()` | Pesan error JSON terakhir |

## Example

Bentuk umum:

```php
<?php
$json = json_encode($data);
$data = json_decode($json, true);
?>
```

### code snipet 1

Data mahasiswa menjadi JSON.

```php
<?php
$mahasiswa = ["nama" => "Adel", "kelas" => "A"];
echo json_encode($mahasiswa);
?>
```

Output:

```
{"nama":"Adel","kelas":"A"}
```

### code snipet 2

Daftar alat tulis menjadi JSON.

```php
<?php
$alat = ["Pulpen", "Buku"];
echo json_encode($alat);
?>
```

Output:

```
["Pulpen","Buku"]
```

### code snipet 3

Membaca data buku sebagai objek.

```php
<?php
$json = '{"judul":"Basis Data","stok":4}';
$buku = json_decode($json);
echo "$buku->judul tersisa $buku->stok";
?>
```

Output:

```
Basis Data tersisa 4
```

### code snipet 4

Membaca daftar harga sebagai array.

```php
<?php
$json = '{"Bakso":12000,"Soto":15000}';
$harga = json_decode($json, true);
foreach ($harga as $menu => $rupiah) {
    echo "$menu: $rupiah\n";
}
?>
```

Output:

```
Bakso: 12000
Soto: 15000
```

### code snipet 5

Mendeteksi JSON yang salah.

```php
<?php
$json = '{"nama":}';
$data = json_decode($json);
if ($data === null) {
    echo json_last_error_msg();
}
?>
```

Output:

```
Syntax error
```

## Security and Privacy

- Selalu periksa JSON dari pengguna sebelum diproses.
- Jangan menyertakan kata sandi atau data sensitif dalam JSON yang dikirim ke browser.

## Technical Summary

- Teks JSON memakai tanda petik ganda untuk key dan string.
- `json_decode()` menghasilkan `null` jika JSON tidak valid.

## Spesifications

| Item | Keterangan |
|---|---|
| Bahasa | PHP |
| Format data | JSON |
| Ekstensi file | `.php` |

## Compability

| Teknologi | Dukungan | Keterangan |
|---|---|---|
| PHP 8 | Ya | Ekstensi JSON selalu tersedia |
| JavaScript | Ya | Memakai `JSON.parse()` |
| Web API | Ya | Format pertukaran data yang umum |

## Reference

- W3Schools. (n.d.). *PHP JSON*. Retrieved December 28, 2026, from https://www.w3schools.com/php/php_json.asp
