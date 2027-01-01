---
date: 2026-12-28T22:48:00+07:00
title: "PHP Superglobals"
group: "PHP Dasar"
sorts: 66
terms: "programming"
owner: Sinta Nurjannah 
description: "A simple and practical guide to superglobal variables in PHP complete with code examples and output.."
---

## General
Di PHP, ada beberapa variabel bawaan yang sifatnya spesial dan disebut **Superglobals**. Kelebihannya adalah variabel ini selalu tersedia dan bisa langsung kamu panggil dari mana saja di dalam script—mau di dalam *function*, *class*, atau file utama—tanpa perlu menuliskan kata kunci `global` terlebih dahulu. 

Sederhananya, superglobals ini adalah tempat PHP menyimpan data-data penting seperti informasi server, input dari form, data sesi pengguna, hingga cookie.

## Attribute
Berikut adalah daftar variabel superglobal yang paling sering dipakai di PHP:

- `$GLOBALS`: Menyimpan semua variabel yang ada di *global scope*.
- `$_SERVER`: Berisi informasi tentang header, path, dan lokasi script yang sedang berjalan.
- `$_REQUEST`: Menampung data yang dikirim dari form HTML (baik metode GET, POST, maupun COOKIE).
- `$_POST`: Khusus menampung data yang dikirim dari form menggunakan metode HTTP POST.
- `$_GET`: Khusus menampung data yang dikirim lewat parameter URL (metode HTTP GET).
- `$_FILES`: Mengelola file yang di-upload pengguna melalui form.
- `$_ENV`: Menyimpan variabel lingkungan (*environment variables*) dari server.
- `$_COOKIE`: Menyimpan data kecil yang dititipkan di browser pengguna.
- `$_SESSION`: Menyimpan informasi pengguna sementara di server yang bisa dipakai di banyak halaman sekaligus.

## Example

### Contoh 1: Menggunakan `$GLOBALS`
Dipakai saat kamu ingin mengambil variabel di luar fungsi untuk diolah di dalam fungsi.
```php
<?php
$harga = 50000;
$jumlah = 2;

function hitungTotal() {
    $GLOBALS['total'] = $GLOBALS['harga'] * $GLOBALS['jumlah'];
}

hitungTotal();
echo "Total belanja: Rp " . $total;
?>
```
**Output:**
```text
Total belanja: Rp 100000
```

### Contoh 2: Menggunakan `$_SERVER`
Berguna untuk mengetahui alamat file yang sedang dibuka atau nama server tempat kode berjalan.
```php
<?php
echo "File yang sedang dibuka: " . $_SERVER['PHP_SELF'] . "\n";
echo "Nama Host Server: " . $_SERVER['SERVER_NAME'] . "\n";
echo "Metode Request: " . $_SERVER['REQUEST_METHOD'];
?>
```
**Output:**
```text
File yang sedang dibuka: /belajar/index.php
Nama Host Server: localhost
Metode Request: GET
```

### Contoh 3: 
Menggunakan `$_GET`
Misalkan pengguna membuka halaman dengan URL: `http://localhost/halo.php?nama=Budi&kota=Jakarta`.
```php
<?php
if (isset($_GET['nama']) && isset($_GET['kota'])) {
    $nama = htmlspecialchars($_GET['nama']);
    $kota = htmlspecialchars($_GET['kota']);
    echo "Halo $nama, salam hangat untuk warga $kota!";
}
?>
```
**Output:**
```text
Halo Budi, salam hangat untuk warga Jakarta!
```

### Contoh 4: 
Menggunakan `$_POST`
Biasanya dipakai untuk memproses form login atau kirim pesan agar datanya tidak terlihat di URL.
```php
<form method="post" action="">
  Username: <input type="text" name="username">
  <input type="submit" value="Kirim">
</form>

<?php
if ($_SERVER["REQUEST_METHOD"] == "POST") {
    $user = htmlspecialchars($_POST['username']);
    if (!empty($user)) {
        echo "Selamat datang kembali, $user!";
    } else {
        echo "Username tidak boleh kosong.";
    }
}
?>
```
**Output (jika form diisi "Siti" lalu klik Kirim):**
```text
Selamat datang kembali, Siti!
```

### Contoh 5:
Menggunakan `$_SESSION`
Dipakai untuk menyimpan status login pengguna agar tetap dikenali saat pindah ke halaman lain.

```php
<?php
session_start();

// Menyimpan data ke session
$_SESSION["user_login"] = "Andi";
$_SESSION["role"] = "Admin";

echo "Pengguna aktif: " . $_SESSION["user_login"] . " (" . $_SESSION["role"] . ")";
?>
```
**Output:**
```text
Pengguna aktif: Andi (Admin)
```

## Security and Privacy
Karena superglobals menerima data langsung dari luar (pengguna atau browser), ada beberapa hal penting soal keamanan yang tidak boleh disepelekan:

1. **Jangan Pernah Percaya Input Pengguna:** Data dari `$_GET`, `$_POST`, `$_REQUEST`, dan `$_COOKIE` bisa dimanipulasi oleh siapa saja. Selalu validasi dan bersihkan datanya sebelum ditampilkan ke layar atau dimasukkan ke database.
2. **Cegah Serangan XSS:** Gunakan fungsi seperti `htmlspecialchars()` saat mencetak ulang data dari pengguna ke halaman HTML agar skrip berbahaya tidak ikut tereksekusi.
3. **Lindungi Session dan Cookie:** Aktifkan pengaturan `HttpOnly` dan `Secure` pada cookie agar tidak mudah dicuri lewat JavaScript atau jaringan yang tidak terenkripsi (non-HTTPS).

## Technical Summary
Secara teknis, semua variabel superglobal di PHP berbentuk **Associative Array** (array dengan *key* berupa teks/string). Variabel ini dibuat secara otomatis oleh interpreter PHP pada setiap awal siklus *request* HTTP sebelum baris kode pertama milikmu dijalankan. Sifatnya yang *superglobal* berarti PHP tidak membatasi ruang lingkup (*scope*) variabel ini di dalam *symbol table* lokal maupun global.

## Spesifications
- **Tipe Data:** Associative Array
- **Scope:** Global (tersedia di semua *scope* tanpa deklarasi tambahan)
- **Case Sensitivity:** Ya, penulisan nama variabel wajib menggunakan huruf kapital semua (misal: `$_POST`, bukan `$_post`).
- **Siklus Hidup:** Dibuat otomatis saat *request* masuk dan dihancurkan saat script selesai dieksekusi (kecuali data yang disimpan di `$_SESSION` atau `$_COOKIE`).

## Compability
| Variabel Superglobal | PHP 4.1.0+ | PHP 5.x | PHP 7.x | PHP 8.x |
| :--- | :---: | :---: | :---: | :---: |
| `$GLOBALS` | Didukung | Didukung | Didukung | Didukung |
| `$_SERVER` | Didukung | Didukung | Didukung | Didukung |
| `$_GET` | Didukung | Didukung | Didukung | Didukung |
| `$_POST` | Didukung | Didukung | Didukung | Didukung |
| `$_FILES` | Didukung | Didukung | Didukung | Didukung |
| `$_COOKIE` | Didukung | Didukung | Didukung | Didukung |
| `$_SESSION` | Didukung | Didukung | Didukung | Didukung |
| `$_REQUEST` | Didukung | Didukung | Didukung | Didukung |
| `$_ENV` | Didukung | Didukung | Didukung | Didukung |

*(Catatan: Pada PHP 8.1 ke atas, beberapa pembatasan ketat diterapkan pada penulisan `$GLOBALS` secara keseluruhan, namun akses per elemen array tetap berjalan normal).*

## Reference
- W3Schools. (2026). *PHP Global Variables - Superglobals*. Diakses pada 28 Desember 2026 https://www.w3schools.com/php/php_superglobals.asp