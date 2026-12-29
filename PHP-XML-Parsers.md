---
date: 2026-12-29T10:01:00+07:00
title: "PHP XML Parsers"
group: "PHP XML"
sorts: 130
terms: ["programming"]
owner: ["Kayla Muthmainnah"]
description: "Translations and documentation on XML Parser (Tree-based and Event-based) in PHP"
---

## General
Dengan XML parser di PHP, Anda bisa membaca dokumen XML. Sebagian ekstensi juga bisa membuat dan mengubahnya. Ada dua jenis utama:

Tree-Based Parsers: Memuat seluruh dokumen ke memori sebagai struktur pohon (tree). Contohnya SimpleXML dan DOM. Pakai jenis ini untuk dokumen kecil hingga sedang.
Event-Based Parsers: Membaca dokumen sebagai rangkaian peristiwa (event). Saat menemukan tag pembuka, misalnya, parser memanggil fungsi yang Anda daftarkan untuk menanganinya. Contohnya Expat. Jenis ini hemat memori untuk file besar.

## Attribute

| Jenis Parser | Contoh di PHP             | Kelebihan Utama                |
|--------------|---------------------------|--------------------------------|
| Tree-Based   | SimpleXML, DOMDocument	   | Mudah diakses dan dimanipulasi |
| Event-Based  |xml_parser_create() (Expat)| Sangat cepat dan hemat memori  |

## Example

### code snippet 1

Mengurai string XML menggunakan `simplexml_load_string()`:

```php
<?php
$myXMLData = "<note><to>Tove</to><from>Jani</from></note>";
$xml = simplexml_load_string($myXMLData) or die("Error: Tidak dapat membuat objek");
print_r($xml);
?>
```

### code snippet 2

Mengakses nilai elemen XML dari objek SimpleXML:

```php
echo $xml->to . "<br>";
echo $xml->from;
```

### code snippet 3

Memuat file XML eksternal dengan simplexml_load_file():

```php
<?php
$xml = simplexml_load_file("note.xml") or die("Error: File tidak ditemukan");
echo $xml->heading;
?>
```

### code snippet 4

Inisialisasi XML Expat Parser (Event-Based):

```php
<?php
$parser = xml_parser_create();
xml_set_element_handler($parser, "start", "stop");
?>
```

### code snippet 5

Menangani error XML dengan libxml_use_internal_errors(true):

```php
<?php
libxml_use_internal_errors(true);
$xml = simplexml_load_string("<bad><xml>");
if ($xml === false) {
  echo "Gagal memuat XML";
}
?>
```

## Security and Privacy
Saat memproses XML dari pengguna atau sumber luar, pastikan parser tidak memuat entitas eksternal untuk mencegah XXE (XML External Entity). Di PHP 8.0+ dengan libxml 2.9+, pemuatan itu nonaktif secara default, jadi jangan aktifkan lewat flag seperti LIBXML_NOENT atau LIBXML_DTDLOAD.

## Technical Summary
- Pakai SimpleXML untuk parsing sehari-hari yang sederhana.
- Pakai Expat untuk file sangat besar agar hemat memori. Baca file sedikit demi sedikit, jangan sekaligus.

## Specifications
- Bahasa: PHP
- Ekstensi: libxml, SimpleXML, DOM, XML Parser (Expat)

## Compatibility

| Teknologi / Versi PHP | Status Kompatibilitas | Keterangan                    |
|-----------------------|-----------------------|-------------------------------| 
| PHP 5, 7, 8           | Kompatibel penuh      | Tersedia secara bawaan di PHP |

## Reference
W3Schools. (2026). PHP XML Parsers. W3Schools. https://www.w3schools.com/php/php_xml_parsers.asp
