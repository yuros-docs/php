---
date: 2026-12-28T09:00:00+07:00
title: "PHP DOM Parser (PHP XML DOM Parser)"
group: "PHP XML"
sorts: 126
terms: "programing"
owner: Leon Razan Armani
description: "Guide to parsing XML documents in PHP using the tree-based DOMDocument parser, looping through child nodes, handling whitespace #text nodes, and 5 verified PHP code examples."
---

## General

**PHP DOM Parser** memungkinkan PHP mengurai (*parse*) dokumen XML melalui kelas inti `DOMDocument`. Karena merupakan *parser* berbasis pohon (*tree-based parser*), seluruh dokumen XML dimuat sekaligus ke dalam memori sebagai struktur pohon (*Document Object Model / DOM*).

Pendekatan berbasis pohon sangat ideal untuk dokumen XML berukuran kecil hingga sedang karena memberikan akses bebas ke seluruh elemen, namun kurang cocok untuk file XML berukuran sangat besar karena memakan memori tinggi. DOM Parser sudah menjadi bagian inti PHP sehingga tidak memerlukan instalasi tambahan.

Pada potongan XML berikut:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<note>
  <to>Tove</to>
```

DOM Parser membacanya sebagai pohon:
- **Elemen akar (*Root element*):** `<note>`
- **Elemen anak (*Child element*):** `<to>`
- **Elemen teks (*Text element*):** `"Tove"`

### Memuat dan Menampilkan XML (Load and Output XML)

```php
<?php
// Menginisialisasi DOM parser
$xmlDoc = new DOMDocument();

// Memuat file XML
$xmlDoc->load("note.xml");

// Menyimpan dan mencetak seluruh dokumen XML sebagai string
print $xmlDoc->saveXML();
?>
```

Pada tampilan browser, hasilnya adalah teks `Tove Jani Reminder Don't forget me this weekend!`, sedangkan pada *View source* tampil seluruh markup XML lengkap.

### Menelusuri Elemen XML dengan Perulangan (Loop through XML)

```php
<?php
$xmlDoc = new DOMDocument();
$xmlDoc->load("note.xml");

$x = $xmlDoc->documentElement;
foreach ($x->childNodes AS $item) {
  print $item->nodeName . " = " . $item->nodeValue . "<br>";
}
?>
```

Keluaran kode di atas juga menyertakan node teks kosong `#text =` di antara setiap tag karena spasi/baris baru (*whitespace*) di dalam file XML diperlakukan oleh DOM Parser sebagai node teks biasa. Gunakan pengecekan `nodeType === XML_ELEMENT_NODE` atau atur `$xmlDoc->preserveWhiteSpace = false;` untuk menghindarinya.

## Attribute

Ringkasan kelas, properti, dan metode penting pada `DOMDocument` / `DOMNode`:

| Properti / Metode | Deskripsi |
| :--- | :--- |
| `new DOMDocument($version, $encoding)` | Menginisialisasi objek parser/dokumen DOM XML |
| `$xmlDoc->load($filename)` | Memuat dokumen XML dari file |
| `$xmlDoc->loadXML($source)` | Memuat dokumen XML dari string |
| `$xmlDoc->saveXML()` | Mengekspor pohon DOM kembali ke string XML |
| `$xmlDoc->documentElement` | Mengakses elemen akar (*root element*) dokumen |
| `$node->childNodes` | Daftar seluruh *child node* (termasuk node teks `#text`) |
| `$node->nodeName` / `$node->nodeValue` / `$node->nodeType` | Nama, isi teks, dan jenis node (`XML_ELEMENT_NODE`) |
| `$xmlDoc->getElementsByTagName($name)` | Mengambil semua elemen dengan nama tag tertentu |
| `$elem->getAttribute($name)` / `setAttribute()` | Membaca atau menetapkan nilai atribut pada elemen |
| `createElement()`, `appendChild()`, `removeChild()` | Membuat, menambah, dan menghapus node di pohon DOM |
| `preserveWhiteSpace` & `formatOutput` | Mengontrol pembuangan *whitespace* kosong dan indentasi rapi output |

## Example

### code snipet 1

**Memuat XML dari String dengan `loadXML()` dan Mencetak Ulang via `saveXML()`**

```php
<?php
$xmlString = '<?xml version="1.0" encoding="UTF-8"?>
<pesan>
  <kepada>Leon</kepada>
  <dari>Dosen</dari>
  <isi>Tugas selesai tepat waktu!</isi>
</pesan>';

$xmlDoc = new DOMDocument();
$xmlDoc->loadXML($xmlString);

echo "Elemen akar: " . $xmlDoc->documentElement->nodeName . "\n";
echo $xmlDoc->saveXML();
?>
```

Output:
```text
Elemen akar: pesan
<?xml version="1.0" encoding="UTF-8"?>
<pesan>
  <kepada>Leon</kepada>
  <dari>Dosen</dari>
  <isi>Tugas selesai tepat waktu!</isi>
</pesan>
```

### code snipet 2

**Menelusuri `childNodes` Tanpa Node Teks Kosong (`#text`)**

```php
<?php
$xmlString = '<?xml version="1.0" encoding="UTF-8"?>
<mahasiswa>
  <nim>240128</nim>
  <nama>Leon Razan Armani</nama>
  <kelas>A</kelas>
</mahasiswa>';

$xmlDoc = new DOMDocument();
$xmlDoc->loadXML($xmlString);

$root = $xmlDoc->documentElement;
foreach ($root->childNodes as $node) {
  if ($node->nodeType === XML_ELEMENT_NODE) {
    echo $node->nodeName . " = " . $node->nodeValue . "\n";
  }
}
?>
```

Output:
```text
nim = 240128
nama = Leon Razan Armani
kelas = A
```

### code snipet 3

**Membaca Elemen Spesifik dan Atribut dengan `getElementsByTagName()` & `getAttribute()`**

```php
<?php
$xmlString = '<?xml version="1.0" encoding="UTF-8"?>
<perpustakaan>
  <buku id="B01" kategori="Web">
    <judul>Dasar PHP</judul>
    <penulis>Andi Pratama</penulis>
  </buku>
  <buku id="B02" kategori="Sistem">
    <judul>Pemrograman Rust</judul>
    <penulis>Sinta Dewi</penulis>
  </buku>
</perpustakaan>';

$xmlDoc = new DOMDocument();
$xmlDoc->loadXML($xmlString);

$daftarBuku = $xmlDoc->getElementsByTagName("buku");
foreach ($daftarBuku as $buku) {
  $id = $buku->getAttribute("id");
  $kategori = $buku->getAttribute("kategori");
  $judul = $buku->getElementsByTagName("judul")->item(0)->nodeValue;
  $penulis = $buku->getElementsByTagName("penulis")->item(0)->nodeValue;
  echo "[$id | $kategori] $judul oleh $penulis\n";
}
?>
```

Output:
```text
[B01 | Web] Dasar PHP oleh Andi Pratama
[B02 | Sistem] Pemrograman Rust oleh Sinta Dewi
```

### code snipet 4

**Membuat Dokumen XML Baru dari Nol dengan `DOMDocument`**

```php
<?php
$xmlDoc = new DOMDocument("1.0", "UTF-8");
$xmlDoc->formatOutput = true;

$root = $xmlDoc->createElement("tugas");
$root->setAttribute("kelas", "A");
$xmlDoc->appendChild($root);

$mahasiswa = $xmlDoc->createElement("mahasiswa", "Leon Razan Armani");
$jumlah = $xmlDoc->createElement("total_halaman", "18");

$root->appendChild($mahasiswa);
$root->appendChild($jumlah);

echo $xmlDoc->saveXML();
?>
```

Output:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<tugas kelas="A">
  <mahasiswa>Leon Razan Armani</mahasiswa>
  <total_halaman>18</total_halaman>
</tugas>
```

### code snipet 5

**Mengubah Nilai Elemen dan Menghapus Node dari Pohon DOM**

```php
<?php
$xmlString = '<?xml version="1.0" encoding="UTF-8"?>
<produk>
  <nama>Mouse Wireless</nama>
  <harga>150000</harga>
  <diskon>10%</diskon>
</produk>';

$xmlDoc = new DOMDocument();
$xmlDoc->preserveWhiteSpace = false;
$xmlDoc->formatOutput = true;
$xmlDoc->loadXML($xmlString);

// Mengubah nilai elemen <harga>
$harga = $xmlDoc->getElementsByTagName("harga")->item(0);
$harga->nodeValue = "135000";

// Menghapus elemen <diskon>
$diskon = $xmlDoc->getElementsByTagName("diskon")->item(0);
$diskon->parentNode->removeChild($diskon);

echo $xmlDoc->saveXML();
?>
```

Output:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<produk>
  <nama>Mouse Wireless</nama>
  <harga>135000</harga>
</produk>
```

## Security and Privacy

- **Cegah serangan XXE (*XML External Entity*):** Jangan aktifkan flag `LIBXML_NOENT` atau `LIBXML_DTDLOAD` saat memuat XML dari sumber tak tepercaya. Pada PHP 8+, pemuatan entitas eksternal nonaktif secara bawaan, namun tetap gunakan opsi `LIBXML_NONET` untuk memblokir akses jaringan saat *parsing*.
- **Cegah DoS memori (*Billion Laughs* & file XML besar):** Karena DOM memuat seluruh pohon ke memori, batasi ukuran file masukan sebelum memanggil `load()` / `loadXML()`, atau beralihlah ke `XMLReader` (*streaming parser*) untuk XML berukuran besar.

## Technical Summary

Ekstensi DOM PHP membungkus pustaka C `libxml2` untuk menyediakan manipulasi pohon XML lengkap (baca, cari, tambah, ubah, hapus, dan validasi XSD/DTD). Karena bersifat *tree-based*, operasi navigasi acak sangat fleksibel, tetapi konsumsi memorinya sebanding dengan ukuran dokumen XML.

## Spesifications

- **Standar:** W3C Document Object Model (DOM) Level 2/3 Core & W3C XML 1.0 (Fifth Edition).
- **Implementasi PHP:** Ekstensi `dom` berbasis pustaka `libxml2`.

## Compability

| Versi PHP / Teknologi | Dukungan `DOMDocument` | Keterangan |
| :--- | :--- | :--- |
| PHP 5.x / 7.x | Penuh | Membutuhkan ekstensi `libxml` & `dom` aktif |
| PHP 8.0 – 8.3 | Penuh | Terverifikasi pada PHP 8.3.6 CLI; proteksi XXE aktif secara bawaan |
| PHP 8.4+ | Penuh + kelas baru `Dom\XMLDocument` | Mendukung `DOMDocument` klasik sekaligus API DOM modern patuh spesifikasi WHATWG |

## Reference

- W3Schools. (n.d.). *PHP XML DOM Parser*. W3Schools Online Web Tutorials. https://www.w3schools.com/php/php_xml_dom.asp
