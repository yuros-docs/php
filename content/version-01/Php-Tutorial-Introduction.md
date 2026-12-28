---
date: 2026-12-27T09:00:00+07:00
title: "PHP Introduction"
group: "PHP"
sorts: 34
terms: "programing"
owner: Ghina Tsawab
description: "An introduction to PHP, covering what it is, why it is used, what it can do, and the new features in PHP 8."
---

## General

### Apa itu PHP?

PHP adalah bahasa skrip *open source* yang bisa diunduh dan dipakai secara gratis. Kodenya dijalankan di **server**, lalu hasilnya dikirim ke browser dalam bentuk HTML.

### Mengapa memakai PHP?

- Bisa berjalan di berbagai sistem operasi utama.
- Cocok dengan server web yang umum dipakai.
- Mendukung banyak jenis database.
- Relatif mudah dipelajari.

### Bekal sebelum belajar

Sebaiknya sudah memahami dasar **HTML**, **CSS**, dan **JavaScript**.

## Attribute

### File PHP

File PHP berekstensi `.php`. Isinya boleh campuran teks, HTML, CSS, JavaScript, dan kode PHP.

### Apa yang bisa dilakukan PHP?

- Membuat isi halaman yang dinamis.
- Mengelola file di server.
- Memproses data dari formulir.
- Mengatur *cookie*.
- Mengelola data di database.
- Mengatur hak akses pengguna.
- Mengenkripsi data.
- Menghasilkan keluaran selain HTML, seperti gambar, PDF, dan XML.

## Example

> Contoh kode di bagian ini adalah tambahan, bukan dari dokumen sumber.

### code snipet 1: PHP di dalam HTML

```php
<!DOCTYPE html>
<html>
<body>
<h1><?php echo "Halo dari PHP!"; ?></h1>
</body>
</html>
```

### code snipet 2: Union types

```php
<?php
function tampil(int|string $nilai) {
  echo "Nilai: $nilai";
}

tampil(10);
?>
```

### code snipet 3: Named arguments

```php
<?php
function sapa($nama, $kelas) {
  echo "Halo $nama, kelas $kelas";
}

sapa(kelas: "3A", nama: "Sari");
?>
```

### code snipet 4: Match expression dan str_contains()

```php
<?php
$teks = "Belajar PHP";

echo match (str_contains($teks, "PHP")) {
  true => "Ada kata PHP",
  false => "Tidak ada",
};
?>
```

### code snipet 5: Nullsafe operator

```php
<?php
$pengguna = null;

var_dump($pengguna?->nama);
?>
```

## Security and Privacy

Dokumen sumber tidak membahas keamanan secara khusus. Yang disebutkan: PHP dapat mengatur hak akses pengguna dan mengenkripsi data.

## Technical Summary

- Kode PHP dijalankan di server, lalu hasilnya dikirim ke browser dalam bentuk HTML.
- File PHP berekstensi `.php`.
- Isinya boleh campuran teks, HTML, CSS, JavaScript, dan kode PHP.

## Spesifications

### Fitur baru di PHP 8

| Fitur | Penjelasan singkat |
|---|---|
| JIT compiler | Mengubah sebagian kode ke kode mesin saat dijalankan agar lebih cepat |
| Union types | Satu variabel parameter bisa menerima lebih dari satu tipe |
| Named arguments | Argumen dikirim dengan menyebut nama parameternya |
| Match expression | Alternatif `switch` yang lebih ringkas |
| Nullsafe operator (`?->`) | Mengakses objek yang mungkin `null` tanpa error |
| Attributes | Menambahkan informasi (metadata) pada kode |
| Penanganan error | Lebih baik daripada versi sebelumnya |
| Fungsi baru | Misalnya `str_contains()` untuk memeriksa isi teks |

## Compability

| Teknologi | Keterangan |
|---|---|
| Sistem operasi | Bisa berjalan di berbagai sistem operasi utama |
| Server web | Cocok dengan server web yang umum dipakai |
| Database | Mendukung banyak jenis database |
| HTML, CSS, JavaScript | Boleh dicampur dalam file PHP |

## Reference

- *Pengenalan PHP* [Dokumen teks].  
