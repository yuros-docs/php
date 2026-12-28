---
date: 2026-12-28T00:52:00+07:00
title: "PHP XML Expat Parser"
group: "PHP"
sorts: 129
terms: "programming"
owner: "Awan Oktakirana Sasi"
description: "A complete guide to using the XML Expat Parser in PHP, including how the event-based parser works, main functions, and examples of parsing XML files."
---

## General

**XML Expat Parser** di PHP adalah sebuah *event-based parser* (pengurai berbasis kejadian) yang memandang dokumen XML sebagai serangkaian *event*. Ketika suatu *event* terjadi, parser akan memanggil fungsi tertentu yang telah ditentukan untuk menanganinya.

Expat juga merupakan *non-validating parser*, artinya ia mengabaikan DTD (*Document Type Definition*) yang ditautkan ke dokumen XML. Namun, apabila dokumen XML tersebut tidak tersusun dengan benar (*not well-formed*), proses parsing akan berhenti dengan pesan error. Karena sifatnya yang berbasis *event* dan *non-validating*, XML Expat Parser sangat cepat dan cocok digunakan untuk aplikasi web. Selain itu, Expat sudah menjadi bagian dari inti (*core*) PHP sehingga tidak memerlukan instalasi tambahan.

Sebagai gambaran, potongan XML `<from>Jani</from>` akan dilaporkan oleh Expat sebagai 3 *event*:
- **Start element:** `from`
- **CDATA section:** `Jani`
- **End element:** `from`

## Attribute

Berikut adalah fungsi-fungsi inti (*core functions*) pada PHP XML Expat Parser beserta alur penggunaannya:

1. **Fungsi Inti XML Expat Parser**
   - `xml_parser_create()` — Menginisialisasi XML parser.
   - `xml_set_element_handler()` — Menentukan fungsi yang akan dijalankan ketika tag pembuka dan penutup ditemukan.
   - `xml_set_character_data_handler()` — Menentukan fungsi yang akan dijalankan ketika data karakter (isi teks di dalam elemen) ditemukan.
   - `xml_parse()` — Memulai proses parsing XML.
   - `xml_error_string()` — Mengonversi kode error XML menjadi deskripsi teks yang mudah dibaca.
   - `xml_parser_free()` — Membebaskan memori yang dialokasikan oleh XML parser.

2. **Alur Kerja Menggunakan XML Expat Parser**
   1. Buat fungsi *handler* (`start()`, `stop()`, dan `char()`).
   2. Buka file XML untuk dibaca menggunakan fungsi `fopen()`.
   3. Inisialisasi XML parser dengan `xml_parser_create()`.
   4. Atur *handler* menggunakan `xml_set_element_handler()` dan `xml_set_character_data_handler()`.
   5. Lakukan parsing file XML dengan fungsi `xml_parse()`.
   6. Jika terjadi error, gunakan `xml_error_string()` (bersama `xml_get_error_code()` dan `xml_get_current_line_number()`) untuk menampilkan deskripsi error beserta nomor barisnya.
   7. Bebaskan sumber daya XML parser dengan `xml_parser_free()`.
   8. Tutup file XML dengan `fclose()`.

## Example

Berikut adalah 5 contoh kode PHP yang mendemonstrasikan penggunaan XML Expat Parser beserta output-nya:

### code snipet 1

Mem-parsing file XML `note.xml` menggunakan `fopen()`, `xml_parser_create()`, dan *handler functions*:

```php
<?php
// Definisikan fungsi handler
function start($parser, $element_name, $element_attrs) {
  switch($element_name) {
    case "NOTE":
      echo "-- Note --\n";
      break;
    case "TO":
      echo "To: ";
      break;
    case "FROM":
      echo "From: ";
      break;
    case "HEADING":
      echo "Heading: ";
      break;
    case "BODY":
      echo "Message: ";
      break;
  }
}

function stop($parser, $element_name) {
  echo "\n";
}

function char($parser, $data) {
  echo $data;
}

// Buka file XML untuk dibaca
$stream = fopen("note.xml", "r");

// Inisialisasi XML parser
$parser = xml_parser_create();

// Atur handler
xml_set_element_handler($parser, "start", "stop");
xml_set_character_data_handler($parser, "char");

// Baca data
while ($data = fread($stream, 4096)) {
  xml_parse($parser, $data, feof($stream)) or die (sprintf("XML Error: %s at line %d",
    xml_error_string(xml_get_error_code($parser)),
    xml_get_current_line_number($parser)));
}

// Bebaskan resource XML parser
xml_parser_free($parser);

// Tutup file XML
fclose($stream);
?>
```

**Output:**
```text
-- Note --
To: Tove
From: Jani
Heading: Reminder
Message: Don't forget me this weekend!
```

### code snipet 2

Mem-parsing potongan *string* XML langsung di memori tanpa membuka file:

```php
<?php
$xmlData = "<from>Jani</from>";

function startElem($parser, $name, $attrs) {
  echo "Start element: $name\n";
}

function endElem($parser, $name) {
  echo "End element: $name\n";
}

function charData($parser, $data) {
  echo "CDATA section: $data\n";
}

$parser = xml_parser_create();
xml_set_element_handler($parser, "startElem", "endElem");
xml_set_character_data_handler($parser, "charData");

xml_parse($parser, $xmlData, true);
xml_parser_free($parser);
?>
```

**Output:**
```text
Start element: FROM
CDATA section: Jani
End element: FROM
```

### code snipet 3

Menampilkan atribut dari sebuah elemen XML menggunakan parameter `$element_attrs`:

```php
<?php
$xmlData = '<book id="101" category="programming">Belajar PHP</book>';

function onStart($parser, $name, $attrs) {
  echo "Elemen: $name\n";
  foreach ($attrs as $key => $value) {
    echo "Atribut $key = $value\n";
  }
}

function onEnd($parser, $name) {}
function onChar($parser, $data) {
  echo "Isi: $data\n";
}

$parser = xml_parser_create();
xml_set_element_handler($parser, "onStart", "onEnd");
xml_set_character_data_handler($parser, "onChar");

xml_parse($parser, $xmlData, true);
xml_parser_free($parser);
?>
```

**Output:**
```text
Elemen: BOOK
Atribut ID = 101
Atribut CATEGORY = programming
Isi: Belajar PHP
```

### code snipet 4

Menangani error XML yang tidak valid (*not well-formed*) dengan `xml_error_string()`:

```php
<?php
$badXml = "<note><to>Tove</from></note>";

$parser = xml_parser_create();
if (!xml_parse($parser, $badXml, true)) {
  echo sprintf(
    "XML Error: %s at line %d",
    xml_error_string(xml_get_error_code($parser)),
    xml_get_current_line_number($parser)
  );
}
xml_parser_free($parser);
?>
```

**Output:**
```text
XML Error: Mismatched tag at line 1
```

### code snipet 5

Mengubah *case folding* bawaan Expat agar nama tag tetap huruf kecil sesuai aslinya (`XML_OPTION_CASE_FOLDING`):

```php
<?php
$xmlData = "<pesan><isi>Halo Dunia</isi></pesan>";

function bukaTag($parser, $name, $attrs) {
  echo "Buka: <$name>\n";
}
function tutupTag($parser, $name) {
  echo "Tutup: </$name>\n";
}

$parser = xml_parser_create();
xml_parser_set_option($parser, XML_OPTION_CASE_FOLDING, 0);
xml_set_element_handler($parser, "bukaTag", "tutupTag");

xml_parse($parser, $xmlData, true);
xml_parser_free($parser);
?>
```

**Output:**
```text
Buka: <pesan>
Buka: <isi>
Tutup: </isi>
Tutup: </pesan>
```

## Security and Privacy

Karena XML Expat Parser bersifat *non-validating* dan membaca dokumen sebagai aliran data (*stream*), pastikan setiap data karakter yang diekstrak dari file XML eksternal tetap disanitasi (misalnya menggunakan `htmlspecialchars()`) sebelum ditampilkan kembali ke halaman web HTML guna mencegah kerentanan *Cross-Site Scripting* (XSS). Selain itu, selalu periksa nilai balik `xml_parse()` dan bebaskan memori dengan `xml_parser_free()` serta tutup *file handle* dengan `fclose()` agar tidak terjadi kebocoran memori atau sumber daya.

## Technical Summary

PHP XML Expat Parser bekerja secara *event-based* dan *non-validating*, sehingga tidak memuat keseluruhan struktur dokumen XML sebagai pohon DOM di memori. Hal ini menjadikannya sangat cepat dan hemat memori untuk memproses file XML berukuran besar dalam potongan (*chunks*, misalnya 4096 byte per iterasi `fread()`). Expat sudah terintegrasi langsung di dalam inti PHP tanpa perlu ekstensi tambahan.

## Spesifications

| Fungsi | Kegunaan |
| :--- | :--- |
| `xml_parser_create()` | Menginisialisasi XML parser |
| `xml_set_element_handler()` | Menetapkan fungsi *handler* untuk tag pembuka dan penutup |
| `xml_set_character_data_handler()` | Menetapkan fungsi *handler* untuk data karakter |
| `xml_parse()` | Memulai proses parsing data XML |
| `xml_error_string()` | Mengubah kode error XML menjadi deskripsi teks |
| `xml_parser_free()` | Membebaskan memori yang dialokasikan oleh parser |

## Compability

| Aspek | XML Expat Parser |
| :--- | :--- |
| Ketersediaan di PHP | Bagian dari inti (*core*) PHP; tidak perlu instalasi tambahan |
| Tipe Parser | *Event-based* & *non-validating* |
| Penanganan DTD | Mengabaikan DTD yang ditautkan ke dokumen |
| Validasi *Well-formed* | Menghasilkan pesan error jika XML tidak *well-formed* |
| Cocok untuk | Aplikasi web yang membutuhkan parsing cepat dan hemat memori |

## Reference

- W3Schools. (n.d.). *PHP XML Expat Parser*. Retrieved December 28, 2026, from https://www.w3schools.com/php/php_xml_parser_expat.asp
