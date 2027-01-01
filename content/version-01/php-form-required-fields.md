---
date: 2026-12-29T13:07:00+07:00
title: "PHP Form Required Fields"
group: "PHP"
sorts: 76
terms: "programming"
owner: Sarah Nabila Ramadhanti
description: "Documentation for PHP form required field validation, error message variables, empty() and trim() checks, and displaying error indicators in HTML forms."
---

## General
Validasi kolom wajib (*required fields*) pada formulir PHP memastikan data penting seperti **Name**, **E-mail**, dan **Gender** tidak kosong saat dikirimkan, sekaligus menampilkan pesan kesalahan yang relevan jika belum diisi. Kolom **Website** dan **Comment** bersifat opsional, namun tetap diperiksa keberadaannya sebelum dibersihkan dengan `trim()`.

## Attribute
Berikut adalah atribut, variabel, dan fungsi utama yang terdokumentasi pada halaman PHP Form Required:
- **`$_SERVER["REQUEST_METHOD"]`**: Memastikan pemrosesan hanya berjalan ketika metode pengiriman adalah `"POST"`
- **`$_POST`**: Array superglobal untuk membaca nilai input yang dikirim dari formulir
- **`empty()` & `trim()`**: Memeriksa apakah nilai input kosong setelah spasi di awal/akhir dihapus
- **Variabel Error (`$nameErr`, `$emailErr`, `$genderErr`, `$websiteErr`)**: Menyimpan pesan kesalahan validasi per kolom
- **`htmlspecialchars()`**: Mengamankan output `$_SERVER["PHP_SELF"]` pada atribut `action` formulir
- **`method="post"`, `rows`, `cols`, `type="radio"`, `value`**: Atribut HTML untuk struktur formulir, textarea, dan pilihan gender

## Example
Berikut adalah 5 variasi potongan kode yang diambil dari dokumentasi PHP Form Required di W3Schools:

### Code snippet 1
Inisialisasi variabel error dan variabel data formulir ke string kosong.

```php
$nameErr = $emailErr = $genderErr = $websiteErr = "";
$name = $email = $gender = $comment = $website = "";
```

### Code snippet 2
Validasi kolom wajib `name` dan `email` menggunakan `empty(trim($_POST[...]))` pada request `POST`.

```php
if ($_SERVER["REQUEST_METHOD"] == "POST") {
  if (empty(trim($_POST["name"]))) {
    $nameErr = "Name is required";
  } else {
    $name = trim($_POST["name"]);
  }

  if (empty(trim($_POST["email"]))) {
    $emailErr = "Email is required";
  } else {
    $email = trim($_POST["email"]);
  }
}
```

### Code snippet 3
Penanganan kolom opsional `website` dan `comment` serta kolom wajib `gender`.

```php
if (empty($_POST["website"])) {
  $website = "";
} else {
  $website = trim($_POST["website"]);
}

if (empty($_POST["comment"])) {
  $comment = "";
} else {
  $comment = trim($_POST["comment"]);
}

if (empty($_POST["gender"])) {
  $genderErr = "Gender is required";
} else {
  $gender = trim($_POST["gender"]);
}
```

### Code snippet 4
Formulir HTML dengan `action` yang diamankan `htmlspecialchars($_SERVER["PHP_SELF"])` serta indikator error pada `name`, `email`, dan `website`.

```php
<form method="post" action="<?php echo htmlspecialchars($_SERVER["PHP_SELF"]);?>">
  Name: <input type="text" name="name">
  <span class="error">* <?php echo $nameErr;?></span>
  <br><br>
  E-mail: <input type="text" name="email">
  <span class="error">* <?php echo $emailErr;?></span>
  <br><br>
  Website: <input type="text" name="website">
  <span class="error"><?php echo $websiteErr;?></span>
  <br><br>
</form>
```

### Code snippet 5
Kolom `comment` (`<textarea>`), pilihan radio `gender`, dan tombol submit di dalam formulir PHP.

```php
Comment: <textarea name="comment" rows="5" cols="40"></textarea>
<br><br>
Gender:
<input type="radio" name="gender" value="female">Female
<input type="radio" name="gender" value="male">Male
<input type="radio" name="gender" value="other">Other
<span class="error">* <?php echo $genderErr;?></span>
<br><br>
<input type="submit" name="submit" value="Submit">
```

## Security and Privacy
Penggunaan `htmlspecialchars($_SERVER["PHP_SELF"])` pada atribut `action` membantu mitigasi serangan *Cross-Site Scripting* (XSS) berbasis URL formulir. Validasi sisi server tetap wajib dilakukan meskipun formulir memiliki aturan format di sisi klien, dan nilai `$_POST` harus dibersihkan serta divalidasi lebih lanjut (seperti format email, URL, dan karakter huruf/spasi) sebelum disimpan atau ditampilkan.  ## Technical Summary Skrip mengecek `$_SERVER["REQUEST_METHOD"] == "POST"` sebelum mengevaluasi tiap field menggunakan `empty()` dan `trim()`. Kolom wajib (`name`, `email`, `gender`) mengisi variabel `*Err` saat kosong, sedangkan kolom opsional (`website`, `comment`) diset ke `""` bila tidak diisi.

## Spesifications
- **Bahasa**: PHP & HTML5
- **Metode HTTP**: POST
- **Kolom Wajib**: Name, E-mail, Gender
- **Kolom Opsional**: Website (validasi URL lanjutan), Comment (`<textarea>`)

## Compability
Berikut adalah kompatibilitas implementasi validasi kolom wajib PHP dengan teknologi terkait:

| Teknologi / Komponen | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| PHP Server Runtime | Kompatibel | Mendukung `$_SERVER`, `$_POST`, `empty()`, `trim()`, dan `htmlspecialchars()` |
| HTML5 Form Elements (`input`, `textarea`, `radio`, `submit`) | Kompatibel | Dapat mengirim data ke skrip PHP melalui metode `POST` |
| Validasi Format Lanjutan (Regex / Email / URL) | Kompatibel Bersyarat | Memerlukan aturan tambahan di luar pengecekan kosong/spasi |

## Reference
- W3Schools. (n.d.). *PHP Form Required*. W3Schools Online Web Tutorials. https://www.w3schools.com/php/php_form_required.asp
- The PHP Group. (n.d.). *PHP Manual: htmlspecialchars*. https://www.php.net/manual/en/function.htmlspecialchars.php
