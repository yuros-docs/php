---
date: 2026-12-28 16:55:00 +0700
title: "PHP Form Validation"
group: "PHP"
sorts: 2
terms: "query language"
owner: "Firsya Faridah"
description: "Validating and securing HTML form input with PHP."
---

## General

Validasi formulir berarti memeriksa data dari pengguna sebelum dipakai, supaya datanya benar dan tidak membahayakan website, misalnya lewat XSS atau spam.

Aturan pada contoh formulir:

- **Nama:** wajib, hanya huruf dan spasi
- **E-mail:** wajib, harus alamat email yang sah
- **Website:** opsional, jika diisi harus URL yang sah
- **Komentar:** opsional, berupa teks beberapa baris
- **Jenis kelamin:** wajib dipilih salah satu

### Contoh dari W3Schools (Diadaptasi)

#### Mengamankan action formulir

```php
<form method="post" action="<?php echo htmlspecialchars($_SERVER["PHP_SELF"]); ?>">
  Name: <input type="text" name="name">
  <input type="submit">
</form>
```

`htmlspecialchars()` mencegah skrip disisipkan lewat alamat halaman.

#### Membersihkan masukan

```php
<?php
$name = "";
if ($_SERVER["REQUEST_METHOD"] == "POST") {
    $name = trim($_POST["name"]);
}
echo htmlspecialchars($name);
?>
```

Data hanya diproses saat metode POST. Spasi berlebih dibuang, dan *escaping* dilakukan saat data ditampilkan.

## Attribute

- Metode: `post`
- Fungsi: `trim()`, `htmlspecialchars()`, `filter_var()`, `preg_match()`
- Variabel: `$_POST`, `$_SERVER`
- Tingkat materi: menengah

## Example

### Code snippet 1: Nama wajib diisi

```php
<?php
$nama = trim("   ");
echo $nama === "" ? "Nama wajib diisi" : "Nama diterima";
?>
```

Hasil: `Nama wajib diisi`.

### Code snippet 2: Hanya huruf dan spasi

```php
<?php
$nama = "Budi123";
echo preg_match("/^[a-zA-Z ]*$/", $nama) ? "Nama sah" : "Hanya huruf dan spasi";
?>
```

Hasil: `Hanya huruf dan spasi`.

### Code snippet 3: Validasi email

```php
<?php
$email = "budi@example.com";
echo filter_var($email, FILTER_VALIDATE_EMAIL) ? "Email sah" : "Email tidak sah";
?>
```

Hasil: `Email sah`.

### Code snippet 4: Validasi website

```php
<?php
$web = "bukan alamat";
echo filter_var($web, FILTER_VALIDATE_URL) ? "URL sah" : "URL tidak sah";
?>
```

Hasil: `URL tidak sah`.

### Code snippet 5: Pilihan wajib

```php
<?php
$gender = $_POST["gender"] ?? "";
$pilihan = ["female", "male", "other"];
echo in_array($gender, $pilihan, true) ? "Pilihan diterima" : "Pilih salah satu";
?>
```

Hasil: tanpa data formulir tampil `Pilih salah satu`.

## Security and Privacy

Selalu validasi di server karena pemeriksaan di browser bisa dilewati. Escape data saat ditampilkan untuk mencegah XSS. Kumpulkan data pribadi seperlunya dan kirim lewat HTTPS.

## Technical Summary

- `htmlspecialchars()` mengubah karakter khusus menjadi entitas HTML.
- Escaping sebelum validasi dapat merusak masukan yang sah, misalnya `O'Brien`.

## Spesifications

Perilaku fungsi yang dipakai dijelaskan dalam PHP Manual.

## Compability

- **PHP 7 dan 8**: Didukung

## Reference

- W3Schools. (n.d.). *PHP form validation*. https://www.w3schools.com/php/php_form_validation.asp


