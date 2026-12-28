---
date: 2026-12-28T09:00:00+07:00
title: "PHP File Upload"
group: "PHP File Upload"
sorts: 1
terms: "programing"
owner: Fathimah Al Zahra
description: "Penjelasan upload file di PHP beserta contohnya."
---

## General

PHP memudahkan kita mengunggah file ke server. Tapi karena mudah, ada juga risikonya, jadi file yang masuk harus selalu diperiksa.

### Pengaturan php.ini

Pastikan PHP mengizinkan upload file. Cari `file_uploads` di file `php.ini`, lalu aktifkan:

```ini
file_uploads = On
```

### Membuat Form HTML

Pengguna memilih file lewat form HTML. Ada dua syarat supaya upload bisa berjalan:

- Form memakai `method="post"`.
- Form memakai `enctype="multipart/form-data"`, yaitu jenis konten yang dipakai saat data dikirim.

Input dengan `type="file"` akan menampilkan tombol untuk memilih file dari perangkat.

### Script Upload

File yang dikirim form diproses oleh PHP, dan datanya bisa dibaca lewat `$_FILES`. Beberapa hal yang disiapkan:

- `$target_dir`: folder tempat file disimpan.
- `$target_file`: lokasi lengkap file yang akan diunggah.
- `$uploadOk`: penanda apakah file boleh diunggah (1 boleh, 0 tidak).
- `$imageFileType`: ekstensi file dalam huruf kecil.

Pertama, cek apakah file terkirim tanpa error. Kalau tidak ada file yang dipilih atau ukurannya melebihi `upload_max_filesize`, kodenya bukan `UPLOAD_ERR_OK`. Setelah itu, `getimagesize()` bisa dipakai untuk mengecek apakah file tersebut benar-benar gambar.

Folder `uploads` harus dibuat dulu, di tempat yang sama dengan file PHP-nya.

### Pembatasan File

- File sudah ada: dicek dengan `file_exists()`. Kalau sudah ada, upload ditolak.
- Ukuran file: dicek lewat `$_FILES["fileToUpload"]["size"]`. Materi W3Schools membatasinya 500 KB.
- Jenis file: hanya JPG, JPEG, PNG, dan GIF yang diizinkan.

Kalau semua pengecekan lolos, file dipindahkan ke folder tujuan dengan `move_uploaded_file()`.

## Attribute

| Bagian | Keterangan |
| --- | --- |
| `$_FILES` | data file yang dikirim |
| `enctype="multipart/form-data"` | wajib untuk upload |
| `getimagesize()` | mengecek gambar |
| `file_exists()` | mengecek nama yang sama |
| `move_uploaded_file()` | memindahkan file ke folder tujuan |

## Example

Setiap contoh disimpan sebagai satu file `.php`. Jalankan lewat server lokal (misalnya XAMPP) dan buat folder `uploads` di sebelahnya.

###  code 1

Kumpul Tugas (Hanya PDF)

```php
<form method="post" enctype="multipart/form-data">
  Upload tugas (PDF):
  <input type="file" name="tugas">
  <button type="submit">Kirim</button>
</form>

<?php
if (isset($_FILES["tugas"]) && $_FILES["tugas"]["error"] === UPLOAD_ERR_OK) {
  $nama = basename($_FILES["tugas"]["name"]);
  $ekstensi = strtolower(pathinfo($nama, PATHINFO_EXTENSION));

  if ($ekstensi != "pdf") {
    echo "Tugas harus dalam bentuk PDF.";
  } elseif (move_uploaded_file($_FILES["tugas"]["tmp_name"], "uploads/" . $nama)) {
    echo "Tugas berhasil dikirim.";
  }
}
?>
```

Output saat memilih `laporan.pdf`:

```
Tugas berhasil dikirim.
```

###  code 2

Foto Profil Maksimal 1 MB

```php
<form method="post" enctype="multipart/form-data">
  Foto profil:
  <input type="file" name="foto">
  <button type="submit">Simpan</button>
</form>

<?php
if (isset($_FILES["foto"]) && $_FILES["foto"]["error"] === UPLOAD_ERR_OK) {
  $tmp = $_FILES["foto"]["tmp_name"];
  $info = getimagesize($tmp);

  if ($info === false || !in_array($info["mime"], ["image/jpeg", "image/png"])) {
    echo "Foto harus JPG atau PNG.";
  } elseif ($_FILES["foto"]["size"] > 1000000) {
    echo "Ukuran foto maksimal 1 MB.";
  } else {
    $ekstensi = $info["mime"] == "image/png" ? "png" : "jpg";
    if (move_uploaded_file($tmp, "uploads/profil." . $ekstensi)) {
      echo "Foto profil sudah diganti.";
    }
  }
}
?>
```

Output saat memilih foto berukuran 3 MB (batas `upload_max_filesize` di server lebih dari 3 MB):

```
Ukuran foto maksimal 1 MB.
```

###  code 3

Menolak Nama File yang Sama

```php
<form method="post" enctype="multipart/form-data">
  Upload materi:
  <input type="file" name="materi">
  <button type="submit">Upload</button>
</form>

<?php
if (isset($_FILES["materi"]) && $_FILES["materi"]["error"] === UPLOAD_ERR_OK) {
  $nama = basename($_FILES["materi"]["name"]);
  $tujuan = "uploads/" . $nama;
  $ekstensi = strtolower(pathinfo($nama, PATHINFO_EXTENSION));

  if ($ekstensi != "docx") {
    echo "Materi harus file .docx";
  } elseif (file_exists($tujuan)) {
    echo "File dengan nama itu sudah ada, ganti dulu namanya.";
  } elseif (move_uploaded_file($_FILES["materi"]["tmp_name"], $tujuan)) {
    echo "Materi tersimpan.";
  }
}
?>
```

Output saat `bab1.docx` diupload untuk kedua kalinya:

```
File dengan nama itu sudah ada, ganti dulu namanya.
```

###  code 4

Nama File Mengikuti Nomor Absen

```php
<form method="post" enctype="multipart/form-data">
  Nomor absen: <input type="number" name="absen" min="1" required>
  Screenshot hasil praktik: <input type="file" name="hasil">
  <button type="submit">Kirim</button>
</form>

<?php
if (isset($_FILES["hasil"]) && $_FILES["hasil"]["error"] === UPLOAD_ERR_OK) {
  $absen = (int) $_POST["absen"];
  $info = getimagesize($_FILES["hasil"]["tmp_name"]);

  if ($info === false || $info["mime"] != "image/png") {
    echo "Screenshot harus PNG.";
  } else {
    $namaBaru = "absen_" . $absen . ".png";
    if (move_uploaded_file($_FILES["hasil"]["tmp_name"], "uploads/" . $namaBaru)) {
      echo "Tersimpan sebagai " . $namaBaru;
    }
  }
}
?>
```

Output untuk nomor absen 12:

```
Tersimpan sebagai absen_12.png
```

###  code 5

Upload Beberapa Foto Kegiatan

```php
<form method="post" enctype="multipart/form-data">
  Foto kegiatan:
  <input type="file" name="foto[]" multiple>
  <button type="submit">Upload</button>
</form>

<?php
if (isset($_FILES["foto"])) {
  $berhasil = 0;

  foreach ($_FILES["foto"]["tmp_name"] as $i => $tmp) {
    if ($_FILES["foto"]["error"][$i] !== UPLOAD_ERR_OK) {
      continue;
    }

    $info = getimagesize($tmp);
    if ($info === false || $info["mime"] != "image/jpeg") {
      continue;
    }

    $namaBaru = "kegiatan_" . uniqid() . ".jpg";
    if (move_uploaded_file($tmp, "uploads/" . $namaBaru)) {
      $berhasil++;
    }
  }

  echo $berhasil . " foto berhasil diupload.";
}
?>
```

Output saat memilih 3 foto JPG:

```
3 foto berhasil diupload.
```

## Security and Privacy

- Periksa jenis dan ukuran file, dan jangan hanya percaya pada ekstensi.
- Gunakan nama file buatan server bila memungkinkan.
- Folder upload sebaiknya tidak bisa menjalankan script.
- Contoh di atas untuk belajar, belum aman untuk situs publik.

## Technical Summary

File disimpan sementara di `tmp_name`, lalu dipindahkan. Batas ukuran dipengaruhi `upload_max_filesize` dan `post_max_size`.

## Spesifications

Upload file memakai form HTTP POST dengan tipe `multipart/form-data`.

## Compability

| Teknologi | Keterangan |
| --- | --- |
| PHP 7 dan 8 | didukung |
| XAMPP atau server lokal | bisa dipakai untuk menjalankan |

## Reference

- The PHP Group. (n.d.). Handling file uploads. PHP manual. https://www.php.net/manual/en/features.file-upload.php
- W3Schools. (n.d.). PHP file upload. https://www.w3schools.com/php/php_file_upload.asp
