---
date: 2026-12-29T02:55:00+07:00
title: "PHP AJAX Live Search"
group: "PHP"
sorts: 133
terms: "programing"
owner: Pajrian Dzaky Ramadhan
description: "Building a live search feature using AJAX (XMLHttpRequest) on the client side and PHP reading an XML file on the server side."
---

## General
AJAX *Live Search* menampilkan hasil pencarian secara langsung saat pengguna masih mengetik di kotak pencarian, tanpa perlu memuat ulang seluruh halaman.

Alur kerjanya:
1. Di sisi HTML, input pencarian memicu fungsi JavaScript setiap ada tombol dilepas (`onkeyup`).
2. Fungsi `showResult(str)` di JavaScript mengirim permintaan `GET` menggunakan `XMLHttpRequest` ke file PHP (`livesearch.php?q=...`).
3. Jika input kosong, hasil dikosongkan dan border disembunyikan.
4. Di sisi server, PHP membaca file XML (`links.xml`), mencocokkan teks yang diketik dengan judul tautan menggunakan `stristr()`, lalu mengirimkan kembali tautan yang cocok atau pesan `"no suggestion"`.
5. JavaScript menampilkan respons server tersebut ke elemen `<div id="livesearch">`.

## Attributes
| Komponen | Peran |
|---|---|
| `onkeyup` | Memicu pencarian setiap karakter diketik |
| `XMLHttpRequest` | Mengirim permintaan HTTP asinkron ke server |
| `DOMDocument` | Membaca struktur file XML di PHP |
| `stristr()` | Pencarian substring tanpa membedakan huruf besar/kecil |

## Example
**1. Input HTML**
```html
<form>
  <input type="text" size="30" onkeyup="showResult(this.value)">
  <div id="livesearch"></div>
</form>
```
**2. Menangani input kosong di JavaScript**
```javascript
function showResult(str) {
  if (str.length == 0) {
    document.getElementById("livesearch").innerHTML = "";
    document.getElementById("livesearch").style.border = "0px";
    return;
  }
}
```
**3. Mengirim request AJAX**
```javascript
var xmlhttp = new XMLHttpRequest();
xmlhttp.onreadystatechange = function() {
  if (this.readyState == 4 && this.status == 200) {
    document.getElementById("livesearch").innerHTML = this.responseText;
    document.getElementById("livesearch").style.border = "1px solid #A5ACB2";
  }
};
xmlhttp.open("GET", "livesearch.php?q=" + str, true);
xmlhttp.send();
```
**4. Membaca XML dan parameter query di PHP**
```php
<?php
$xmlDoc = new DOMDocument();
$xmlDoc->load("links.xml");
$x = $xmlDoc->getElementsByTagName('link');
$q = $_GET["q"];
?>
```
**5. Mencocokkan judul dan mengirim respons**
```php
<?php
if (stristr($y->item(0)->childNodes->item(0)->nodeValue, $q)) {
  $hint = "<a href='" . $z->item(0)->childNodes->item(0)->nodeValue . "' target='_blank'>" .
          $y->item(0)->childNodes->item(0)->nodeValue . "</a>";
}
echo $hint == "" ? "no suggestion" : $hint;
?>
```

## Security dan Privacy
Input `$_GET["q"]` dari pengguna dan output yang dimasukkan ke `innerHTML` berisiko memicu XSS jika tidak di-*escape*. Gunakan `encodeURIComponent(str)` di JavaScript, validasi/sanitasi input di PHP, dan `htmlspecialchars()` sebelum mencetak ke HTML. Untuk aplikasi modern, pertimbangkan juga *debouncing* agar server tidak kebanjiran request.

## Technical Summary
Fitur pencarian *real-time* yang memadukan `XMLHttpRequest` di front-end dengan skrip PHP pencari data XML di back-end.

## Specification
Membutuhkan ekstensi PHP DOM (`DOMDocument`) dan browser yang mendukung `XMLHttpRequest`.

## Compatibility
Didukung semua browser modern dan server web yang menjalankan PHP.

## Referensi
W3Schools, *PHP AJAX Live Search*: https://www.w3schools.com/php/php_ajax_livesearch.asp