---
date: 2026-12-27 10:00:00+07:00
title: "PHP Syntax"
group: "PHP"
sorts: 70
terms: "Programing"
owner: "Labib Agus Priambodo"
description: "Guide to basic PHP syntax, server-side execution, embedding PHP in HTML, and case sensitivity rules."
---

## General
Skrip PHP dieksekusi di sisi server, lalu hasil berupa HTML biasa dikirim kembali ke browser. Skrip PHP dapat diletakkan di mana saja di dalam dokumen HTML dan selalu diawali dengan `<?php` serta diakhiri dengan `?>`.

Berkas PHP menggunakan ekstensi `.php` dan umumnya berisi campuran tag HTML dengan kode PHP. Pernyataan `echo` digunakan untuk menampilkan teks ke halaman web, dan setiap pernyataan PHP diakhiri dengan titik koma (`;`).

Kata kunci PHP (`if`, `else`, `echo`, `for`, `print`, dll.), nama kelas, serta fungsi bawaan maupun buatan pengguna bersifat **tidak case-sensitive** (tidak membedakan huruf besar-kecil). Namun, nama variabel (`$nama`) bersifat **case-sensitive**.

## Attribute
Atribut dan elemen dasar dalam sintaks PHP:

- **`<?php ... ?>`**: Tag pembuka dan penutup blok kode PHP.
- **`;` (Semicolon)**: Wajib mengakhiri setiap pernyataan PHP.
- **`echo` / `print`**: Pernyataan untuk mengeluarkan teks ke output.
- **Variabel (`$nama`)**: Diawali tanda dolar `$`, bersifat *case-sensitive*.
- **Ekstensi `.php`**: Ekstensi berkas standar untuk skrip PHP.
- **Komentar**: `//` dan `#` untuk komentar satu baris, `/* ... */` untuk multi-baris.
- **Short Echo Tag (`<?= $var ?>`)**: Singkatan dari `<?php echo $var; ?>` (aktif secara default pada PHP 5.4+).

## Example

###  code snipet 1

```php
<!DOCTYPE html>
<html>
<body>
    <h2>Profil Perusahaan</h2>
    <p>Didirikan pada tahun <?php echo date("Y"); ?>.</p>
</body>
</html>
```

Output (di browser):

```text
Profil Perusahaan
Didirikan pada tahun 2026.
```

###  code snipet 2

```php
<!DOCTYPE html>
<html>
<body>
    <h3>Daftar Menu</h3>
    <?php echo "<p>Nasi Goreng - Rp25.000</p>"; ?>

    <h3>Promo Hari Ini</h3>
    <?php echo "<p>Diskon 10% untuk semua menu!</p>"; ?>
</body>
</html>
```

Output (di browser):

```text
Daftar Menu
Nasi Goreng - Rp25.000

Promo Hari Ini
Diskon 10% untuk semua menu!
```

###  code snipet 3

```php
<?php
$stok = 15;

IF ($stok > 0) {
    EcHo "Barang tersedia sebanyak $stok unit.<br>";
} ELSE {
    PrInT "Barang sedang habis.";
}
?>
```

Output (di browser):

```text
Barang tersedia sebanyak 15 unit.
```

###  code snipet 4

```php
<?php
$hargaSatuan = 12000;
$jumlahBeli = 4;
$totalBayar = $hargaSatuan * $jumlahBeli;

echo "Harga satuan: Rp" . $hargaSatuan . "<br>";
echo "Jumlah beli: " . $jumlahBeli . " pcs<br>";
echo "Total bayar: Rp" . $totalBayar;
?>
```

Output (di browser):

```text
Harga satuan: Rp12000
Jumlah beli: 4 pcs
Total bayar: Rp48000
```

###  code snipet 5

```php
<!DOCTYPE html>
<html>
<body>
    <ul>
    <?php
    FOR ($i = 1; $i <= 3; $i++) {
        ECHO "<li>Antrean nomor $i</li>";
    }
    ?>
    </ul>
</body>
</html>
```

Output (di browser):

```text
• Antrean nomor 1
• Antrean nomor 2
• Antrean nomor 3
```

## Security and Privacy
- **Menyembunyikan Kode Sumber**: Kode PHP dieksekusi di server sehingga tidak terlihat oleh browser, tetapi pastikan server dikonfigurasi dengan benar agar berkas `.php` tidak dikirim sebagai teks mentah jika PHP gagal berjalan.
- **Error Reporting di Produksi**: Matikan `display_errors` pada lingkungan produksi untuk mencegah kebocoran path direktori atau detail konfigurasi server.
- **Tag Pendek (`<?`)**: Hindari *short open tag* `<?` (tanpa `php`) karena bergantung pada konfigurasi `short_open_tag` dan dapat bentrok dengan deklarasi XML.

## Technical Summary
- PHP adalah bahasa *server-side scripting* yang menghasilkan output HTML.
- Pernyataan `echo` dapat menerima lebih dari satu argumen dipisahkan koma; `print` hanya satu dan mengembalikan nilai `1`.
- Variabel dimulai dengan `$` dan bersifat *case-sensitive*, sedangkan nama fungsi dan kata kunci tidak.
- Tag penutup `?>` pada berkas yang murni PHP sebaiknya dihilangkan untuk mencegah *unexpected output* (whitespace setelah tag).
- Tanggal `date("Y")` mengembalikan tahun empat digit berdasarkan zona waktu server.

## Spesifications
- **Bahasa**: PHP (Hypertext Preprocessor) 7.x / 8.x.
- **Ekstensi Berkas**: `.php`.
- **Tag Pembuka**: `<?php` (standar), `<?=` (short echo).
- **Tipe Data Primitif**: `int`, `float`, `string`, `bool`, `array`, `object`, `null`, `resource`.
- **Delimiter Pernyataan**: Titik koma (`;`).

## Compability

| Fitur / Konsep | PHP 7.x | PHP 8.x | Catatan Kompatibilitas |
|---|---|---|---|
| `<?php ... ?>` | Didukung | Didukung | Standar semua versi PHP. |
| `<?= $var ?>` | Didukung (sejak 5.4) | Didukung | Tidak bergantung `short_open_tag`. |
| Case-insensitive keyword/fungsi | Didukung | Didukung | Tetap dipertahankan untuk kompatibilitas mundur. |
| Case-sensitive variabel | Didukung | Didukung | `$nama` dan `$Nama` dianggap berbeda. |
| `short_open_tag` (`<?`) | Opsional | Opsional (default Off) | Tidak disarankan digunakan. |

## Reference

- W3Schools. (n.d.). *PHP syntax*. W3Schools. https://www.w3schools.com/php/php_syntax.asp
