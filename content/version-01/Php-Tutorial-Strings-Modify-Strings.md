---
date: 2026-12-27T09:00:00+07:00
title: "PHP Modify Strings"
group: "PHP"
sorts: 57
terms: "programing"
owner: Ghina Tsawab
description: "A guide to modifying strings in PHP using built-in functions, with five examples and their outputs."
---

## General

PHP punya fungsi bawaan untuk mengubah teks (*string*):

## Attribute

| Fungsi | Kegunaan |
|---|---|
| `strtoupper()` | Mengubah teks menjadi huruf besar semua |
| `strtolower()` | Mengubah teks menjadi huruf kecil semua |
| `str_replace()` | Mengganti bagian teks dengan teks lain |
| `strrev()` | Membalik urutan karakter |
| `trim()` | Menghapus spasi kosong di awal dan akhir teks |
| `explode()` | Memecah teks menjadi array berdasarkan pemisah |

## Example

### code snipet 1: Huruf besar dan kecil
```php
<?php
$buah = "Apel Merah";
echo strtoupper($buah) . "\n";
echo strtolower($buah);
?>
```

Output:

```
APEL MERAH
apel merah
```

### code snipet 2: Mengganti kata
```php
<?php
$kalimat = "Saya suka apel";
echo str_replace("apel", "mangga", $kalimat);
?>
```

Output:

```
Saya suka mangga
```

### code snipet 3: Membalik teks
```php
<?php
$buah = "Jeruk";
echo strrev($buah);
?>
```

Output:

```
kureJ
```

### code snipet 4: Menghapus spasi
```php
<?php
$buah = "   Pisang   ";
echo "[" . trim($buah) . "]";
?>
```

Output:

```
[Pisang]
```

### code snipet 5: Memecah teks
```php
<?php
$daftar = "Apel,Kiwi,Melon";
$buah = explode(",", $daftar);
echo $buah[0] . "\n";
echo $buah[1];
?>
```

Output:

```
Apel
Kiwi
```

## Security and Privacy

Dokumen sumber tidak memuat informasi tentang keamanan dan privasi.

## Technical Summary

- `strtoupper()` dan `strtolower()` mengubah huruf besar dan kecil.
- `str_replace()` mengganti bagian teks, dan `strrev()` membalik urutan karakter.
- `trim()` menghapus spasi di awal dan akhir teks.
- `explode()` memecah teks menjadi array berdasarkan pemisah.

## Spesifications

| Item | Keterangan |
|---|---|
| Bahasa | PHP |
| Tipe data yang diolah | String |
| Jenis fungsi | Fungsi bawaan |

## Compability

Dokumen sumber tidak memuat data versi atau kompatibilitas dengan teknologi lain.

| Teknologi | Keterangan |
|---|---|
| PHP | Menyediakan fungsi bawaan untuk mengubah string |

## Reference

- *PHP: Mengubah string* [Dokumen teks]. (n.d.). PHP_Modify_Strings.txt.

