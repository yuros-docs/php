---
date: 2026-12-27T13:00:00+07:00
title: "PHP Forms URL and E-mail"
group: "PHP"
sorts: 77
terms: "Programing"
owner: "Labib Agus Priambodo"
description: "Guide to validating form inputs in PHP for names, email addresses, and URLs using preg_match and filter_var."
---

## General
Validasi formulir bertujuan memastikan data yang dikirim pengguna memiliki format yang benar sebelum diproses lebih lanjut.

- **Validasi Nama**: Menggunakan `preg_match()` dengan pola `/^[a-zA-Z-' ]*$/` untuk memastikan hanya huruf, tanda hubung, apostrof, dan spasi yang diterima.
- **Validasi E-mail**: Menggunakan `filter_var($email, FILTER_VALIDATE_EMAIL)` yang merupakan cara paling aman dan mudah untuk memeriksa format e-mail.
- **Validasi URL**: Menggunakan `preg_match()` dengan ekspresi reguler yang memeriksa sintaks URL dan mengizinkan tanda hubung. Tanda `^` dan `$` memastikan seluruh string adalah URL, bukan hanya sebagian.

Selain validasi PHP di sisi server, browser modern juga mendukung validasi HTML5 melalui atribut seperti `type`, `min`, `max`, `step`, dan `required`.

## Attribute
Atribut, fungsi, dan variabel yang terlibat dalam validasi formulir PHP:

- **`$_POST["field"]`**: Mengambil data yang dikirim melalui metode HTTP POST.
- **`trim()`**: Menghapus spasi/karakter whitespace di awal dan akhir input.
- **`preg_match($pola, $string)`**: Mencocokkan string dengan regex; mengembalikan `1` jika cocok, `0` jika tidak, `false` jika error.
- **`filter_var($nilai, FILTER_VALIDATE_EMAIL)`**: Memvalidasi format alamat e-mail; mengembalikan string e-mail yang valid atau `false`.
- **`FILTER_VALIDATE_URL`**: Konstanta filter PHP untuk validasi URL.
- **`empty()`**: Memeriksa apakah nilai kosong (`""`, `0`, `null`, `false`).
- **`$_SERVER["REQUEST_METHOD"]`**: Memeriksa metode permintaan (`POST`/`GET`).
- **Atribut HTML5**: `type="email"`, `type="url"`, `min`, `max`, `step`, `required`.

## Example

###  code snipet 1

```php
<?php
$nama = "Rina_98";

if (!preg_match("/^[a-zA-Z-' ]*$/", $nama)) {
    echo "Nama hanya boleh berisi huruf, tanda hubung, apostrof, dan spasi.";
} else {
    echo "Nama valid: $nama";
}
?>
```

Output:

```text
Nama hanya boleh berisi huruf, tanda hubung, apostrof, dan spasi.
```

###  code snipet 2

```php
<?php
$email = "budi.santoso@contoh";

if (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
    echo "Format email tidak valid: $email";
} else {
    echo "Email valid: $email";
}
?>
```

Output:

```text
Format email tidak valid: budi.santoso@contoh
```

###  code snipet 3

```php
<?php
$url = "https://www.contoh.com/halaman?q=php";

$pola = "/^(?:(?:https?|ftp):\/\/|www\.)[-a-z0-9+&@#\/%?=~_|!:,.;]*[-a-z0-9+&@#\/%=~_|]$/i";

if (!preg_match($pola, $url)) {
    echo "URL tidak valid: $url";
} else {
    echo "URL valid: $url";
}
?>
```

Output:

```text
URL valid: https://www.contoh.com/halaman?q=php
```

###  code snipet 4

```php
<?php
$nama = "Siti-Nur'aini";

if (!preg_match("/^[a-zA-Z-' ]*$/", $nama)) {
    echo "Nama tidak valid.";
} else {
    echo "Nama valid: $nama";
}
?>
```

Output:

```text
Nama valid: Siti-Nur'aini
```

###  code snipet 5

```php
<?php
$errors = [];
$nama = "Andi";
$email = "andi@contoh.com";

if (empty(trim($nama))) {
    $errors[] = "Nama wajib diisi.";
} elseif (!preg_match("/^[a-zA-Z-' ]*$/", $nama)) {
    $errors[] = "Nama hanya boleh berisi huruf, tanda hubung, apostrof, dan spasi.";
}

if (empty(trim($email))) {
    $errors[] = "Email wajib diisi.";
} elseif (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
    $errors[] = "Format email tidak valid.";
}

if (count($errors) > 0) {
    foreach ($errors as $err) {
        echo $err . "<br>";
    }
} else {
    echo "Semua data valid. Nama: $nama, Email: $email";
}
?>
```

Output:

```text
Semua data valid. Nama: Andi, Email: andi@contoh.com
```

## Security and Privacy
- **Validasi Sisi Server Wajib**: Validasi HTML5 dan JavaScript di sisi klien dapat dilewati penyerang; selalu lakukan validasi ulang di PHP.
- **Sanitasi Output (XSS)**: Sebelum menampilkan kembali input pengguna ke HTML, gunakan `htmlspecialchars($nilai, ENT_QUOTES, 'UTF-8')`.
- **Pencegahan Header Injection**: Saat menggunakan input pengguna untuk header email (`mail()`), pastikan tidak mengandung karakter baris baru (`\r`, `\n`).
- **Pencegahan ReDoS**: Pola regex yang kompleks dapat menyebabkan *Regular Expression Denial of Service* pada input berukuran ekstrem; batasi panjang input terlebih dahulu.
- **Filter URL Lebih Aman**: `FILTER_VALIDATE_URL` dapat dikombinasikan dengan pemeriksaan skema (`http`/`https` saja) untuk mencegah skema berbahaya seperti `javascript:`.

## Technical Summary
- `preg_match()` menggunakan PCRE (Perl Compatible Regular Expressions).
- `FILTER_VALIDATE_EMAIL` memvalidasi berdasarkan RFC 5321/5322 secara ringkas dan aman.
- `trim()` sebaiknya selalu dilakukan sebelum validasi agar spasi tidak memengaruhi hasil.
- Validasi URL dengan `filter_var($url, FILTER_VALIDATE_URL)` lebih sederhana, tetapi regex kustom memberi kontrol lebih terhadap aturan tertentu (seperti mengizinkan `www.` tanpa skema).
- Selalu gabungkan pengecekan `empty()` dan validasi format untuk menghasilkan pesan error yang jelas.

## Spesifications
- **Bahasa**: PHP 7.x / 8.x.
- **Fungsi Inti**: `preg_match()`, `filter_var()`, `trim()`, `empty()`.
- **Filter Konstanta**: `FILTER_VALIDATE_EMAIL`, `FILTER_VALIDATE_URL`, `FILTER_SANITIZE_SPECIAL_CHARS`.
- **Regex Delimiter**: Biasanya menggunakan `/` dengan flag `i` untuk *case-insensitive*.
- **Standar Email**: RFC 5322 (format alamat), RFC 5321 (protokol SMTP).

## Compability

| Fitur | PHP 7.x | PHP 8.x | Browser Modern | Catatan |
|---|---|---|---|---|
| `preg_match()` | Didukung | Didukung | — | Memerlukan ekstensi PCRE (aktif secara default). |
| `filter_var()` | Didukung | Didukung | — | Bagian dari ekstensi Filter (default aktif). |
| Validasi HTML5 (`type="email"`) | — | — | Didukung penuh | Hanya validasi sisi klien, tetap perlu validasi server. |
| `str_contains()` (cek substring) | PHP 8.0+ | Didukung | — | Alternatif modern dari `strpos() !== false`. |
| Atribut `min`/`max`/`step` | — | — | Didukung penuh | Berlaku pada input numerik/tanggal. |

## Reference

- W3Schools. (n.d.). *PHP forms - Validate e-mail and URL*. W3Schools. https://www.w3schools.com/php/php_form_url_email.asp
