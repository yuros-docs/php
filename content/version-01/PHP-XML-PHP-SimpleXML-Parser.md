---
date: 2026-12-29T08:38:00+07:00
title: "PHP SimpleXML Parser"
group: "PHP XML"
sorts: 127
terms: "programming"
owner: Safarah Nadia Shifa
description: "A guide to parsing, reading, and handling errors in XML strings and files in PHP using the built-in SimpleXML extension."
---

## General
**SimpleXML** adalah ekstensi bawaan PHP yang mengubah data XML menjadi sebuah objek sehingga mudah dibaca, ditelusuri, dan ditampilkan hanya dengan beberapa baris kode. Cara ini jauh lebih praktis dibandingkan parser berbasis event (seperti Expat) ketika kita hanya perlu mengambil nilai elemen atau atribut dari dokumen XML berukuran kecil hingga menengah.

Dengan SimpleXML, setiap tag anak pada XML otomatis menjadi properti objek yang dapat diakses menggunakan tanda panah (`->`).

## Attribute
- **`simplexml_load_string()`**: Membaca data XML langsung dari teks string PHP.
- **`simplexml_load_file()`**: Membaca data XML dari sebuah file lokal `.xml`.
- **`libxml_use_internal_errors(true)`**: Menangani error sintaks XML dengan rapi tanpa memunculkan peringatan kasar di halaman web.
- **Akses properti**: Menggunakan `$xml->nama_tag` untuk mengambil nilai teks.

## Example

### code snipet 1
Membaca XML dari string menggunakan `simplexml_load_string()`.
```php
<?php
$myXMLData = "<?xml version='1.0' encoding='UTF-8'?>
<note>
  <to>Dina</to>
  <from>Raka</from>
  <heading>Pengingat</heading>
  <body>Jangan lupa rapat besok!</body>
</note>";

$xml = simplexml_load_string($myXMLData) or die("Gagal memuat XML");
print_r($xml);
?>
```

### code snipet 2
Menampilkan isi elemen XML spesifik.
```php
<?php
$xml = simplexml_load_string("<buku><judul>Belajar PHP</judul><tahun>2026</tahun></buku>");
echo "Judul: " . $xml->judul . "<br>";
echo "Tahun: " . $xml->tahun;
?>
```

### code snipet 3
Membaca data XML dari file eksternal dengan `simplexml_load_file()`.
```php
<?php
$xml = simplexml_load_file("note.xml") or die("File tidak dapat dibuka.");
echo $xml->to . "<br>";
echo $xml->body;
?>
```

### code snipet 4
Menangani error parsing XML dengan `libxml_get_errors()`.
```php
<?php
libxml_use_internal_errors(true);
$xml = simplexml_load_string("<note><to>Salah</note>");
if ($xml === false) {
    echo "Gagal memuat XML: ";
    foreach (libxml_get_errors() as $error) {
        echo $error->message;
    }
}
?>
```

### code snipet 5
Mengulang beberapa elemen yang memiliki nama sama menggunakan `foreach`.
```php
<?php
$data = "<daftar><item>Apel</item><item>Jeruk</item></daftar>";
$xml = simplexml_load_string($data);
foreach ($xml->item as $buah) {
    echo $buah . "<br>";
}
?>
```

## Security and Privacy
Saat memproses file XML yang diunggah oleh pengguna, pastikan parser tidak diizinkan memuat entitas eksternal untuk menghindari serangan **XXE (XML External Entity)**. Pada PHP 8.0 ke atas, pemuatan entitas eksternal sudah dinonaktifkan secara bawaan oleh libxml sehingga jauh lebih aman.

## Technical Summary
SimpleXML membutuhkan ekstensi `libxml` yang secara bawaan sudah aktif di hampir seluruh instalasi PHP modern. Apabila dokumen XML memiliki ukuran ratusan megabita, pertimbangkan menggunakan `XMLReader` (berbasis stream) agar penggunaan memori RAM tetap rendah.

## Spesifications
- **Ekstensi**: SimpleXML (memerlukan `libxml`)
- **Fungsi utama**: `simplexml_load_string()`, `simplexml_load_file()`, `simplexml_import_dom()`
- **Versi PHP**: PHP 5 / 7 / 8.x

## Compability

| Lingkungan / Versi | Status Dukungan | Keterangan |
| --- | --- | --- |
| PHP 8.x | Didukung penuh | Aktif bawaan, aman dari XXE default |
| PHP 7.4 | Didukung penuh | Aktif bawaan |
| Windows / Linux / macOS | Didukung penuh | Tersedia di paket standar PHP |

## Reference
- PHP Group. (n.d.). *SimpleXML—XML manipulation*. Retrieved December 28, 2026, from https://www.php.net/manual/en/book.simplexml.php
- W3Schools. (n.d.). *PHP SimpleXML parser*. Retrieved December 28, 2026, from https://www.w3schools.com/php/php_xml_simplexml_read.asp
