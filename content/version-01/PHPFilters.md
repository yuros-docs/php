---
date: 2026-12-28T23:23:00+07:00
title: "PHP Filters"
group: "PHP Dasar"
sorts: 88
terms: "programing"
owner: Sinta Nurjannah 
description: "A practical guide to data validation and sanitization using the Filter extension in PHP complete with code examples and output."
---

## General
Saat bikin aplikasi web, kita sering menerima data dari luar—entah dari form yang diisi pengguna, parameter di URL, atau data dari layanan lain. Masalahnya, data ini belum tentu aman atau sesuai dengan format yang kita inginkan. Nah, di sinilah **PHP Filters** berperan.

Ekstensi filter di PHP membantu kita melakukan dua tugas utama:
1. **Validasi (*Validate*):** Mengecek apakah data sudah sesuai format yang benar (contoh: apakah teks ini benar-benar alamat email atau angka bulat?).
2. **Sanitasi (*Sanitize*):** Membersihkan data dari karakter aneh atau tag yang tidak diinginkan (contoh: membuang tag HTML dari input komentar).

Dengan memakai fitur bawaan ini, kode kita jadi jauh lebih rapi dibandingkan harus menulis *regex* panjang secara manual.

## Attribute
Beberapa fungsi dan konstanta filter bawaan PHP yang paling sering dipakai sehari-hari antara lain:

- `filter_list()`: Menampilkan daftar semua nama filter yang didukung oleh versi PHP yang sedang berjalan.
- `filter_var($variable, $filter, $options)`: Fungsi utama untuk memvalidasi atau membersihkan satu variabel.
- `FILTER_VALIDATE_INT`: Memastikan data berupa bilangan bulat (*integer*).
- `FILTER_VALIDATE_IP`: Memastikan data berupa alamat IP yang valid.
- `FILTER_SANITIZE_EMAIL`: Menghapus karakter ilegal dari alamat email.
- `FILTER_VALIDATE_EMAIL`: Mengecek apakah format alamat email sudah benar.
- `FILTER_SANITIZE_URL`: Menghapus karakter ilegal dari URL.
- `FILTER_VALIDATE_URL`: Mengecek apakah format URL sudah valid.

## Example

### Contoh 1: Melihat Daftar Filter dengan `filter_list()`

Jika penasaran filter apa saja yang tersedia di server PHP kamu, fungsi ini bisa langsung menampilkannya.
```php
<?php
$daftar = filter_list();
echo "Total filter tersedia: " . count($daftar) . "\n";
echo "Contoh 3 filter pertama: " . $daftar[0] . ", " . $daftar[1] . ", " . $daftar[2];
?>
```

**Output:**
```text
Total filter tersedia: 21
Contoh 3 filter pertama: int, boolean, float
```

### Contoh 2: Validasi Angka Bulat (`FILTER_VALIDATE_INT`)
Dipakai saat menerima input umur atau jumlah barang. Perlu hati-hati dengan angka `0` karena di PHP `0` bisa dianggap `false` jika pengecekannya kurang teliti.

```php
<?php
$stok = 0;

if (filter_var($stok, FILTER_VALIDATE_INT) === 0 || !filter_var($stok, FILTER_VALIDATE_INT) === false) {
    echo "Nilai $stok adalah integer yang valid.";
} else {
    echo "Nilai $stok bukan integer.";
}
?>
```

**Output:**
```text
Nilai 0 adalah integer yang valid.
```

### Contoh 3: Validasi Alamat IP (`FILTER_VALIDATE_IP`)
Berguna saat memverifikasi apakah alamat IP pengunjung atau konfigurasi server sudah benar.
```php
<?php
$ip = "192.168.1.10";

if (!filter_var($ip, FILTER_VALIDATE_IP) === false) {
    echo "$ip adalah alamat IP yang valid.";
} else {
    echo "$ip bukan alamat IP yang valid.";
}
?>
```

**Output:**
```text
192.168.1.10 adalah alamat IP yang valid.
```

### Contoh 4: Sanitasi dan Validasi Email
Kasus paling umum di form pendaftaran: bersihkan dulu karakter ilegalnya, baru cek apakah formatnya valid.
```php
<?php
$email = "budi@example.com";

// Bersihkan karakter ilegal
$email = filter_var($email, FILTER_SANITIZE_EMAIL);

// Validasi format email
if (!filter_var($email, FILTER_VALIDATE_EMAIL) === false) {
    echo "$email adalah alamat email yang valid.";
} else {
    echo "$email bukan alamat email yang valid.";
}
?>
```

**Output:**
```text
budi@example.com adalah alamat email yang valid.
```

### Contoh 5: Sanitasi dan Validasi URL
Dipakai saat pengguna memasukkan tautan website atau profil media sosial.
```php
<?php
$url = "https://www.contohwebsite.com";

// Bersihkan URL dari karakter ilegal
$url = filter_var($url, FILTER_SANITIZE_URL);

// Cek kevalidan URL
if (!filter_var($url, FILTER_VALIDATE_URL) === false) {
    echo "$url adalah URL yang valid.";
} else {
    echo "$url bukan URL yang valid.";
}
?>
```

**Output:**
```text
https://www.contohwebsite.com adalah URL yang valid.
```

## Security and Privacy
- **Pertahanan Lapis Pertama:** Memvalidasi dan membersihkan data sebelum diproses sangat efektif mengurangi risiko serangan seperti *SQL Injection* dan *Cross-Site Scripting* (XSS).
- **Validasi Sisi Server Wajib:** Meskipun di form HTML sudah dipasang `type="email"` atau `required`, filter di sisi PHP tetap wajib ada karena validasi di browser sangat mudah dilewati oleh pengguna.
- **Hindari `FILTER_SANITIZE_STRING`:** Pada PHP 8.1 ke atas, konstanta ini sudah usang (*deprecated*). Untuk mengamankan teks biasa sebelum ditampilkan ke halaman HTML, gunakan `htmlspecialchars()`.

## Technical Summary
Ekstensi Filter di PHP ditulis menggunakan bahasa C di dalam inti (*core*) PHP sehingga eksekusinya cepat dan ringan. Ekstensi ini menyediakan fungsi untuk mengambil input langsung dari sumber eksternal (seperti `filter_input()` untuk `$_GET` atau `$_POST`) maupun memproses variabel yang sudah ada di memori (`filter_var()`).

## Spesifications
* **Nama Ekstensi:** `ext-filter` (aktif secara default sejak PHP 5.2.0)
* **Nilai Kembalian (*Return Value*):** Mengembalikan data yang sudah difilter jika berhasil, atau `false` jika validasi gagal.
* **Opsi Tambahan:** Mendukung parameter ketiga berupa *flags* (misalnya `FILTER_FLAG_IPV4`) atau array *options* (misalnya batas `min_range` dan `max_range` untuk angka).

## Compability
Tabel berikut menunjukkan dukungan dan perubahan fitur filter di berbagai versi PHP:
| Fitur / Fungsi | PHP 5.2+ | PHP 7.x | PHP 8.0 | PHP 8.1+ |
| :--- | :--- | :--- | :--- | :--- |
| `filter_var()` | Didukung | Didukung | Didukung | Didukung |
| `filter_list()` | Didukung | Didukung | Didukung | Didukung |
| `FILTER_VALIDATE_INT` | Didukung | Didukung | Didukung | Didukung |
| `FILTER_VALIDATE_EMAIL` | Didukung | Didukung | Didukung | Didukung |
| `FILTER_VALIDATE_IP` | Didukung | Didukung | Didukung | Didukung |
| `FILTER_VALIDATE_URL` | Didukung | Didukung | Didukung | Didukung |
| `FILTER_SANITIZE_STRING` | Didukung | Didukung | Didukung | *Deprecated* (Usang) |

## Reference
- W3Schools. (2026). *PHP Filters*. Diakses pada 28 Desember 2026 dari https://www.w3schools.com/php/php_filter.asp