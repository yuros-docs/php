---
date: 2026-12-28T09:00:00+07:00
title: "PHP Match Code Challenge"
group: "PHP"
sorts: 46
terms: "programing"
owner: Nur Adelia Sispa
description: "Explanation of the match expression in PHP along with example code."
---

## General

`match` adalah ekspresi untuk memilih hasil berdasarkan suatu nilai. Fitur ini tersedia sejak PHP 8.0 dan mirip `switch`, tetapi lebih ringkas.

`match` membandingkan secara ketat (tipe data dan nilainya harus sama), langsung menghasilkan nilai, dan tidak memerlukan `break`. Jika tidak ada yang cocok dan tidak ada `default`, muncul error. Code Challenge adalah latihan menulis kode untuk menguji pemahaman materi ini.

## Attribute

| Istilah | Penjelasan |
|---|---|
| `match` | Memulai ekspresi pencocokan |
| `=>` | Menghubungkan kondisi dengan hasil |
| `,` | Menggabungkan beberapa kondisi |
| `default` | Hasil jika tidak ada yang cocok |
| `UnhandledMatchError` | Error jika nilai tidak tertangani |

## Example

Bentuk umum:

```php
<?php
$hasil = match ($nilai) {
    kondisi1 => hasil1,
    kondisi2 => hasil2,
    default => hasilLain,
};
?>
```

### code snipet 1

Memilih minuman dari nomor pesanan.

```php
<?php
$nomor = 2;
echo match ($nomor) {
    1 => "Es teh",
    2 => "Es jeruk",
    default => "Air putih",
};
?>
```

Output:

```
Es jeruk
```

### code snipet 2

Hari libur atau kuliah.

```php
<?php
$hari = "Minggu";
echo match ($hari) {
    "Sabtu", "Minggu" => "Libur",
    default => "Kuliah",
};
?>
```

Output:

```
Libur
```

### code snipet 3

Menentukan huruf nilai.

```php
<?php
$nilai = 82;
echo match (true) {
    $nilai >= 85 => "A",
    $nilai >= 70 => "B",
    default => "C",
};
?>
```

Output:

```
B
```

### code snipet 4

Perbandingan ketat.

```php
<?php
$input = "1";
echo match ($input) {
    1 => "Angka",
    "1" => "Teks",
};
?>
```

Output:

```
Teks
```

### code snipet 5

Menangani nilai yang tidak dikenal.

```php
<?php
$warna = "biru";
try {
    echo match ($warna) {
        "merah" => "Berhenti",
        "hijau" => "Jalan",
    };
} catch (\UnhandledMatchError $e) {
    echo "Warna tidak dikenal";
}
?>
```

Output:

```
Warna tidak dikenal
```

## Security and Privacy

- Sediakan `default` yang aman, terutama untuk pemeriksaan hak akses.
- Jangan menampilkan pesan error asli kepada pengguna.

## Technical Summary

- Perbandingan memakai `===`.
- Kondisi diperiksa berurutan dan berhenti pada yang pertama cocok.

## Spesifications

| Item | Keterangan |
|---|---|
| Bahasa | PHP |
| Versi minimum | 8.0 |
| Ekstensi file | `.php` |

## Compability

| Teknologi | Dukungan | Keterangan |
|---|---|---|
| PHP 8.0 ke atas | Ya | Mendukung `match` |
| PHP 7 | Tidak | Gunakan `switch` |
| Apache, Nginx | Ya | Tergantung versi PHP |

## Reference

- W3Schools. (n.d.). *PHP match*. Retrieved December 28, 2026, from https://www.w3schools.com/php/php_match.asp
