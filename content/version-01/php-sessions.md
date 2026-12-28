---
date: 2026-12-28T09:00:00+07:00
title: "PHP Sessions"
group: "PHP Advanced"
sorts: 93
terms: "programing"
owner: Leon Razan Armani
description: "Complete guide to PHP Sessions covering starting, retrieving, modifying, and destroying sessions, PHPSESSID mechanics, comparison with cookies, and 5 verified PHP code examples."
---

## General

**Variabel sesi (*session variables*)** menyimpan informasi mengenai satu pengguna tertentu yang dapat diakses di seluruh halaman dalam satu aplikasi web. Karena protokol HTTP bersifat *stateless* (server tidak mengingat pengguna antar halaman), *session* mengatasi kendala tersebut untuk fitur seperti *login* pengguna dan keranjang belanja. Secara bawaan, variabel sesi bertahan sampai pengguna menutup browser; untuk penyimpanan permanen, gunakan basis data.

### Memulai Sesi dan Menetapkan Variabel (`test.php`)

Sesi dimulai dengan `session_start()`, yang **wajib dipanggil di paling awal setiap skrip PHP sebelum output HTML atau spasi kosong apa pun**:

```php
<?php
// Memulai sesi
session_start();
?>

<!DOCTYPE html>
<html>
<body>

<?php
$_SESSION["favcolor"] = "green";
$_SESSION["favanimal"] = "cat";
echo "Session variables are set.";
?>

</body>
</html>
```

### Mengambil Nilai & Cara Kerja `PHPSESSID` (`test2.php`)

Di halaman lain, panggil `session_start()` kembali untuk melanjutkan sesi dan mengakses `$_SESSION` (atau menampilkan seluruh isinya memakai `print_r($_SESSION)`):

```php
<?php
session_start();
?>
<!DOCTYPE html>
<html>
<body>
<?php
if (isset($_SESSION["favcolor"])) {
  echo "Favorite color is " . $_SESSION["favcolor"] . ".<br>";
  echo "Favorite animal is " . $_SESSION["favanimal"] . ".";
} else {
  echo "No session data found.";
}
?>
</body>
</html>
```

Ketika `session_start()` dipanggil, PHP membuat ID sesi acak yang unik dan menyimpannya di browser klien dalam *cookie* bernama **`PHPSESSID`**, sedangkan **data sesi** sebenarnya disimpan secara aman di sisi server (umumnya dalam file sementara). Di pemuatan halaman berikutnya, server membaca `PHPSESSID` dari *cookie* untuk memuat ulang data ke superglobal `$_SESSION`.

### Mengubah dan Menghancurkan Sesi (`logout.php`)

- **Mengubah variabel sesi:** Cukup timpa nilainya, misalnya `$_SESSION["favcolor"] = "yellow";`.
- **Menghancurkan sesi (*logout*):** Kosongkan variabel dengan `session_unset()` lalu hancurkan sesi dengan `session_destroy()`:
  ```php
  <?php
  session_start();
  session_unset();
  session_destroy();
  echo "You have been logged out.";
  ?>
  ```

### Latihan (Exercise)

**Soal:** Fungsi PHP apa yang digunakan untuk memulai sesi (`start_session()`, `startsession()`, atau `session_start()`)?  
**Jawaban:** **`session_start()`**.

## Attribute

### Fungsi & Superglobal Utama PHP Sessions

| Fungsi / Variabel | Deskripsi |
| :--- | :--- |
| `session_start()` | Memulai sesi baru atau melanjutkan sesi aktif (wajib sebelum output HTML) |
| `$_SESSION` | Array superglobal untuk menyimpan dan mengakses variabel sesi di seluruh *scope* |
| `unset($_SESSION["key"])` | Menghapus satu variabel sesi tertentu |
| `session_unset()` | Mengosongkan/membebaskan seluruh variabel sesi |
| `session_destroy()` | Menghancurkan seluruh data yang terkait dengan sesi saat ini di server |
| `print_r($_SESSION)` | Menampilkan seluruh daftar pasangan kunci-nilai yang tersimpan di sesi |

### Perbandingan PHP Sessions vs. Cookies

| Session | Cookies |
| :--- | :--- |
| Data disimpan di server | Data disimpan di browser |
| Kedaluwarsa saat browser ditutup atau setelah pengguna tidak aktif beberapa waktu | Dapat memiliki masa kedaluwarsa yang panjang |
| Lebih aman karena data tidak disimpan di browser | Kurang aman karena data disimpan di browser |
| Lebih efisien karena tidak mengirim ulang seluruh data di tiap permintaan | Kurang efisien karena data ikut dikirim pada setiap *request* |

## Example

### code snipet 1

**Memulai Sesi dan Menyimpan Data Login di `$_SESSION`**

```php
<?php
session_start();

$_SESSION["username"] = "leon28";
$_SESSION["role"] = "Mahasiswa";

if (isset($_SESSION["username"])) {
  echo "Sesi aktif untuk: " . $_SESSION["username"] . "\n";
  echo "Peran pengguna  : " . $_SESSION["role"] . "\n";
}
?>
```

Output:
```text
Sesi aktif untuk: leon28
Peran pengguna  : Mahasiswa
```

### code snipet 2

**Menampilkan Seluruh Isi Variabel Sesi dengan `print_r($_SESSION)`**

```php
<?php
session_start();

$_SESSION["nama"] = "Leon Razan";
$_SESSION["kelas"] = "A";
$_SESSION["topik"] = "PHP Sessions";

echo "Isi seluruh \$_SESSION:\n";
print_r($_SESSION);
?>
```

Output:
```text
Isi seluruh $_SESSION:
Array
(
    [nama] => Leon Razan
    [kelas] => A
    [topik] => PHP Sessions
)
```

### code snipet 3

**Memodifikasi Variabel Sesi yang Sudah Ada**

```php
<?php
session_start();

$_SESSION["tema"] = "terang";
$_SESSION["kunjungan"] = 1;
echo "Sebelum ubah -> Tema: " . $_SESSION["tema"] . ", Kunjungan: " . $_SESSION["kunjungan"] . "\n";

// Memodifikasi variabel sesi dengan menimpa nilainya
$_SESSION["tema"] = "gelap";
$_SESSION["kunjungan"] += 1;
echo "Sesudah ubah -> Tema: " . $_SESSION["tema"] . ", Kunjungan: " . $_SESSION["kunjungan"] . "\n";
?>
```

Output:
```text
Sebelum ubah -> Tema: terang, Kunjungan: 1
Sesudah ubah -> Tema: gelap, Kunjungan: 2
```

### code snipet 4

**Menghapus Satu Variabel Sesi Tertentu dengan `unset()`**

```php
<?php
session_start();

$_SESSION["produk"] = "Keyboard Mekanikal";
$_SESSION["kupon"] = "HEMAT20";
$_SESSION["jumlah"] = 2;

unset($_SESSION["kupon"]);

echo "Kupon masih ada? " . (isset($_SESSION["kupon"]) ? "Ya" : "Tidak") . "\n";
echo "Sisa data sesi:\n";
print_r($_SESSION);
?>
```

Output:
```text
Kupon masih ada? Tidak
Sisa data sesi:
Array
(
    [produk] => Keyboard Mekanikal
    [jumlah] => 2
)
```

### code snipet 5

**Mengosongkan Variabel dan Menghancurkan Sesi (*Logout*) dengan `session_unset()` & `session_destroy()`**

```php
<?php
session_start();

$_SESSION["user_id"] = 28;
$_SESSION["logged_in"] = true;
echo "Jumlah variabel sebelum logout: " . count($_SESSION) . "\n";

session_unset();
session_destroy();

echo "Jumlah variabel sesudah logout: " . count($_SESSION) . "\n";
echo "Status sesi (session_status)  : " . (session_status() === PHP_SESSION_NONE ? "Tidak aktif (dihancurkan)" : "Masih aktif") . "\n";
echo "Anda telah berhasil keluar.\n";
?>
```

Output:
```text
Jumlah variabel sebelum logout: 2
Jumlah variabel sesudah logout: 0
Status sesi (session_status)  : Tidak aktif (dihancurkan)
Anda telah berhasil keluar.
```

## Security and Privacy

- **Cegah *Session Fixation*:** Panggil `session_regenerate_id(true)` segera setelah pengguna berhasil *login* atau mengubah hak akses agar ID sesi lama tidak dapat disalahgunakan penyerang.
- **Amankan *cookie* `PHPSESSID`:** Aktifkan flag `session.cookie_httponly = 1` (mencegah pencurian lewat XSS), `session.cookie_secure = 1` (hanya lewat HTTPS), `session.cookie_samesite = Lax` atau `Strict` (mitigasi CSRF), serta `session.use_strict_mode = 1`.
- **Pembersihan penuh saat *logout*:** Selain `session_unset()` dan `session_destroy()`, hapus juga *cookie* `PHPSESSID` di browser klien dan atur batas waktu tidak aktif (*session timeout*).

## Technical Summary

Mekanisme sesi PHP memisahkan identitas sesi (ID acak `PHPSESSID` di sisi klien) dari penyimpanan payload sebenarnya di sisi server (secara bawaan berbasis file di `session.save_path`, atau dapat diarahkan ke Redis/database pada arsitektur terdistribusi). Superglobal `$_SESSION` tersedia di seluruh cakupan skrip begitu `session_start()` dijalankan sebelum *HTTP headers* dikirim.

## Spesifications

- **Standar & Ekstensi:** PHP Session Handling Extension (bagian inti PHP sejak PHP 4) dan mekanisme *HTTP State Management* (RFC 6265 untuk *cookie* `PHPSESSID`).

## Compability

| Lingkungan / Versi | Dukungan PHP Sessions | Keterangan |
| :--- | :--- | :--- |
| PHP 5.x / 7.x / 8.x | Penuh | Terpasang otomatis di inti PHP (terverifikasi pada PHP 8.3.6) |
| Browser modern (Chrome, Edge, Firefox, Safari) | Penuh | Memerlukan dukungan *cookie* untuk menyimpan `PHPSESSID` |
| Arsitektur multi-server / *load balancer* | Didukung dengan konfigurasi | Memerlukan *shared session handler* (misalnya Redis, Memcached, atau database) |

## Reference

- W3Schools. (n.d.). *PHP Sessions*. W3Schools Online Web Tutorials. https://www.w3schools.com/php/php_sessions.asp
