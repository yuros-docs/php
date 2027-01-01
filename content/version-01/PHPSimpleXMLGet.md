---
date: 2026-12-28T09:00:00+07:00
title: "PHP SimpleXML: Mengambil Nilai Node dan Atribut"
group: "PHP"
sorts: 128
terms: "programming"
owner: "nayla-farah-nursetyowati"
description: "Membaca nilai elemen dan atribut XML dengan SimpleXML di PHP."
---

## General

**SimpleXML** adalah ekstensi PHP untuk membaca XML sebagai objek. Setelah file dimuat dengan `simplexml_load_file()`, nilai elemen (node) dan atribut dapat diambil dengan sintaks yang singkat.

## Attribute

| Sintaks / Fungsi | Kegunaan | Contoh |
| --- | --- | --- |
| `$xml->nama` | Nilai elemen | snipet 1 |
| `$xml->book[0]` | Elemen urutan tertentu | snipet 2 |
| `children()` | Menelusuri elemen anak | snipet 3 |
| `$elemen['atribut']` | Nilai atribut | snipet 4 dan 5 |

## Example

Dijalankan dengan PHP 8.3.6 (CLI). `PHP_EOL` dipakai agar baris baru tampil di terminal. Di browser, gunakan `<br>`.

File `note.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<note>
  <to>Budi</to>
  <from>Sari</from>
  <heading>Pengingat</heading>
  <body>Jangan lupa rapat hari Senin!</body>
</note>
```

File `books.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<bookstore>
  <book category="NOVEL">
    <title lang="id">Senja di Kota</title>
    <author>Rina</author>
    <year>2024</year>
    <price>75000</price>
  </book>
  <book category="WEB">
    <title lang="en">Learning PHP</title>
    <author>John Doe</author>
    <year>2025</year>
    <price>120000</price>
  </book>
</bookstore>
```

### code snippet 1

**Mengambil nilai node**

Nama elemen diakses sebagai properti objek dengan operator `->`.

```php
<?php
$xml = simplexml_load_file("note.xml") or die("Error: Cannot create object");

echo $xml->to, PHP_EOL;
echo $xml->from, PHP_EOL;
echo $xml->heading, PHP_EOL;
echo $xml->body, PHP_EOL;
```

Output:

```text
Budi
Sari
Pengingat
Jangan lupa rapat hari Senin!
```

### code snippet 2

**Mengambil node dari elemen tertentu**

Elemen bernama sama dipilih dengan indeks yang dimulai dari 0.

```php
<?php
$xml = simplexml_load_file("books.xml") or die("Error: Cannot create object");

echo $xml->book[0]->title, PHP_EOL;
echo $xml->book[1]->title, PHP_EOL;
```

Output:

```text
Senja di Kota
Learning PHP
```

### code snippet 3

**Perulangan nilai node**

`foreach` menelusuri setiap elemen anak yang dikembalikan `children()`.

```php
<?php
$xml = simplexml_load_file("books.xml") or die("Error: Cannot create object");

foreach ($xml->children() as $book) {
    echo $book->title, ", ", $book->author, ", ",
         $book->year, ", ", $book->price, PHP_EOL;
}
```

Output:

```text
Senja di Kota, Rina, 2024, 75000
Learning PHP, John Doe, 2025, 120000
```

### code snippet 4

**Mengambil nilai atribut**

Atribut diakses seperti kunci array, misalnya `['category']`.

```php
<?php
$xml = simplexml_load_file("books.xml") or die("Error: Cannot create object");

echo $xml->book[0]['category'], PHP_EOL;
echo $xml->book[1]->title['lang'], PHP_EOL;
```

Output:

```text
NOVEL
en
```

### code snippet 5

**Perulangan nilai atribut**

Menampilkan atribut `lang` dari setiap elemen `<title>`.

```php
<?php
$xml = simplexml_load_file("books.xml") or die("Error: Cannot create object");

foreach ($xml->children() as $book) {
    echo $book->title['lang'], PHP_EOL;
}
```

Output:

```text
id
en
```

## Security and Privacy

- Data XML dari luar tidak boleh dipercaya. Gunakan `htmlspecialchars()` sebelum menampilkannya di halaman HTML untuk mencegah XSS.

```php
<?php
$xml = simplexml_load_string("<pesan>&lt;b&gt;Halo&lt;/b&gt;</pesan>");

echo $xml, PHP_EOL;
echo htmlspecialchars((string) $xml), PHP_EOL;
```

Output:

```text
<b>Halo</b>
&lt;b&gt;Halo&lt;/b&gt;
```

- Jangan memakai flag `LIBXML_NOENT` pada XML yang tidak tepercaya, karena dapat membuka celah XXE.
- Jangan simpan file XML berisi data pribadi di folder yang dapat diakses publik.

## Technical Summary

- Nilai yang diambil berupa objek `SimpleXMLElement`. Gunakan `(string)`, `(int)`, atau `(float)` saat membandingkan atau menghitung.
- `simplexml_load_file()` mengembalikan `false` jika gagal. Pemeriksaan yang paling tepat adalah `=== false`, sebab elemen kosong juga dapat dianggap `false`.
- Gunakan `libxml_use_internal_errors(true)` untuk menangani error parsing sendiri.

## Spesifications

| Item | Keterangan |
| --- | --- |
| Bahasa | PHP |
| Ekstensi | SimpleXML (memakai libxml) |
| Format data | XML 1.0 |

## Compability

| Lingkungan | Dukungan | Catatan |
| --- | --- | --- |
| PHP 8.x | Ya | Diuji pada 8.3.6 |
| PHP 7.x | Ya | Sintaks dasar sama |
| Linux, Windows, macOS | Ya | Perlu ekstensi SimpleXML aktif |
| Debian/Ubuntu | Ya | Paket `php-xml` |

## Reference

- The PHP Group. (n.d.). *SimpleXML*. PHP Manual. Retrieved December 28, 2026, from https://www.php.net/manual/en/book.simplexml.php
- W3Schools. (n.d.). *PHP SimpleXML - Get node/attribute values*. Retrieved December 28, 2026, from https://www.w3schools.com/php/php_xml_simplexml_get.asp
