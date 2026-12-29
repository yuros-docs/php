---
date: 2026-12-29 09:36:00 +0700
title: "PHP AJAX XML"
group: "PHP"
sorts: 136
terms: "programing"
owner: Ayu Kamila
description: "Understanding the use of AJAX to retrieve information from an XML file via JavaScript and PHP."
---

## General
### AJAX and XML
AJAX dapat digunakan untuk melakukan komunikasi interaktif dengan file XML. Melalui AJAX, halaman web dapat mengambil informasi dari file XML berdasarkan pilihan pengguna.
Pada contoh di halaman W3Schools, pengguna dapat memilih CD melalui daftar dropdown. Informasi CD yang dipilih kemudian diambil dari file XML menggunakan AJAX dan ditampilkan pada halaman web.

### The HTML Page
Ketika pengguna memilih CD pada daftar dropdown, fungsi showCD() akan dijalankan. Fungsi tersebut dipicu oleh peristiwa onchange, yaitu ketika pilihan pada dropdown berubah.
Fungsi showCD() melakukan beberapa proses, yaitu memeriksa apakah CD sudah dipilih, membuat objek XMLHttpRequest, menentukan fungsi yang dijalankan ketika respons server tersedia, serta mengirim permintaan ke file pada server.
Permintaan dikirim ke getcd.php menggunakan metode GET. URL tersebut juga menyertakan parameter q yang berisi nilai pilihan CD dari dropdown. 

### The PHP File
File PHP yang dipanggil oleh JavaScript pada contoh tersebut bernama getcd.php. File ini bertugas memuat dokumen XML bernama cd_catalog.xml, mencari data artis yang sesuai dengan pilihan pengguna, kemudian mengembalikan informasi album dalam bentuk HTML.
Ketika menerima permintaan dari JavaScript, PHP mengambil nilai parameter q menggunakan $_GET. Selanjutnya, PHP membuat objek XML DOM menggunakan DOMDocument dan memuat file cd_catalog.xml.
PHP kemudian mencari elemen ARTIST yang sesuai dengan nama artis yang dikirimkan. Setelah menemukan data yang cocok, PHP mengambil informasi album dan mengirimkannya ke bagian txtHint pada halaman web.

### Code Explanation
Secara keseluruhan, proses pada contoh AJAX dan XML berlangsung melalui tiga tahapan:
1. PHP membuat objek XML DOM untuk membaca dokumen XML.
2. PHP mencari elemen ARTIST yang sesuai dengan nama yang dikirimkan JavaScript.
3. PHP menampilkan informasi album dan mengirimkannya ke bagian txtHint pada halaman web.

## Attribute
- onchange: Menjalankan fungsi showCD() ketika pilihan dropdown berubah.
- XMLHttpRequest(): Membuat objek untuk mengirim permintaan ke server.
- onreadystatechange: Menjalankan fungsi ketika kondisi permintaan berubah.
- readyState: Menunjukkan kondisi proses permintaan.
- status: Menunjukkan status respons dari server.
- open(): Menyiapkan permintaan ke alamat server.
- send(): Mengirim permintaan ke server.
- responseText: Mengambil respons dalam bentuk teks.
- innerHTML: Memasukkan hasil respons ke elemen HTML.
- DOMDocument: Membuat objek untuk membaca dokumen XML.
- load(): Memuat dokumen XML.
- getElementsByTagName(): Mencari elemen berdasarkan nama tag.
- $_GET: Mengambil parameter yang dikirim melalui URL.

## Example
###  code snipet 1: Membuat Daftar Pilihan CD
```
<select name="cds" onchange="showCD(this.value)">
  <option value="">Select a CD:</option>
  <option value="Bob Dylan">Bob Dylan</option>
  <option value="Bee Gees">Bee Gees</option>
  <option value="Cat Stevens">Cat Stevens</option>
</select>
```
**Output:** 
```
Select a CD:
[Dropdown pilihan CD]
```
**Penjelasan:** Kode ini membuat daftar pilihan CD. Ketika pengguna memilih salah satu nama artis, fungsi showCD() dijalankan melalui peristiwa onchange.

###  code snipet 2: Memeriksa Pilihan CD
```
if (str == "") {
  document.getElementById("txtHint").innerHTML = "";
  return;
}
```
**Output:** 
```
CD info will be listed here...
```
**Penjelasan:** Kode memeriksa apakah pengguna sudah memilih CD. Jika nilai pilihan kosong, bagian informasi CD dikosongkan dan fungsi dihentikan.

###  code snipet 3: Membuat Objek XMLHttpRequest
```
var xmlhttp = new XMLHttpRequest();
```
**Output:** 
```
XMLHttpRequest object created
```
**Penjelasan:** Kode membuat objek XMLHttpRequest yang digunakan untuk mengirim permintaan dari halaman web ke server.

###  code snipet 4: Mengirim Permintaan ke File PHP
```
xmlhttp.open("GET", "getcd.php?q=" + str, true);
xmlhttp.send();
```
**Output:** 
```
Request sent to getcd.php
```
**Penjelasan:** Kode menyiapkan dan mengirim permintaan menggunakan metode GET ke file getcd.php. Parameter q berisi pilihan CD pengguna.

###  code snipet 5: Membaca Dokumen XML dengan PHP
```
<?php
$q = $_GET["q"];

$xmlDoc = new DOMDocument();
$xmlDoc->load("cd_catalog.xml");

$x = $xmlDoc->getElementsByTagName('ARTIST');
?>
```
**Output:** 
```
Request sent to getcd.phpXML document loaded
ARTIST elements retrieved
```
**Penjelasan:** PHP mengambil nilai pilihan CD melalui $_GET, membuat objek DOMDocument, memuat file cd_catalog.xml, dan mencari elemen yang memiliki tag ARTIST.

## Security and Privacy
Halaman sumber tidak membahas keamanan dan privasi secara khusus. Pembahasannya berfokus pada proses pengambilan informasi dari file XML menggunakan AJAX dan PHP.

## Technical Summary
- AJAX digunakan untuk mengambil informasi dari file XML.
- JavaScript menjalankan fungsi showCD() ketika pilihan CD berubah.
- XMLHttpRequest mengirim permintaan ke file PHP.
- PHP membaca dokumen XML menggunakan DOMDocument.
- Informasi album dikirim kembali dalam bentuk HTML.

## Spesifications
- Teknologi: AJAX.
- Objek: XMLHttpRequest dan DOMDocument.
- File PHP: getcd.php.
- File XML: cd_catalog.xml.
- Metode permintaan: GET.
  
## Compability
- Browser: Mendukung browser modern yang memiliki XMLHttpRequest.
- JavaScript: Mendukung penggunaan AJAX.
- PHP: Memerlukan DOMDocument untuk membaca file XML.
- XML: File XML harus dapat diakses oleh server PHP.

## Reference
- W3Schools. (n.d.). AJAX XML. https://www.w3schools.com/php/php_ajax_xml.asp
