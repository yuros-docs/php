---
date: 2026-12-28T18:55:00+07:00
title: "PHP $_SERVER Superglobal"
group: "PHP"
sorts: 64
terms: "programing"
owner: Aisha Kamila
description: "Comprehensive documentation on the $_SERVER superglobal variable in PHP, which stores web server information such as headers, paths, and script locations."
---

## General
Variabel superglobal **`$_SERVER`** pada PHP menyimpan berbagai informasi mengenai *web server*, termasuk *headers*, *paths*, dan lokasi skrip yang sedang dijalankan. Sebagai *superglobal*, `$_SERVER` merupakan variabel bawaan PHP yang selalu dapat diakses dari semua *scope* (lingkup) kode. Perlu dicatat bahwa entri di dalam `$_SERVER` dibuat oleh *web server*, sehingga tidak ada jaminan bahwa setiap entri selalu tersedia di semua jenis server atau lingkungan yang berbeda[cite: 23].

## Attribute
Berikut adalah daftar elemen/kunci penting yang umum terdapat di dalam `$_SERVER`:
- `$_SERVER['PHP_SELF']`: Mengembalikan nama file dari skrip yang sedang dieksekusi.
- `$_SERVER['GATEWAY_INTERFACE']`: Mengembalikan versi *Common Gateway Interface* (CGI) yang digunakan server.
- `$_SERVER['SERVER_ADDR']`: Mengembalikan alamat IP dari server *host*.
- `$_SERVER['SERVER_NAME']`: Mengembalikan nama server *host* (misalnya `www.w3schools.com`).
- `$_SERVER['SERVER_SOFTWARE']`: Mengembalikan string identifikasi server (misalnya `Apache/2.2.24`).
- `$_SERVER['SERVER_PROTOCOL']`: Mengembalikan nama dan revisi protokol informasi (misalnya `HTTP/1.1`).
- `$_SERVER['REQUEST_METHOD']`: Mengembalikan metode permintaan HTTP yang digunakan untuk mengakses halaman (misalnya `POST`).
- `$_SERVER['REQUEST_TIME']`: Mengembalikan *timestamp* saat dimulainya permintaan (misalnya `1377687496`).
- `$_SERVER['QUERY_STRING']`: Mengembalikan *query string* apabila halaman diakses melalui *query string*.
- `$_SERVER['HTTP_ACCEPT']`: Mengembalikan *header* `Accept` dari permintaan saat ini.
- `$_SERVER['HTTP_ACCEPT_CHARSET']`: Mengembalikan *header* `Accept_Charset` dari permintaan saat ini (misalnya `utf-8,ISO-8859-1`).
- `$_SERVER['HTTP_HOST']`: Mengembalikan *header* `Host` dari permintaan saat ini.
- `$_SERVER['HTTP_REFERER']`: Mengembalikan URL lengkap dari halaman sebelumnya/perujuk (tidak sepenuhnya andal karena tidak semua *user-agent* mendukungnya).
- `$_SERVER['HTTPS']`: Menunjukkan apakah skrip diminta melalui protokol HTTP yang aman (HTTPS).
- `$_SERVER['REMOTE_ADDR']`: Mengembalikan alamat IP tempat pengguna melihat halaman saat ini.
- `$_SERVER['REMOTE_HOST']`: Mengembalikan nama *host* tempat pengguna melihat halaman saat ini.
- `$_SERVER['REMOTE_PORT']`: Mengembalikan *port* yang digunakan di mesin pengguna untuk berkomunikasi dengan *web server*.
- `$_SERVER['SCRIPT_FILENAME']`: Mengembalikan *path* absolut dari skrip yang sedang dieksekusi.
- `$_SERVER['SERVER_ADMIN']`: Mengembalikan nilai direktif `SERVER_ADMIN` pada file konfigurasi *web server*.
- `$_SERVER['SERVER_PORT']`: Mengembalikan *port* pada mesin server yang digunakan untuk komunikasi (misalnya `80`).
- `$_SERVER['SERVER_SIGNATURE']`: Mengembalikan versi server dan nama *virtual host* yang ditambahkan pada halaman buatan server.
- `$_SERVER['PATH_TRANSLATED']`: Mengembalikan *path* berbasis sistem file menuju skrip saat ini.
- `$_SERVER['SCRIPT_NAME']`: Mengembalikan *path* dari skrip saat ini.
- `$_SERVER['SCRIPT_URI']`: Mengembalikan URI dari halaman saat ini[cite: 23].

## Example

### code snipet 1
**Menampilkan Informasi Dasar Server dan Skrip**
```php
<?php
echo $_SERVER['PHP_SELF'] . "<br>";
echo $_SERVER['SERVER_NAME'] . "<br>";
echo $_SERVER['HTTP_HOST'] . "<br>";
echo $_SERVER['HTTP_REFERER'] . "<br>";
echo $_SERVER['HTTP_USER_AGENT'] . "<br>";
echo $_SERVER['SCRIPT_NAME'];
?>
```

### code snipet 2
**Mengecek Metode Request (`REQUEST_METHOD`) pada Formulir**
```php
<?php
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
  echo "Permintaan dikirim menggunakan metode POST.";
} else {
  echo "Halaman diakses menggunakan metode: " . $_SERVER['REQUEST_METHOD'];
}
?>
```

### code snipet 3
**Memeriksa Keamanan Protokol (`HTTPS`) dan Alamat IP Pengunjung (`REMOTE_ADDR`)**
```php
<?php
$protocol = (!empty($_SERVER['HTTPS']) && $_SERVER['HTTPS'] !== 'off') ? "HTTPS" : "HTTP";
$userIp = $_SERVER['REMOTE_ADDR'];

echo "Protokol: " . $protocol . "<br>";
echo "IP Pengunjung: " . $userIp;
?>
```

### code snipet 4
**Menampilkan Detail Perangkat Lunak Server dan Port**
```php
<?php
echo "Server Software: " . $_SERVER['SERVER_SOFTWARE'] . "<br>";
echo "Server Protocol: " . $_SERVER['SERVER_PROTOCOL'] . "<br>";
echo "Server Port: " . $_SERVER['SERVER_PORT'];
?>
```

### code snipet 5
**Menggunakan `PHP_SELF` Secara Aman di Form Action dengan `htmlspecialchars()`**
```php
<form method="post" action="<?php echo htmlspecialchars($_SERVER['PHP_SELF']); ?>">
  <label for="nama">Nama:</label>
  <input type="text" id="nama" name="nama">
  <button type="submit">Kirim</button>
</form>
```

## Security and Privacy
- **Waspada XSS pada `PHP_SELF`**: Nilai `$_SERVER['PHP_SELF']` dapat dimanipulasi melalui URL oleh penyerang untuk menyisipkan skrip berbahaya (*Cross-Site Scripting* / XSS). Selalu bungkus dengan `htmlspecialchars()` jika ditampilkan ke HTML[cite: 23].
- **Jangan Percaya Sepenuhnya pada Header Klien**: Elemen seperti `HTTP_REFERER` atau `HTTP_USER_AGENT` berasal dari sisi klien (*user-agent*) sehingga mudah dipalsukan atau tidak tersedia; hindari menjadikannya satu-satunya dasar autentikasi atau otorisasi[cite: 23].
- **Privasi Informasi Server**: Hindari menampilkan `SERVER_SOFTWARE`, `SERVER_SIGNATURE`, `SCRIPT_FILENAME`, atau `SERVER_ADMIN` secara terbuka kepada publik pada halaman error agar tidak memudahkan penyerang memetakan celah keamanan server[cite: 23].

## Technical Summary
`$_SERVER` adalah *associative array* bawaan PHP yang diisi secara otomatis oleh *web server* saat sebuah permintaan HTTP diterima. Karena bersifat *superglobal*, variabel ini tersedia langsung di dalam fungsi, kelas, maupun file utama tanpa memerlukan kata kunci `global`. Ketersediaan masing-masing indeks di dalam `$_SERVER` sangat bergantung pada konfigurasi *web server* (seperti Apache, Nginx, atau IIS) dan antarmuka CGI yang digunakan[cite: 23].

## Spesifications
- **Bahasa Pemrograman**: PHP (Server-side Scripting)
- **Tipe Data**: *Associative Array* (Superglobal)
- **Lingkup Akses**: Global di seluruh *scope* tanpa deklarasi tambahan
- **Sumber Data**: Dihasilkan oleh *web server* (Headers, Paths, Script Locations)[cite: 23]

## Compability

| Teknologi / Lingkungan | Tingkat Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Apache HTTP Server** | Penuh (100%) | Mendukung hampir seluruh entri standar `$_SERVER` termasuk `SERVER_SIGNATURE` dan `SCRIPT_URI`. \vert{} \vert{} **Nginx / IIS** \vert{} Parsial – Tinggi \vert{} Beberapa entri tertentu mungkin berbeda nama atau tidak tersedia secara bawaan tergantung konfigurasi. \vert{} \vert{} **PHP CLI (Command Line)** \vert{} Terbatas \vert{} Entri terkait HTTP (seperti `HTTP_HOST`, `REQUEST_METHOD`, `REMOTE_ADDR`) tidak tersedia di mode CLI. \vert{} \vert{} **Semua Versi PHP Modern** \vert{} Penuh (100\%) \vert{} `$_SERVER` merupakan variabel *superglobal* standar sejak PHP 4.1.0 ke atas. |

## Reference
- PHP Group. (n.d.). *$_SERVER - Manual*. PHP Documentation. https://www.php.net/manual/en/reserved.variables.server.php
- W3Schools. (n.d.). *PHP $_SERVER Superglobal*. W3Schools Online Web Tutorials. https://www.w3schools.com/php/php_superglobals_server.asp
