---
date: 2026-12-29T10:00:00+07:00
title: "php file open, read, and close"
group: "php"
sorts: 86
terms: "programing"
owner: muhammad hafidz rahman hakim
description: "Penjelasan tentang cara membuka, membaca, dan menutup file menggunakan fungsi PHP."
---

## General

PHP menyediakan fungsi untuk mengelola file di server, seperti membuka file, membaca isinya, dan menutupnya kembali setelah selesai digunakan. Proses ini berguna ketika aplikasi perlu mengambil informasi dari file teks, membaca data baris demi baris, atau memproses isi file.

Fungsi utama yang dibahas adalah `fopen()` untuk membuka file, `fread()` untuk membaca sejumlah byte, `fgets()` untuk membaca satu baris, `fgetc()` untuk membaca satu karakter, `feof()` untuk memeriksa apakah akhir file sudah tercapai, dan `fclose()` untuk menutup file.

## Attribute

| Fungsi / Mode | Kegunaan |
|---|---|
| `fopen()` | Membuka file atau URL dengan mode tertentu. |
| `fread()` | Membaca sejumlah byte dari file yang sudah dibuka. |
| `fgets()` | Membaca satu baris dari file. |
| `fgetc()` | Membaca satu karakter dari file. |
| `feof()` | Memeriksa apakah penunjuk file sudah mencapai akhir file. |
| `fclose()` | Menutup file yang sebelumnya dibuka. |
| `r` | Membuka file hanya untuk dibaca. |
| `r+` | Membuka file untuk dibaca dan ditulis tanpa menghapus isi sebelumnya. |
| `w` | Membuka file untuk ditulis; isi lama dihapus atau file baru dibuat. |
| `w+` | Membuka file untuk dibaca dan ditulis; isi lama dihapus atau file baru dibuat. |
| `a` | Menambahkan data di akhir file tanpa menghapus isi sebelumnya. |
| `a+` | Membaca dan menambahkan data di akhir file. |
| `x` | Membuat file baru untuk ditulis; gagal jika file sudah ada. |
| `x+` | Membuat file baru untuk dibaca dan ditulis; gagal jika file sudah ada. |

## Example

Contoh berikut menggunakan nama file dan isi yang berbeda dari contoh pada sumber. Pastikan file yang dibaca tersedia di folder proyek PHP yang sesuai.

### code snipet 1

**Membuka dan membaca seluruh isi file**

```php
<?php
$file = fopen("catatan.txt", "r");

if ($file) {
    echo fread($file, filesize("catatan.txt"));
    fclose($file);
} else {
    echo "File tidak dapat dibuka.";
}
?>
```

### code snipet 2

**Membaca satu baris dari file**

```php
<?php
$file = fopen("pengumuman.txt", "r");

if ($file) {
    echo fgets($file);
    fclose($file);
}
?>
```

### code snipet 3

**Membaca file baris demi baris**

```php
<?php
$file = fopen("daftar_buku.txt", "r");

if ($file) {
    while (!feof($file)) {
        $baris = fgets($file);
        if ($baris !== false) {
            echo htmlspecialchars($baris) . "<br>";
        }
    }
    fclose($file);
}
?>
```

### code snipet 4

**Membaca karakter satu per satu**

```php
<?php
$file = fopen("kode.txt", "r");

if ($file) {
    while (($karakter = fgetc($file)) !== false) {
        echo htmlspecialchars($karakter);
    }
    fclose($file);
}
?>
```

### code snipet 5

**Membaca jumlah byte tertentu**

```php
<?php
$file = fopen("ringkasan.txt", "r");

if ($file) {
    $potongan = fread($file, 20);
    echo htmlspecialchars($potongan);
    fclose($file);
}
?>
```

## Security and Privacy

- Periksa apakah file berhasil dibuka sebelum membaca atau memprosesnya.
- Gunakan lokasi file yang sudah ditentukan aplikasi. Jangan langsung mempercayai nama atau jalur file dari input pengguna.
- Batasi akses file berdasarkan kebutuhan aplikasi dan hak akses sistem.
- Hindari menampilkan jalur server, isi file sensitif, atau pesan kesalahan internal kepada pengunjung.
- Saat menampilkan isi file ke halaman HTML, gunakan `htmlspecialchars()` agar karakter khusus tidak ditafsirkan sebagai markup atau skrip.
- Tutup file menggunakan `fclose()` setelah selesai agar sumber daya server tidak terpakai terus-menerus.

## Technical Summary

Alur umum pengelolaan file adalah membuka file dengan `fopen()`, membaca data memakai fungsi yang sesuai, lalu menutupnya dengan `fclose()`. Fungsi `fread()` membaca berdasarkan jumlah byte, sedangkan `fgets()` dan `fgetc()` membaca data per baris dan per karakter. Fungsi `feof()` dapat digunakan untuk mengetahui apakah proses pembacaan sudah mencapai akhir file.

Pemilihan mode saat membuka file sangat penting. Mode `r` digunakan untuk membaca, `w` untuk menulis dengan mengosongkan isi lama, dan `a` untuk menambahkan data di bagian akhir. Mode `x` digunakan ketika aplikasi harus membuat file baru dan tidak ingin menimpa file yang sudah ada.

## Spesifications

| Aspek | Keterangan |
|---|---|
| Teknologi | PHP |
| Fitur | Operasi file: buka, baca, dan tutup |
| Fungsi inti | `fopen()`, `fread()`, `fgets()`, `fgetc()`, `feof()`, `fclose()` |
| Sumber data | File atau URL yang didukung oleh pembungkus aliran PHP (PHP stream wrappers) |
| Mode akses | Baca, tulis, baca/tulis, tambah, dan pembuatan file baru |
| Hasil operasi | Data yang dibaca atau status keberhasilan/kegagalan operasi |
| Lingkungan | Server atau lingkungan eksekusi yang menjalankan PHP dan memiliki izin akses yang sesuai |

## Compability

| Lingkungan / Teknologi | Kompatibilitas |
|---|---|
| PHP pada server web | Dapat digunakan untuk membaca dan mengelola file yang dapat diakses oleh proses PHP. |
| PHP CLI | Dapat digunakan dalam skrip PHP yang dijalankan melalui terminal. |
| Sistem operasi Windows | Dapat digunakan selama jalur file dan izin akses sesuai. |
| Linux / Unix | Dapat digunakan selama jalur file dan izin akses sesuai. |
| macOS | Dapat digunakan selama jalur file dan izin akses sesuai. |
| HTML | Isi file dapat ditampilkan melalui halaman HTML setelah diproses dan diamankan dengan escaping yang tepat. |

## Reference
W3Schools. (n.d.). PHP file open/read/close. https://www.w3schools.com/php/php_file_open.asp
