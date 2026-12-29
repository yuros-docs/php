---
date: 2026-12-27T01:47:00+07:00
title: "PHP include and require Statements"
group: "php"
sorts: 63
terms: "programming"
owner: "Aylaffaiqa"
description: "Terjemahan materi PHP include and require Statements beserta contoh penerapan kode dan output-nya."
---

## General

**PHP include and require Statements** membahas penyisipan isi berkas eksternal (kode PHP, markup HTML, atau variabel) ke dalam skrip yang memanggilnya. Keduanya berfungsi serupa saat berkas tersedia, namun berbeda saat gagal dimuat: `include` memicu *warning* (`E_WARNING`) dan melanjutkan eksekusi, sedangkan `require` memicu *fatal error* (`E_COMPILE_ERROR`) dan menghentikan skrip.

## Attribute

- **Judul Halaman:** PHP include and require Statements
- **Bahasa Pemrograman:** PHP
- **Topik Utama:** `include`, `require`, `require_once`, *scope* variabel, `E_WARNING`, `E_COMPILE_ERROR`
- **Penulis / Penguji:** Aylaffaiqa
- **Tanggal Pembaruan:** 2026-12-27
- **Format Keluaran:** Markdown (`.md`) dengan blok kode dan blok `**Output**`

## Example

### code snipet 1

Menyisipkan komponen *footer* ke halaman utama menggunakan `include`:

```php
<?php
// footer.php
$tahun = 2026;
echo "<p>Copyright &copy; 1999-$tahun Portal Web</p>";
?>
```

```php
<?php
// index.php
echo "<h1>Selamat Datang</h1>\n";
include 'footer.php';
?>
```

**Output**

```text
<h1>Selamat Datang</h1>
<p>Copyright &copy; 1999-2026 Portal Web</p>
```

### code snipet 2

Menyisipkan blok menu navigasi HTML dari berkas terpisah:

```php
<?php
// menu.php
$menu = '<a href="/beranda">Beranda</a> | <a href="/artikel">Artikel</a> | <a href="/kontak">Kontak</a>';
echo '<div class="menu">' . $menu . '</div>';
?>
```

```php
<?php
// index.php
include 'menu.php';
?>
```

**Output**

```text
<div class="menu"><a href="/beranda">Beranda</a> | <a href="/artikel">Artikel</a> | <a href="/kontak">Kontak</a></div>
```

### code snipet 3

Memanfaatkan variabel yang didefinisikan pada berkas yang di-*include*:

```php
<?php
// vars.php
$warna = 'biru';
$kendaraan = 'Sedan';
?>
```

```php
<?php
// halaman.php
include 'vars.php';
echo "Saya memiliki $kendaraan warna $warna.";
?>
```

**Output**

```text
Saya memiliki Sedan warna biru.
```

### code snipet 4

Memastikan skrip tetap berjalan saat berkas opsional pada `include` tidak ditemukan:

```php
<?php
echo "Mulai halaman\n";
@include 'file_tidak_ada.php';
echo "Eksekusi tetap berlanjut";
?>
```

**Output**

```text
Mulai halaman
Eksekusi tetap berlanjut
```

### code snipet 5

Memuat berkas konfigurasi wajib satu kali dengan `require_once`:

```php
<?php
// config.php
$dbName = 'arsip_kampus';
?>
```

```php
<?php
// index.php
require_once 'config.php';
echo "Terhubung ke database: $dbName";
?>
```

**Output**

```text
Terhubung ke database: arsip_kampus
```

## Security and Privacy

Jangan pernah meneruskan input pengguna secara langsung ke `include` atau `require` karena dapat membuka celah *Local/Remote File Inclusion (LFI/RFI)*. Gunakan *allowlist* statis, batasi `include_path`, dan hindari operator penekan error (`@`) pada berkas konfigurasi atau autentikasi agar kegagalan sistem tidak tersembunyi.

## Technical Summary

Saat `include` atau `require` dieksekusi, *parser* PHP keluar dari mode PHP ke mode HTML di awal berkas target dan kembali ke mode PHP di akhir berkas, sehingga kode PHP di dalamnya harus diapit tag `<?php ?>`. Berkas yang disisipkan mewarisi *scope* variabel pada baris pemanggilnya; jika dipanggil di dalam fungsi, variabelnya berada pada *local scope* fungsi tersebut. Varian `include_once` dan `require_once` mencegah berkas yang sama dimuat lebih dari sekali, sehingga menghindari re-deklarasi fungsi atau kelas.

## Spesifications

* **Pernyataan Dasar:** `include 'filename';`, `require 'filename';`
* **Varian Anti-Duplikasi:** `include_once 'filename';`, `require_once 'filename';`
* **Level Error Gagal Muat:** `E_WARNING` (`include`) vs `E_COMPILE_ERROR` (`require`)

## Compability

| Teknologi / Target | Tingkat Kompatibilitas | Catatan |
| --- | --- | --- |
| PHP 7.x / 8.x (CLI, FPM, Web Server) | Penuh | Konstruksi inti bahasa sejak PHP 4+ |
| Resolusi Jalur Relatif | Parsial–Tinggi | Bergantung pada *working directory* dan `include_path`; gunakan `__DIR__` untuk keandalan |
| Aplikasi *Autoloaded* (PSR-4 / Composer) | Tinggi | Lebih disarankan untuk memuat kelas dibanding daftar `require` manual |

## Reference

* The PHP Group. (2025). *include*. PHP Manual. https://www.php.net/manual/en/function.include.php
* The PHP Group. (2025). *require*. PHP Manual. https://www.php.net/manual/en/function.require.php
* W3Schools. (2025). *PHP include and require*. W3Schools Online Web Tutorials. https://www.w3schools.com/php/php_includes.asp
