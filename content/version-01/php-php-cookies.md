---
date: 2026-12-26T04:33:00+07:00
title: "PHP Cookies"
group: "php"
sorts: 80
terms: "programming"
owner: Noya Shafana Meshia Ave
description: "Documentation on cookie management using PHP, covering creation, reading, deletion, visit counters, and cookie security settings."
---

## General

Penerapan cookie dalam PHP untuk menyimpan informasi kecil pada browser pengguna. Pengelolaan cookie dilakukan menggunakan fungsi `setcookie()` untuk membuat atau memperbarui cookie dan variabel superglobal `$_COOKIE` untuk membaca nilai cookie. Materi ini mencakup pembuatan, pembacaan, penghapusan, penghitung kunjungan, serta pengaturan keamanan cookie.

## Attribute

- `setcookie()`: Membuat atau memperbarui cookie pada browser pengguna.
- `$_COOKIE`: Mengakses nilai cookie yang dikirim oleh browser.
- `isset()`: Memeriksa apakah suatu variabel atau elemen tersedia.
- `htmlspecialchars()`: Mengubah karakter khusus HTML agar aman ketika ditampilkan.
- `time()`: Mengambil waktu saat ini dalam bentuk timestamp Unix.
- `expires`: Menentukan waktu kedaluwarsa cookie.
- `path`: Menentukan lokasi atau jalur halaman yang dapat mengakses cookie.
- `httponly`: Membatasi akses cookie melalui JavaScript.
- `samesite`: Mengatur pengiriman cookie pada konteks lintas situs.
- `secure`: Membatasi pengiriman cookie agar hanya melalui koneksi HTTPS.

## Example

Latihan 1–5 pada bagian PHP Cookies.

### Code Snippet 1 — Membuat Cookie

```php
<?php
$nama = "Noya";

setcookie("pengguna", $nama, time() + 3600, "/");

echo "Cookie berhasil dibuat.";
?>
```

**Output:**

```text
Cookie berhasil dibuat.
```

Cookie bernama `pengguna` dibuat dengan nilai `Noya` dan masa berlaku selama 1 jam. Cookie dikirim melalui header HTTP dan baru dapat dibaca melalui `$_COOKIE` pada permintaan halaman berikutnya.

### Code Snippet 2 — Membaca Cookie

```php
<?php
if (isset($_COOKIE["pengguna"])) {
    echo "Halo, " . htmlspecialchars($_COOKIE["pengguna"]);
} else {
    echo "Cookie belum tersedia.";
}
?>
```

**Output:**

```text
Halo, Noya
```

Output tersebut muncul apabila cookie `pengguna` sudah tersedia dan dikirim oleh browser. Jika cookie belum dibuat atau belum dikirim, program menampilkan pesan bahwa cookie belum tersedia.

### Code Snippet 3 — Menghapus Cookie

```php
<?php
setcookie("pengguna", "", time() - 3600, "/");

echo "Cookie berhasil dihapus.";
?>
```

**Output:**

```text
Cookie berhasil dihapus.
```

Cookie dihapus dengan mengatur waktu kedaluwarsa ke masa lalu. Parameter path harus sesuai dengan path ketika cookie dibuat agar browser dapat menghapus cookie yang dimaksud.

### Code Snippet 4 — Penghitung Kunjungan

```php
<?php
$jumlah = isset($_COOKIE["kunjungan"])
    ? (int) $_COOKIE["kunjungan"] + 1
    : 1;

setcookie("kunjungan", (string) $jumlah, time() + 86400, "/");

echo "Kunjungan ke-" . $jumlah;
?>
```

**Output:**

```text
Kunjungan ke-1
```

Pada kunjungan pertama, penghitung dimulai dari angka 1. Setiap permintaan halaman berikutnya akan menambah nilai penghitung selama cookie masih tersedia dan belum kedaluwarsa.

### Code Snippet 5 — Cookie dengan Pengaturan Keamanan

```php
<?php
setcookie("tema", "gelap", [
    "expires" => time() + 86400,
    "path" => "/",
    "secure" => true,
    "httponly" => true,
    "samesite" => "Lax"
]);

echo "Cookie tema berhasil dibuat.";
?>
```

**Output:**

```text
Cookie tema berhasil dibuat.
```

Cookie `tema` dibuat dengan nilai `gelap` dan masa berlaku 24 jam. Pengaturan `secure`, `httponly`, dan `samesite` digunakan untuk meningkatkan keamanan cookie. Atribut `secure` mengharuskan cookie dikirim melalui koneksi HTTPS.

## Security and Privacy

- Gunakan `htmlspecialchars()` ketika menampilkan nilai cookie agar karakter khusus HTML tidak ditafsirkan sebagai markup atau skrip.
- Aktifkan `httponly` untuk membatasi akses cookie melalui JavaScript.
- Gunakan `secure` agar cookie hanya dikirim melalui koneksi HTTPS.
- Gunakan `samesite` untuk mengatur pengiriman cookie dalam konteks lintas situs dan membantu mengurangi risiko CSRF.
- Jangan menyimpan kata sandi, informasi autentikasi sensitif, atau data pribadi penting secara langsung di dalam cookie.
- Atur masa berlaku cookie sesuai kebutuhan dan hapus cookie yang sudah tidak digunakan.
- Fungsi `setcookie()` harus dipanggil sebelum menghasilkan output yang dikirim ke browser karena cookie dikirim melalui header HTTP.

## Technical Summary

- Cookie digunakan untuk menyimpan informasi kecil pada browser pengguna.
- Fungsi `setcookie()` digunakan untuk membuat atau memperbarui cookie.
- Variabel `$_COOKIE` digunakan untuk membaca cookie yang dikirim oleh browser.
- Cookie yang baru dibuat atau diperbarui umumnya baru tersedia melalui `$_COOKIE` pada permintaan HTTP berikutnya.
- Fungsi `isset()` digunakan untuk memeriksa keberadaan cookie.
- Fungsi `htmlspecialchars()` membantu mengamankan tampilan nilai cookie.
- Penghapusan cookie dilakukan dengan mengatur waktu kedaluwarsa ke masa lalu.
- Cookie dapat digunakan untuk menyimpan preferensi pengguna dan menghitung kunjungan.
- Opsi `httponly`, `secure`, dan `samesite` membantu meningkatkan keamanan cookie.

## Specifications

- Bahasa pemrograman: PHP.
- Fungsi utama: `setcookie()`.
- Variabel superglobal: `$_COOKIE`.
- Penyimpanan: Browser pengguna.
- Masa berlaku: Dapat diatur menggunakan timestamp Unix.
- Pengaturan keamanan: `secure`, `httponly`, dan `samesite`.
- Versi PHP: Format opsi array pada `setcookie()` tersedia mulai PHP 7.3.

## Compatibility

| Teknologi/Versi | Status | Catatan |
|---|---|---|
| PHP 7.3 | Kompatibel | Mendukung format opsi array `setcookie()`. |
| PHP 8.x | Kompatibel | Mendukung fungsi dan opsi cookie yang digunakan. |
| Apache | Kompatibel | Dapat menjalankan skrip PHP dengan konfigurasi yang sesuai. |
| Nginx | Kompatibel | Dapat menjalankan PHP melalui PHP-FPM. |
| Browser modern | Kompatibel | Mendukung penyimpanan dan pengiriman cookie HTTP. |

**Catatan:** Cookie membutuhkan browser yang menerima cookie dan server yang menjalankan PHP. Penggunaan opsi `secure` pada latihan kelima memerlukan koneksi HTTPS agar cookie dapat dikirim oleh browser.

## Reference

- The PHP Group. (n.d.). *setcookie*. PHP Manual. https://www.php.net/manual/en/function.setcookie.php

- W3Schools. (n.d.). *PHP cookies*. https://www.w3schools.com/php/php_cookies.asp
