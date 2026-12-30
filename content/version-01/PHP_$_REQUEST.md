---
date: 2026-12-24T12:30:00+07:00
title: "PHP $_REQUEST Superglobal"
group: "PHP Superglobals"
sorts: 63
terms: "programing"
owner: azmia-el-Fakhira-averus
description: "Explanation of the PHP $_REQUEST superglobal across GET, POST, and COOKIE sources, input sanitization, and security notes based on W3Schools."
---

## General
`$_REQUEST` adalah variabel superglobal PHP yang dapat diakses dari semua *scope* dan menampung data dari formulir yang dikirim, *query string* URL, serta *cookie* secara praktis menggabungkan isi dari `$_GET`, `$_POST`, dan `$_COOKIE`. Data diakses menggunakan kunci sesuai atribut `name` pada input form, parameter URL, atau nama cookie, baik untuk *POST request* maupun *GET request*.

## Attribute
| Atribut / Variabel | Deskripsi |
| :--- | :--- |
| **`$_REQUEST`** | Array superglobal yang memuat gabungan data dari `$_GET`, `$_POST`, dan `$_COOKIE` |
| **`$_SERVER['REQUEST_METHOD']`** | Mengecek metode HTTP yang sedang dipakai (misalnya `"POST"`) |
| **`$_SERVER['PHP_SELF']`** | Mengarahkan atribut `action` form ke berkas PHP itu sendiri |
| **`htmlspecialchars()`** | Mengonversi karakter khusus agar aman saat ditampilkan ke HTML |
| **`empty()`** | Memeriksa apakah nilai input kosong setelah diambil |

## Example

### code snipet 1
```php
<?php
if ($_SERVER["REQUEST_METHOD"] === "POST") {
  $kopi = htmlspecialchars($_REQUEST["menu_kopi"] ?? "");
  echo "Pesanan kopi: " . $kopi;
}
?>
```

### code snipet 2
```php
<?php
$kategori = htmlspecialchars($_REQUEST["kategori"] ?? "semua");
$halaman = htmlspecialchars($_REQUEST["hal"] ?? "1");
echo "Kategori: {$kategori}, Halaman: {$halaman}";
?>
```

### code snipet 3
```php
<form method="post" action="proses_pesanan.php">
  <label for="catatan">Catatan barista:</label>
  <input type="text" id="catatan" name="catatan">
  <button type="submit">Kirim</button>
</form>
```

### code snipet 4
```php
<?php
$rawEmail = $_REQUEST["email"] ?? "";
$emailAman = filter_var($rawEmail, FILTER_SANITIZE_EMAIL);
echo $emailAman !== "" ? $emailAman : "Email belum diisi";
?>
```

### code snipet 5
```php
<a href="detail_produk.php?kode=KOP-01&cabang=tangerang">Lihat Detail Produk</a>
```

## Security and Privacy
- Karena `$_REQUEST` menggabungkan beberapa sumber (`GET`, `POST`, dan `COOKIE`), penggunaan tanpa kehati-hatian dapat memicu celah keamanan, bila memungkinkan, gunakan superglobal yang lebih spesifik (`$_GET`, `$_POST`, atau `$_COOKIE`).
- Selalu lakukan validasi dan sanitasi data sebelum digunakan (misalnya dengan `htmlspecialchars()` atau fungsi filter PHP) untuk mencegah serangan seperti XSS.

## Technical Summary 
- Nilai yang masuk lewat `$_REQUEST` dapat berasal dari *body* form (`method="post"`), *query string* URL (`method="get"` atau tautan `<a href="...">`), maupun *cookie*.
- Pemeriksaan `empty()` membantu mendeteksi input kosong sebelum memproses logika lanjutan.

## Spesifications
- Bahasa: PHP (Superglobal `$_REQUEST`).
- Sumber data tercakup: `$_GET`, `$_POST`, `$_COOKIE`.  

## Compability

| Aspek | Status | Keterangan |
| :--- | :---: | :--- |
| Ketersediaan variabel | Bawaan (Built-in) | Tersedia di lingkungan PHP standar yang mendukung superglobal. |
| Perilaku pemrosesan | Kondisional | Bergantung pada konfigurasi server dan sanitasi input di sisi aplikasi. |

## Reference 
- W3Schools. (n.d.). PHP $_REQUEST superglobal. W3Schools. [https://www.w3schools.com/php/php_superglobals_request.asp]
