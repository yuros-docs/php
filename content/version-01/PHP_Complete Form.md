---
date: 2026-12-27T16:30:00+07:00
title: "PHP Form Complete"
group: "PHP"
sorts: 74
terms: "programing"
owner: Rio Surya Saputra
description: "Form PHP lengkap dengan validasi"
---

## General
Halaman ini menggabungkan seluruh materi form: menampilkan form, memvalidasi isian, memberi pesan kesalahan, dan **mempertahankan isian** setelah tombol kirim ditekan.

- Data dikirim dengan `method="post"` dan dibaca lewat `$_POST`.
- Input dibersihkan dengan `trim()`, `stripslashes()`, dan `htmlspecialchars()` untuk mencegah penyisipan skrip (XSS).
- Kolom wajib diperiksa dengan `empty()`; email dengan `filter_var()`; nama dengan `preg_match()`.
- Nilai ditampilkan kembali lewat atribut `value`, isi `<textarea>`, atau `checked` pada radio button.

Contoh form lengkap:

```php
<?php
$nama = $pesan = "";
if ($_SERVER["REQUEST_METHOD"] == "POST") {
    $nama = htmlspecialchars(trim($_POST["nama"] ?? ""));
    if (empty($nama)) $pesan = "Nama wajib diisi";
}
?>
<form method="post" action="<?php echo htmlspecialchars($_SERVER["PHP_SELF"]); ?>">
  Nama: <input type="text" name="nama" value="<?php echo $nama; ?>">
  <span><?php echo $pesan; ?></span>
  <input type="submit" value="Kirim">
</form>
```

> Pada lima contoh berikut, data `$_POST` diisi manual agar bisa dijalankan tanpa browser.

## Attribute
- `method="post"`
- `$_POST`, `$_SERVER`
- `htmlspecialchars()`, `trim()`
- `filter_var()`, `preg_match()`

## Example
### code snipet 1: Validasi kolom wajib

```php
<?php
$_POST = ["nama" => ""];
echo empty($_POST["nama"]) ? "Nama wajib diisi" : $_POST["nama"];
```

**Output:**

```text
Nama wajib diisi
```

### code snipet 2: Membersihkan input

```php
<?php
$_POST = ["nama" => "  <b>Rio</b>  "];
echo htmlspecialchars(trim($_POST["nama"]));
```

**Output:**

```text
&lt;b&gt;Rio&lt;/b&gt;
```

### code snipet 3: Validasi nama

```php
<?php
$_POST = ["nama" => "Rio123"];
echo preg_match("/^[a-zA-Z-' ]*$/", $_POST["nama"]) ? "Nama valid" : "Hanya huruf dan spasi";
```

**Output:**

```text
Hanya huruf dan spasi
```

### code snipet 4: Validasi email

```php
<?php
$_POST = ["email" => "rio@contoh"];
echo filter_var($_POST["email"], FILTER_VALIDATE_EMAIL) ? "Email valid" : "Format email salah";
```

**Output:**

```text
Format email salah
```

### code snipet 5: Mempertahankan pilihan radio button

```php
<?php
$_POST = ["gender" => "pria"];
foreach (["wanita", "pria"] as $g) {
    $cek = ($_POST["gender"] ?? "") === $g ? " checked" : "";
    echo "<input type=\"radio\" name=\"gender\" value=\"$g\"$cek>\n";
}
```

**Output:**

```text
<input type="radio" name="gender" value="wanita">
<input type="radio" name="gender" value="pria" checked>
```

## Security and Privacy
Validasi di server, cegah XSS dengan escaping, pakai token CSRF dan HTTPS. Kumpulkan data pribadi seperlunya.

## Technical Summary
Form mengirim ke halamannya sendiri dan mempertahankan isian.

## Spesifications
PHP di web server, dengan HTML.

## Compability
| Teknologi | Dukungan / padanan |
|---|---|
| HTML | form dan input |
| Apache atau Nginx | menjalankan PHP |
| MySQL | penyimpanan data |
| JavaScript | validasi tambahan di browser |

## Reference
- W3Schools. (2026). *PHP Form Complete*. https://www.w3schools.com/php/php_form_complete.asp
