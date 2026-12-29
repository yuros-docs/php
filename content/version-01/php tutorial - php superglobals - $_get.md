---
date: 2026-12-28
title: "PHP $_GET"
group: "PHP"
sorts: 1
terms: "programming"
owner: "Firsya Faridah"
description: "Reading data sent through URL query strings and GET forms in PHP."
---

## General

`$_GET` adalah variabel *superglobal* berisi data yang dikirim lewat metode HTTP GET, baik melalui *query string* di URL maupun formulir HTML dengan `method="get"`. Sebagai superglobal, variabel ini bisa diakses dari mana saja dalam skrip.

### Contoh dari W3Schools (Diadaptasi)

#### Mengirim data lewat tautan

```php
<a href="demo_phpfile.php?subject=PHP&web=W3schools.com">Kirim data</a>
```

Membacanya di `demo_phpfile.php`:

```php
<?php
$subject = htmlspecialchars($_GET['subject']);
$web = htmlspecialchars($_GET['web']);
echo "Study $subject at $web.";
?>
```

Hasil: `Study PHP at W3schools.com.`

#### Mengirim data lewat formulir

```php
<form action="welcome_get.php" method="get">
  Nama: <input type="text" name="name">
  Email: <input type="text" name="email">
  <input type="submit">
</form>
```

Membacanya di `welcome_get.php`:

```php
<?php
echo "Welcome " . htmlspecialchars($_GET["name"]) . "<br>";
echo "Your email address is: " . htmlspecialchars($_GET["email"]);
?>
```

Hasil: nama dan email yang diisi tampil di halaman.

## Attribute

- Jenis: array asosiatif
- Sumber data: query string URL
- Akses: `$_GET['nama_parameter']`
- Tingkat materi: pemula

## Example

### Code snippet 1: Menyapa pengguna

```php
<?php
$nama = $_GET['nama'] ?? 'Tamu';
echo "Halo, " . htmlspecialchars($nama);
?>
```

Hasil: dengan `?nama=Budi` tampil `Halo, Budi`, tanpa parameter tampil `Halo, Tamu`.

### Code snippet 2: Menghitung total

```php
<?php
$harga = (int) ($_GET['harga'] ?? 0);
$jumlah = (int) ($_GET['jumlah'] ?? 0);
echo "Total: " . ($harga * $jumlah);
?>
```

Hasil: dengan `?harga=5000&jumlah=3` tampil `Total: 15000`.

### Code snippet 3: Formulir pencarian

```php
<form method="get">
  <input type="text" name="cari">
  <button>Cari</button>
</form>
<?php
if (!empty($_GET['cari'])) {
    echo "Mencari: " . htmlspecialchars($_GET['cari']);
}
?>
```

Hasil: kata yang dicari tampil di bawah formulir.

### Code snippet 4: Memilih halaman

```php
<?php
$halaman = $_GET['halaman'] ?? 'beranda';
$daftar = ['beranda', 'materi', 'kontak'];
echo in_array($halaman, $daftar, true) ? "Membuka $halaman" : "Halaman tidak ada";
?>
```

Hasil: dengan `?halaman=materi` tampil `Membuka materi`.

### Code snippet 5: Validasi angka

```php
<?php
$umur = filter_input(INPUT_GET, 'umur', FILTER_VALIDATE_INT);
echo is_int($umur) ? "Umur: $umur" : "Umur harus berupa angka";
?>
```

Hasil: `?umur=20` menampilkan `Umur: 20`, sedangkan `?umur=abc` ditolak.

## Security and Privacy

Data GET terlihat di URL, riwayat browser, dan log server, jadi jangan dipakai untuk password atau data rahasia. Selalu validasi masukan, dan gunakan `htmlspecialchars()` saat menampilkannya untuk mencegah XSS.

## Technical Summary

- Nilai `$_GET` otomatis melewati `urldecode()`.
- `$_GET` terisi pada semua permintaan yang memiliki query string, tidak hanya metode GET.
- Nilai dari URL perlu diubah atau divalidasi sebelum dipakai sebagai angka.

## Spesifications

Perilaku `$_GET` dijelaskan dalam PHP Manual.

## Compability

- **PHP 5, PHP 7, PHP 8**: Didukung
- **Browser**: semua browser dapat mengirim permintaan GET

## Reference

- W3Schools. (n.d.). *PHP $_GET*. https://www.w3schools.com/php/php_superglobals_get.asp

