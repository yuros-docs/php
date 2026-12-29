---
date: 2026-12-28T21:28:00+07:00
title: "PHP - AJAX and PHP"
group: "PHP"
sorts: 134
terms: "programing"
owner: Amelia Rizkitha Lathifah
description: "Documentation and paraphrased explanation of combining AJAX with PHP using XMLHttpRequest, onkeyup events, and server-side lookup scripts to create interactive web applications with 5 custom code examples."
---

## General

**AJAX** (*Asynchronous JavaScript and XML*) digunakan bersama **PHP** untuk membangun aplikasi web yang lebih interaktif dan responsif. Dengan kombinasi ini, halaman web dapat berkomunikasi dengan server web di latar belakang (*background*)—misalnya saat pengguna sedang mengetik di dalam kolom input—dan memperbarui sebagian tampilan halaman tanpa harus memuat ulang (*reload*) seluruh halaman.

Alur kerja utamanya terdiri dari dua sisi:
1. **Sisi Klien (HTML & JavaScript):** Menangkap interaksi pengguna (misalnya melalui *event* `onkeyup`), membuat objek `XMLHttpRequest`, lalu mengirimkan permintaan HTTP `GET` ke file PHP di server dengan membawa parameter query (contoh: `?q=nilai`).
2. **Sisi Server (PHP):** Membaca parameter dari URL menggunakan `$_REQUEST` atau `$_GET`, mencocokkannya dengan data yang tersedia (seperti *array* atau basis data), lalu mengirimkan kembali hasil respons teks ke browser.

## Attribute

| Komponen / Sintaks | Deskripsi |
| :--- | :--- |
| `onkeyup` | *Event handler* HTML yang memicu fungsi JavaScript setiap kali tombol keyboard dilepas saat mengetik. |
| `XMLHttpRequest` | Objek JavaScript bawaan untuk bertukar data secara asinkron dengan server web. |
| `onreadystatechange` | Properti yang menjalankan fungsi *callback* setiap kali status permintaan (`readyState`) berubah. |
| `readyState == 4 && status == 200` | Menandakan permintaan telah selesai (`4`) dan respons server berhasil (`200 OK`). |
| `open("GET", url, true)` | Menyiapkan permintaan HTTP `GET` secara asinkron (`true`) menuju URL skrip PHP. |
| `send()` | Mengirimkan permintaan yang telah disiapkan ke server. |
| `responseText` | Menyimpan data teks balasan dari server PHP. |
| `$_REQUEST["q"]` / `$_GET["q"]` | Variabel superglobal PHP untuk mengambil nilai parameter `q` dari URL. |

## Example

Berikut adalah 5 contoh kode orisinal implementasi **AJAX dan PHP** di luar contoh bawaan W3Schools (*gethint.php* / *Anna, Brittany, Cinderella*).

#### code snipet 1 — HTML Input dengan Event `onkeyup` untuk Pencarian Kota
Form sederhana yang memicu fungsi JavaScript setiap kali pengguna mengetik nama kota:
```html
<form>
  <label for="kota">Cari Kota:</label>
  <input type="text" id="kota" onkeyup="cariKota(this.value)" placeholder="Ketik nama kota...">
</form>
<p>Saran Kota: <span id="hasilKota"></span></p>
```

#### code snipet 2 — Fungsi JavaScript `XMLHttpRequest` (`cariKota`)
Mengirim nilai input ke `carikota.php` secara asinkron dan menampilkan responsnya:
```javascript
function cariKota(str) {
  const output = document.getElementById("hasilKota");
  if (str.trim().length === 0) {
    output.innerHTML = "";
    return;
  }

  const xhr = new XMLHttpRequest();
  xhr.onreadystatechange = function() {
    if (this.readyState === 4 && this.status === 200) {
      output.textContent = this.responseText;
    }
  };
  xhr.open("GET", "carikota.php?q=" + encodeURIComponent(str), true);
  xhr.send();
}
```

#### code snipet 3 — Skrip PHP Sisi Server (`carikota.php`)
Mencocokkan kata kunci pencarian dari parameter `q` terhadap daftar kota di Indonesia:
```php
<?php
$daftarKota = ["Jakarta", "Bandung", "Surabaya", "Tangerang", "Yogyakarta", "Semarang", "Medan"];
$q = isset($_GET["q"]) ? trim($_GET["q"]) : "";
$saran = "";

if ($q !== "") {
    $q = strtolower($q);
    $panjang = strlen($q);
    foreach ($daftarKota as $kota) {
        if (stristr($q, substr($kota, 0, $panjang))) {
            $saran .= ($saran === "") ? $kota : ", $kota";
        }
    }
}

echo $saran === "" ? "Tidak ada saran" : $saran;
?>
```

#### code snipet 4 — Alternatif Modern Menggunakan `fetch()` API
Versi ringkas pengganti `XMLHttpRequest` untuk berkomunikasi dengan skrip PHP:
```javascript
async function cekUsername(nama) {
  const info = document.getElementById("statusUser");
  if (!nama) {
    info.textContent = "";
    return;
  }
  const res = await fetch("cekuser.php?u=" + encodeURIComponent(nama));
  info.textContent = await res.text();
}
```

#### code snipet 5 — Skrip PHP Validasi Ketersediaan Username (`cekuser.php`)
Memeriksa apakah *username* yang diketik sudah terdaftar:
```php
<?php
$terdaftar = ["amelia", "budi", "citra", "dina"];
$u = isset($_GET["u"]) ? strtolower(trim($_GET["u"])) : "";

if ($u === "") {
    echo "";
} elseif (in_array($u, $terdaftar, true)) {
    echo "Username sudah digunakan.";
} else {
    echo "Username tersedia!";
}
?>
```

## Security and Privacy

1. **Sanitasi Input & Output:** Pada sisi JavaScript, gunakan `encodeURIComponent()` saat mengirim parameter URL dan gunakan `textContent` alih-alih `innerHTML` saat menampilkan respons teks guna mencegah serangan **Cross-Site Scripting (XSS)**.
2. **Validasi Server:** Pada sisi PHP, selalu periksa keberadaan parameter dengan `isset()` dan bersihkan input sebelum diproses.

## Technical Summary

- AJAX + PHP memungkinkan komunikasi latar belakang antara browser dan server tanpa memuat ulang halaman.
- Gunakan `XMLHttpRequest` (atau `fetch()`) di sisi klien dan superglobal `$_GET` / `$_REQUEST` di sisi server PHP.
- Pastikan respons server ditampilkan dengan aman untuk mencegah XSS.

## Spesifications

- **Bahasa / Standar:** HTML5, JavaScript (ES6+), PHP (PHP 7 / PHP 8+)
- **Konsep:** Asynchronous Request (`XMLHttpRequest`), `onkeyup`, Server-side Lookup

## Compability

| Fitur | Chrome / Edge / Firefox / Safari | Internet Explorer |
| :--- | :--- | :--- |
| `XMLHttpRequest` | Didukung penuh | Didukung (IE 7+) |
| `fetch()` API | Didukung penuh | Tidak Didukung |
| PHP `$_GET` / `$_REQUEST` | Didukung penuh (server-side) | Tidak berlaku |

## Reference

- W3Schools. (n.d.). *PHP - AJAX and PHP*. W3Schools Online Web Tutorials. https://www.w3schools.com/php/php_ajax_php.asp
- MDN Web Docs. (n.d.). *XMLHttpRequest*. Mozilla. https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest
