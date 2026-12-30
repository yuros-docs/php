---
date: 2026-12-28T09:00:00+07:00
title: "PHP File Handling"
group: "PHP"
sorts: 85
terms: "programing"
owner: Nayla-Farah-Nursetyowati 
description: "Membaca, menulis, dan menghapus file dengan PHP"
---

## General
Aplikasi web sering perlu membuka dan mengolah file. PHP menyediakan fungsi bawaan untuk membuat, membaca, menulis, mengunggah, dan menghapus file. Operasi ini perlu hati-hati karena kesalahan dapat menimpa isi file, menghapus file yang salah, atau memenuhi penyimpanan.

## Attribute

| Fungsi | Kegunaan |
|---|---|
| `readfile()` | Membaca file dan mengirimnya ke output |
| `fopen()` | Membuka file dengan mode tertentu (`r` baca, `w` tulis ulang, `a` tambah) |
| `fread()` | Membaca sejumlah byte |
| `fgets()` | Membaca satu baris |
| `fgetc()` | Membaca satu karakter (satu byte) |
| `feof()` | Memeriksa akhir file |
| `fwrite()` | Menulis ke file |
| `fclose()` | Menutup file |
| `unlink()` | Menghapus file |

## Example

Semua contoh dijalankan dengan PHP 8.3.6 (CLI). Siapkan `webdictionary.txt` di folder yang sama:

```text
AJAX = Asynchronous JavaScript and XML
CSS = Cascading Style Sheets
HTML = Hyper Text Markup Language
PHP = PHP Hypertext Preprocessor
SQL = Structured Query Language
```

###  code snipet 1
readfile(): membaca dan langsung menampilkan isi file

```php
<?php
readfile("webdictionary.txt");
```

Output:

```text
AJAX = Asynchronous JavaScript and XML
CSS = Cascading Style Sheets
HTML = Hyper Text Markup Language
PHP = PHP Hypertext Preprocessor
SQL = Structured Query Language
```

###  code snipet 2
fopen(), fread(), fclose(): membaca seluruh isi

```php
<?php
$f = fopen("webdictionary.txt", "r") or die("File tidak bisa dibuka");
echo fread($f, filesize("webdictionary.txt"));
fclose($f);
```

Output:

```text
AJAX = Asynchronous JavaScript and XML
CSS = Cascading Style Sheets
HTML = Hyper Text Markup Language
PHP = PHP Hypertext Preprocessor
SQL = Structured Query Language
```

###  code snipet 3
fgets() dan feof(): membaca per baris

```php
<?php
$f = fopen("webdictionary.txt", "r") or die("File tidak bisa dibuka");
$no = 1;
while (($baris = fgets($f)) !== false) {
    echo $no++, ". ", $baris;
}
echo feof($f) ? "Akhir file" : "Belum selesai", PHP_EOL;
fclose($f);
```

Output:

```text
1. AJAX = Asynchronous JavaScript and XML
2. CSS = Cascading Style Sheets
3. HTML = Hyper Text Markup Language
4. PHP = PHP Hypertext Preprocessor
5. SQL = Structured Query Language
Akhir file
```

###  code snipet 4
fgetc(): membaca per karakter

```php
<?php
$f = fopen("webdictionary.txt", "r") or die("File tidak bisa dibuka");
for ($i = 0; $i < 4; $i++) {
    echo fgetc($f), PHP_EOL;
}
fclose($f);
```

Output:

```text
A
J
A
X
```

###  code snipet 5
fwrite(): menulis file

```php
<?php
$f = fopen("catatan.txt", "w") or die("File tidak bisa dibuat");
$byte = fwrite($f, "Halo PHP\n");
fclose($f);
echo "Ditulis: $byte byte", PHP_EOL;
readfile("catatan.txt");
```

Output:

```text
Ditulis: 9 byte
Halo PHP
```

###  code snipet 6
unlink(): menghapus file

```php
<?php
file_put_contents("sementara.txt", "data");
var_dump(unlink("sementara.txt"));
var_dump(file_exists("sementara.txt"));
```

Output:

```text
bool(true)
bool(false)
```

## Security and Privacy
- Jangan memakai input pengguna langsung sebagai nama file karena membuka celah *path traversal*. Gunakan daftar nama yang diizinkan.
- Simpan file sensitif di luar folder publik web.
- Batasi izin file dan ukuran data yang ditulis.
- Jika isi file ditampilkan di halaman HTML, gunakan `htmlspecialchars()`.
- Pastikan target sudah benar sebelum memanggil `unlink()`.

## Technical Summary
- `readfile()` cocok jika isi file hanya perlu ditampilkan.
- Mode `w` menghapus isi lama.
- `fopen()` mengembalikan `false` jika gagal, jadi selalu periksa hasilnya.
- Untuk file besar, baca bertahap dengan `fgets()` atau `fread()`.
- Gunakan `flock()` jika beberapa proses dapat menulis bersamaan.

## Spesifications

| Teknologi | Keterangan |
|---|---|
| Bahasa | PHP |
| Versi uji | 8.3.6 |
| Modul | Filesystem (bawaan) |
| Jenis file contoh | Teks biasa |

## Compability

| Lingkungan | Dukungan | Catatan |
|---|---|---|
| Linux | Didukung | Nama file membedakan huruf besar dan kecil |
| Windows | Didukung | Perhatikan akhir baris `\r\n` |
| macOS | Didukung | Pembedaan huruf tergantung sistem file |

## Reference

- PHP Documentation Group. (n.d.). *Filesystem functions*. PHP Manual. https://www.php.net/manual/en/ref.filesystem.php
- W3Schools. (n.d.). *PHP file handling*. https://www.w3schools.com/php/php_file.asp
