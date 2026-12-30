---
date: 2026-12-29T10:42:00+07:00
title: "PHP String Functions"
group: "PHP"
sorts: 60
terms: "programing"
owner: Muhammad Hafidz Rahman Hakim
description: "Dokumentasi fungsi-fungsi PHP untuk menghitung, memeriksa, dan mencari teks di dalam string."
---

## General

PHP menyediakan berbagai fungsi bawaan untuk mengolah teks atau *string*. Fungsi-fungsi ini membantu programmer mengetahui panjang teks, menghitung jumlah kata, mencari bagian tertentu, serta memeriksa apakah sebuah teks diawali atau diakhiri dengan karakter tertentu.

String dapat digunakan untuk menyimpan berbagai informasi, seperti nama pengguna, judul artikel, alamat, pesan, dan data teks lainnya. Dengan memanfaatkan fungsi string, pengolahan informasi tersebut dapat dilakukan secara lebih mudah tanpa harus membuat seluruh proses dari awal.

## Attribute

Berikut beberapa fungsi string yang dibahas dalam materi:

| Fungsi | Kegunaan | Hasil |
|---|---|---|
| `strlen()` | Menghitung panjang string berdasarkan jumlah byte. | Bilangan bulat |
| `str_word_count()` | Menghitung jumlah kata dalam string. | Bilangan bulat |
| `str_contains()` | Memeriksa apakah string memuat teks tertentu. | Boolean (`true` atau `false`) |
| `strpos()` | Menemukan posisi kemunculan pertama teks yang dicari. | Indeks posisi atau `false` |
| `str_starts_with()` | Memeriksa apakah string diawali teks tertentu. | Boolean (`true` atau `false`) |
| `str_ends_with()` | Memeriksa apakah string diakhiri teks tertentu. | Boolean (`true` atau `false`) |

Pemeriksaan pada `str_contains()`, `str_starts_with()`, dan `str_ends_with()` membedakan huruf besar dan kecil (*case-sensitive*). Ketiga fungsi tersebut tersedia mulai PHP 8.0. Pada PHP versi lebih lama, pencarian bagian teks dapat dilakukan dengan `strpos()`.

## Example

Contoh berikut menggunakan data dan situasi yang berbeda dari contoh pada sumber.

### code snipet 1

Menghitung jumlah karakter pada nama produk menggunakan `strlen()`.

```php
<?php
$produk = "Laptop Gaming";
echo strlen($produk);
?>
```

### code snipet 2

Menghitung jumlah kata dalam sebuah kalimat menggunakan `str_word_count()`.

```php
<?php
$kalimat = "Saya sedang belajar pemrograman PHP";
echo str_word_count($kalimat);
?>
```

### code snipet 3

Memeriksa apakah deskripsi produk mengandung kata tertentu menggunakan `str_contains()`.

```php
<?php
$deskripsi = "Tas ini terbuat dari bahan kanvas";

if (str_contains($deskripsi, "kanvas")) {
    echo "Kata ditemukan";
} else {
    echo "Kata tidak ditemukan";
}
?>
```

### code snipet 4

Mencari posisi kata dalam kalimat menggunakan `strpos()`. Posisi karakter pertama dimulai dari angka 0.

```php
<?php
$pesan = "Selamat datang di perpustakaan";
$posisi = strpos($pesan, "perpustakaan");

if ($posisi !== false) {
    echo "Kata ditemukan pada posisi: " . $posisi;
} else {
    echo "Kata tidak ditemukan";
}
?>
```

### code snipet 5

Memeriksa awalan dan akhiran nama berkas menggunakan `str_starts_with()` dan `str_ends_with()`.

```php
<?php
$namaFile = "laporan_tahunan.pdf";

if (str_starts_with($namaFile, "laporan")) {
    echo "Nama file diawali kata laporan. ";
}

if (str_ends_with($namaFile, ".pdf")) {
    echo "File menggunakan format PDF.";
}
?>
```

## Security and Privacy

Fungsi string dapat membantu memeriksa dan mengolah masukan pengguna, tetapi fungsi tersebut tidak otomatis membuat data menjadi aman. Beberapa hal yang perlu diperhatikan:

- Jangan menganggap pemeriksaan teks dengan `str_contains()` atau fungsi pencarian lain sebagai validasi keamanan yang lengkap.
- Saat menampilkan masukan pengguna ke halaman HTML, gunakan `htmlspecialchars()` agar karakter khusus tidak ditafsirkan sebagai kode HTML atau JavaScript.
- Validasi masukan sesuai kebutuhan aplikasi, misalnya panjang maksimum, format, dan karakter yang diizinkan.
- Hindari menyimpan kata sandi atau informasi rahasia dalam log maupun keluaran program.
- Ingat bahwa beberapa fungsi pencarian bersifat *case-sensitive*, sehingga hasil pemeriksaan dapat berbeda ketika kapitalisasi teks berubah.

## Technical Summary

Fungsi string PHP menerima teks sebagai argumen dan mengembalikan hasil sesuai tugasnya. `strlen()` dan `str_word_count()` menghasilkan nilai numerik, sedangkan `str_contains()`, `str_starts_with()`, dan `str_ends_with()` menghasilkan nilai boolean. `strpos()` mengembalikan posisi pertama dari teks yang ditemukan atau `false` jika tidak ada kecocokan.

Ketika menggunakan `strpos()`, lakukan pemeriksaan dengan operator identitas `!== false`. Hal ini penting karena posisi `0` merupakan hasil yang valid, tetapi dalam pemeriksaan boolean biasa nilai tersebut dapat dianggap sebagai `false`.

## Spesifications

| Spesifikasi | Keterangan |
|---|---|
| Bahasa pemrograman | PHP |
| Jenis data utama | String (`string`) |
| Fungsi bawaan | `strlen()`, `str_word_count()`, `str_contains()`, `strpos()`, `str_starts_with()`, `str_ends_with()` |
| Nilai keluaran | Integer, boolean, atau integer/`false`, bergantung pada fungsi |
| Sensitivitas huruf | Fungsi pencarian dan pemeriksaan yang dibahas membedakan huruf besar dan kecil |
| Versi minimum | `str_contains()`, `str_starts_with()`, dan `str_ends_with()` memerlukan PHP 8.0 atau lebih baru |

## Compability

| Teknologi / Lingkungan | Kompatibilitas | Keterangan |
|---|---|---|
| PHP 8.0 atau lebih baru | Didukung | Seluruh fungsi dalam dokumentasi dapat digunakan. |
| PHP sebelum 8.0 | Sebagian | `strlen()`, `str_word_count()`, dan `strpos()` tersedia; tiga fungsi `str_*` yang disebutkan untuk pemeriksaan isi/awalan/akhiran belum tersedia. |
| Server web dengan PHP | Didukung | Fungsi dijalankan di sisi server melalui lingkungan PHP. |
| HTML | Tidak langsung | PHP dapat memproses string sebelum hasilnya dikirim sebagai HTML. |
| JavaScript | Berbeda implementasi | JavaScript memiliki metode string sendiri dengan tujuan yang serupa, tetapi sintaksnya tidak sama. |

## Reference

W3Schools. (n.d). PHP file open/read. https://www.w3scholls.com/php/php_file_open.asp
