---
date: 2026-12-28T21:03:00+07:00
title: "PHP Namespaces"
group: "PHP"
sorts: 106
terms: "programing"
owner: Aisha Kamila
description: "Comprehensive documentation on the $_SERVER superglobal variable in PHP, which stores web server information such as headers, paths, and script locations.
---

## General
**PHP Namespaces** digunakan untuk mencegah konflik penamaan (*naming conflicts*) antara *classes*, *interfaces*, *functions*, dan *constants*. Namespaces mengelompokkan kode yang saling berkaitan di bawah satu nama tertentu agar tidak terjadi benturan nama ketika ukuran proyek semakin besar atau ketika menggunakan kode dari berbagai sumber pustaka (*libraries*)[cite: 24].

Alasan utama menggunakan Namespaces:
- Menghindari konflik nama, terutama pada proyek berskala besar.
- Mengorganisasi kode ke dalam kelompok logis.
- Memisahkan kode buatan sendiri dari kode di dalam pustaka pihak ketiga.
- Memungkinkan nama kelas yang sama digunakan lebih dari sekali tanpa bentrok (contohnya kelas `Table` untuk tabel HTML dan kelas `Table` untuk furnitur)[cite: 24].

## Attribute
Berikut adalah aturan dan sintaks utama pada PHP Namespaces:
- **Kata Kunci `namespace`**: Digunakan di bagian paling awal file PHP untuk mendeklarasikan *namespace*. Hanya pernyataan `declare()` (seperti `declare(strict_types=1);`) yang boleh berada sebelum deklarasi `namespace`.
- **Nested Namespaces**: Mendukung penulisan *namespace* bersarang untuk pengorganisasian yang lebih dalam menggunakan tanda *backslash* (`\`), misalnya `namespace Code\Page;`.
- **Pengaksesan Kelas**:
  - Di dalam *namespace* yang sama, kelas dapat langsung diinstansiasi tanpa awalan (*qualifier*).
  - Dari luar *namespace*, akses kelas wajib menyertakan nama *namespace*-nya (contoh: `new Page\Table();` atau dengan *root backslash* `new \Page\Table();`).
- **Namespace & Class Alias (`use ... as`)**: Kata kunci `use` digunakan untuk memberikan alias singkat pada *namespace* atau kelas agar lebih mudah ditulis[cite: 24].

## Example

### code snipet 1
**Mendeklarasikan Namespace dan Kelas di Dalamnya**
```php
<?php
namespace AppUI;

class Card {
  public $title = "";
  public $items = 0;

  public function render() {
    echo "<p>Kartu '$this->title' memiliki $this->items item.</p>";
  }
}

$card = new \AppUI\Card();
$card->title = "Produk Unggulan";
$card->items = 4;
$card->render();
?>
```

### code snipet 2
**Nested Namespaces untuk Struktur Modul yang Lebih Rapi**
```php
<?php
namespace Inventory\Furniture;

class Table {
  public $material = "Kayu Jati";
  public function describe() {
    echo "Meja furnitur berbahan $this->material.";
  }
}

$desk = new Table();
$desk->describe();
?>
```

### code snipet 3
**Mengakses Kelas dari Luar Namespace dengan *Qualifier***
```php
<?php
$htmlTable = new Page\Table();
$htmlRow = new Page\Row();

$htmlTable->title = "Daftar Harga";
$htmlTable->rows = 10;
$htmlTable->info();
?>
```

### code snipet 4
**Memberikan Alias pada Namespace dengan `use ... as`**
```php
<?php
use App\Components\Page as UI;

$table = new UI\Table();
$table->title = "Laporan Bulanan";
$table->rows = 12;
$table->info();
?>
```

### code snipet 5
**Memberikan Alias Langsung pada Kelas**
```php
<?php
use App\Components\Page\Table as DataTable;

$report = new DataTable();
$report->title = "Rekap Data";
$report->rows = 8;
$report->info();
?>
```

## Security and Privacy
- **Isolasi Ruang Lingkup Kode**: Dengan memisahkan kode aplikasi dan pustaka eksternal ke dalam *namespace* yang berbeda, risiko penimpaan fungsi, kelas, atau konstanta secara tidak sengaja (*symbol collision*) dapat dihindari[cite: 24].
- **Pencegahan Error Deklarasi**: Pastikan tidak ada output (seperti `echo` atau spasi/HTML) sebelum pernyataan `namespace`, karena hal tersebut akan memicu kesalahan sintaks (*fatal error*) pada PHP[cite: 24].
- **Privasi Data**: Namespaces adalah fitur pengorganisasian kode pada sisi server (*server-side*) yang tidak mengekspos struktur data internal ke pengguna akhir.

## Technical Summary
Secara teknis, `namespace` harus menjadi pernyataan pertama di dalam file PHP (setelah tag pembuka `<?php`), dengan satu-satunya pengecualian adalah pernyataan `declare()` seperti `declare(strict_types=1);`[cite: 24]. Seluruh *classes*, *interfaces*, *functions*, dan *constants* yang dideklarasikan setelahnya otomatis berada di dalam cakupan *namespace* tersebut[cite: 24]. Saat menginstansiasi kelas yang berbeda *namespace*, PHP menggunakan pemisah *backslash* (`\`) dan mendukung penggunaan `use` untuk *aliasing* baik pada level *namespace* maupun langsung pada level kelas[cite: 24].

## Spesifications
- **Bahasa Pemrograman**: PHP (Server-side Scripting)
- **Kata Kunci Utama**: `namespace`, `use`, `as`, `declare()`
- **Karakter Pemisah**: *Backslash* (`\`)
- **Elemen yang Didukung**: `classes`, `interfaces`, `functions`, `constants`
- **Aturan Penempatan**: Wajib berada di awal file PHP sebelum kode lainnya (kecuali `declare()`)[cite: 24]

## Compability

| Teknologi / Lingkungan | Tingkat Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **PHP 5.3 ke Atas (Termasuk PHP 7.x & 8.x)** | Penuh (100%) | Mendukung deklarasi `namespace`, *nested namespaces*, dan `use ... as` *aliasing*. |
| **Composer / PSR-4 Autoloading** | Penuh (100%) | Standar modern PHP memetakan struktur *namespace* langsung ke struktur folder file. |
| **Framework PHP (Laravel, Symfony, dll.)** | Penuh (100%) | Menggunakan *namespaces* secara ekstensif untuk memisahkan *Controller*, *Model*, dan *Library*. |
| **PHP Versi Lama (< 5.3)** | Tidak Kompatibel | Belum mendukung fitur `namespace`. |

## Reference
- PHP Group. (n.d.). *Namespaces - Manual*. PHP Documentation. https://www.php.net/manual/en/language.namespaces.php
- W3Schools. (n.d.). *PHP Namespaces*. W3Schools Online Web Tutorials. https://www.w3schools.com/php/php_namespaces.asp
