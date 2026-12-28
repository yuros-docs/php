---
date: 2026-12-28T09:00:00+07:00
title: "PHP Echo / Print Code Challenge"
group: "PHP Echo / Print"
sorts: 22
terms: "programing"
owner: Leon Razan Armani
description: "Walkthrough and official solution for the PHP Echo and Print code challenge, comparing echo vs print behavior, plus 5 verified PHP code examples and outputs."
---

## General

Halaman *PHP Echo / Print Code Challenge* menguji pemahaman dua konstruksi keluaran utama di PHP, yaitu `echo` dan `print`. Keduanya digunakan untuk menampilkan teks maupun nilai variabel ke keluaran standar atau dokumen HTML, namun memiliki perbedaan kecil dalam dukungan multi-parameter dan nilai kembalian.

### Instruksi Tantangan (Challenge: Echo / Print)

Di dalam editor, selesaikan ketiga langkah berikut:
1. Gunakan `echo` untuk mencetak `Hello` pada barisnya sendiri.
2. Gunakan `print` untuk mencetak `World` pada baris berikutnya.
3. Buat variabel `$txt` dengan nilai **W3Schools.com**, lalu gunakan `echo` dengan parameter yang dipisahkan koma untuk mencetak `I love W3Schools.com`.

Program harus mencetak:

```text
Hello
World
I love W3Schools.com
```

### Kode Awal (Starter Code)

```php
<?php
// Write your PHP code below

?>
```

### Solusi Resmi (Solution) & Pembahasan

```php
<?php
// Write your PHP code below
echo "Hello\n";
print "World\n";
$txt = "W3Schools.com";
echo "I love ", $txt, "\n";
?>
```

`echo "Hello\n";` dan `print "World\n";` masing-masing mencetak satu baris, sedangkan `echo "I love ", $txt, "\n";` memanfaatkan kemampuan khusus `echo` menerima banyak argumen yang dipisahkan koma.

## Attribute

Perbandingan karakteristik utama antara `echo` dan `print`:

| Aspek | `echo` | `print` |
| :--- | :--- | :--- |
| Jenis konstruksi | *Language construct* (bukan fungsi murni) | *Language construct* (bukan fungsi murni) |
| Nilai kembalian | Tidak ada (*void*) | Selalu mengembalikan `1` (`int`) |
| Jumlah parameter | Dapat menerima banyak parameter dipisahkan koma (`echo $a, $b;`) | Hanya menerima 1 parameter |
| Penggunaan tanda kurung | Opsional (hanya jika 1 argumen) | Opsional (`print "teks"` atau `print("teks")`) |
| Dipakai di dalam ekspresi | Tidak bisa | Bisa (karena mengembalikan `1`) |
| Kecepatan eksekusi | Sedikit lebih cepat | Sedikit lebih lambat dari `echo` |

## Example

### code snipet 1

**Penggunaan `echo` dan `print` dengan Maupun Tanpa Tanda Kurung**

```php
<?php
echo "Halo dari echo tanpa kurung\n";
echo("Halo dari echo dengan kurung\n");
print "Halo dari print tanpa kurung\n";
print("Halo dari print dengan kurung\n");
?>
```

Output:
```text
Halo dari echo tanpa kurung
Halo dari echo dengan kurung
Halo dari print tanpa kurung
Halo dari print dengan kurung
```

### code snipet 2

**Mencetak Banyak Parameter Sekaligus dengan `echo`**

```php
<?php
$nama = "Leon";
$kelas = "A";
$jumlah = 18;

echo "Mahasiswa: ", $nama, " | Kelas: ", $kelas, " | Total halaman: ", $jumlah, "\n";
?>
```

Output:
```text
Mahasiswa: Leon | Kelas: A | Total halaman: 18
```

### code snipet 3

**Perbedaan Tanda Kutip Ganda (`"..."`) vs Kutip Tunggal (`'...'`)**

```php
<?php
$bahasa = "PHP";

echo "Kutip ganda   : Saya sedang belajar $bahasa\n";
echo 'Kutip tunggal : Saya sedang belajar $bahasa' . "\n";
echo 'Gabung titik  : Saya sedang belajar ' . $bahasa . "\n";
?>
```

Output:
```text
Kutip ganda   : Saya sedang belajar PHP
Kutip tunggal : Saya sedang belajar $bahasa
Gabung titik  : Saya sedang belajar PHP
```

### code snipet 4

**Nilai Kembalian `print` (`1`) di Dalam Ekspresi**

```php
<?php
$status = print "Baris ini dicetak dengan print.\n";
echo "Nilai kembalian print: $status\n";

if (print "Print bisa dipakai di dalam kondisi if.\n") {
  echo "Kondisi bernilai benar (1).\n";
}
?>
```

Output:
```text
Baris ini dicetak dengan print.
Nilai kembalian print: 1
Print bisa dipakai di dalam kondisi if.
Kondisi bernilai benar (1).
```

### code snipet 5

**Mencetak Markup HTML dan Hasil Perhitungan Variabel**

```php
<?php
$judul = "Laporan Nilai";
$tugas = 85;
$ujian = 91;
$rataRata = ($tugas + $ujian) / 2;

echo "<h2>$judul</h2>\n";
print "<p>Tugas: $tugas | Ujian: $ujian</p>\n";
echo "<p>Rata-rata: ", $rataRata, "</p>\n";
?>
```

Output:
```text
<h2>Laporan Nilai</h2>
<p>Tugas: 85 | Ujian: 91</p>
<p>Rata-rata: 88</p>
```

## Security and Privacy

- **Pencegahan Cross-Site Scripting (XSS):** Jangan pernah mencetak data dari input pengguna (`$_GET`, `$_POST`, atau basis data) secara mentah ke HTML menggunakan `echo` atau `print`. Selalu lakukan *escaping* dengan `htmlspecialchars($data, ENT_QUOTES, 'UTF-8')`.
- **Hindari mencetak informasi sensitif:** Pastikan pesan debug atau variabel sensitif tidak ikut tercetak melalui `echo`/`print` pada lingkungan produksi.

## Technical Summary

`echo` dan `print` adalah *language construct* inti PHP untuk menghasilkan output teks. Tanda kutip ganda melakukan interpolasi variabel dan *escape sequence* (`\n`, `\t`), sedangkan tanda kutip tunggal menjaga teks secara harfiah. `echo` lebih sering dipakai karena mendukung banyak argumen tanpa penggabungan string tambahan, sementara `print` berguna ketika dibutuhkan nilai balik `1` di dalam ekspresi.

## Spesifications

- **Dokumentasi Bahasa:** PHP Manual — *Language Reference: `echo` & `print` language constructs* (PHP 4, PHP 5, PHP 7, PHP 8).

## Compability

| Versi PHP / Lingkungan | Dukungan `echo` & `print` | Keterangan |
| :--- | :--- | :--- |
| PHP 5.x / 7.x | Penuh | Didukung sepenuhnya pada CLI maupun web server |
| PHP 8.0 – 8.4+ | Penuh | Terverifikasi pada PHP 8.3.6 CLI |
| Apache / Nginx (PHP-FPM) | Penuh | Mengirim keluaran langsung ke *HTTP response body* |

## Reference

- W3Schools. (n.d.). *PHP Echo / Print Code Challenge*. W3Schools Online Web Tutorials. https://www.w3schools.com/php/php_challenges_echo_print.asp
