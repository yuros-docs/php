---
date: 2026-12-29T20:18:00+07:00
title: "Fungsi Matematika PHP (PHP Math Functions)"
group: "PHP"
sorts: 1
terms: "PHP, Math Functions, pi, min, max, abs, sqrt, round, rand, matematika"
owner: "Maulana Malik Ibrahim"
description: "Documentation on PHP's built-in mathematical functions for calculating numerical values, finding minimum and maximum values, rounding numbers, and generating random numbers."
---

# Fungsi Matematika PHP (*PHP Math Functions*)

PHP menyediakan berbagai fungsi matematika bawaan yang dapat digunakan untuk melakukan operasi numerik. Fungsi-fungsi ini membantu programmer menghitung nilai matematika, mencari angka terkecil dan terbesar, menghitung akar kuadrat, membulatkan angka, serta menghasilkan bilangan acak.

## General

### 1. Fungsi `pi()`

`pi()` digunakan untuk mendapatkan nilai konstanta matematika π (pi).

Nilai π kurang lebih adalah `3.1415926535898`. Fungsi ini sering digunakan dalam perhitungan matematika yang melibatkan lingkaran.

Contoh:

```php
<?php
echo pi();
?>
```

Output:

```text
3.1415926535898
```

### 2. Fungsi `min()` dan `max()`

Kedua fungsi ini digunakan untuk mencari nilai terkecil dan terbesar dari sekumpulan angka.

- `min()` menghasilkan nilai terkecil.
- `max()` menghasilkan nilai terbesar.

Contoh:

```php
<?php
echo min(10, 20, 5, 30);
echo "\n";
echo max(10, 20, 5, 30);
?>
```

Output:

```text
5
30
```

Selain menerima beberapa argumen, kedua fungsi tersebut juga dapat digunakan dengan sebuah array.

Contoh:

```php
<?php
$data = [10, 20, 5, 30];

echo min($data);
echo "\n";
echo max($data);
?>
```

Output:

```text
5
30
```

### 3. Fungsi `abs()`

`abs()` digunakan untuk mendapatkan nilai absolut atau nilai mutlak dari suatu angka.

Nilai absolut merupakan nilai angka tanpa memperhatikan tanda positif atau negatif.

Contoh:

```php
<?php
echo abs(-15);
echo "\n";
echo abs(7.5);
?>
```

Output:

```text
15
7.5
```

Pada contoh tersebut, `abs(-15)` menghasilkan `15`, sedangkan `abs(7.5)` tetap menghasilkan `7.5`.

### 4. Fungsi `sqrt()`

`sqrt()` digunakan untuk menghitung akar kuadrat dari suatu angka.

Contoh:

```php
<?php
echo sqrt(64);
?>
```

Output:

```text
8
```

Hal ini karena akar kuadrat dari 64 adalah 8.

Jika diberikan angka negatif, fungsi `sqrt()` menghasilkan nilai `NAN` (*Not a Number*).

### 5. Fungsi `round()`

`round()` digunakan untuk membulatkan angka desimal ke nilai terdekat.

Secara default, angka dibulatkan ke bilangan bulat terdekat. Fungsi ini juga dapat menerima argumen tambahan untuk menentukan jumlah angka di belakang koma.

Contoh:

```php
<?php
echo round(3.60);
echo "\n";
echo round(3.14159, 2);
?>
```

Output:

```text
4
3.14
```

Pada contoh tersebut:
- `round(3.60)` membulatkan angka menjadi `4`.
- `round(3.14159, 2)` membulatkan angka menjadi dua angka di belakang koma.

### 6. Fungsi `rand()`

`rand()` digunakan untuk menghasilkan bilangan bulat secara acak.

Fungsi ini dapat menerima dua argumen:
- `$min`: batas angka terkecil.
- `$max`: batas angka terbesar.

Kedua batas tersebut termasuk dalam rentang angka yang mungkin dihasilkan.

Contoh:

```php
<?php
echo rand(1, 10);
?>
```

Output:

```text
7
```

Output dapat berbeda setiap kali program dijalankan karena angka dihasilkan secara acak.

Jika tidak diberikan argumen, `rand()` menghasilkan bilangan dalam rentang yang didukung oleh sistem PHP.

Untuk kebutuhan keamanan seperti token atau kode autentikasi, gunakan `random_int()` daripada `rand()` karena `random_int()` dirancang untuk menghasilkan angka acak yang aman secara kriptografis.

## Attributes

Bagian ini merangkum fungsi matematika utama yang tersedia dalam PHP.

### 1. Daftar Fungsi

| Fungsi | Kegunaan | Contoh |
|---|---|---|
| `pi()` | Menghasilkan nilai π. | `pi()` |
| `min()` | Mencari nilai terkecil. | `min(5, 10, 2)` |
| `max()` | Mencari nilai terbesar. | `max(5, 10, 2)` |
| `abs()` | Menghasilkan nilai absolut. | `abs(-10)` |
| `sqrt()` | Menghitung akar kuadrat. | `sqrt(64)` |
| `round()` | Membulatkan angka. | `round(3.14159, 2)` |
| `rand()` | Menghasilkan bilangan bulat acak. | `rand(1, 100)` |

### 2. Argumen Fungsi

| Fungsi | Argumen | Keterangan |
|---|---|---|
| `pi()` | Tidak ada | Menghasilkan nilai π. |
| `min()` | Daftar angka atau array | Mencari nilai terkecil. |
| `max()` | Daftar angka atau array | Mencari nilai terbesar. |
| `abs()` | `$num` | Angka yang akan dihitung nilai absolutnya. |
| `sqrt()` | `$num` | Angka yang akan dihitung akar kuadratnya. |
| `round()` | `$num`, `$precision`, `$mode` | Angka, jumlah digit desimal, dan aturan pembulatan. |
| `rand()` | `$min`, `$max` | Batas bawah dan batas atas angka acak. |

### 3. Catatan Penggunaan

- `pi()` tidak membutuhkan argumen.
- `min()` dan `max()` dapat menerima beberapa angka atau sebuah array.
- `abs()` dapat digunakan pada angka positif maupun negatif.
- `sqrt()` menghasilkan nilai akar kuadrat; angka negatif menghasilkan `NAN`.
- `round()` dapat mengatur jumlah angka di belakang koma melalui argumen `$precision`.
- `rand()` menghasilkan bilangan bulat, bukan angka desimal.
- `rand($min, $max)` mencakup nilai batas bawah dan batas atas.

## Example

### 1. Nilai `pi()` dan `abs()`

Contoh ini menggabungkan fungsi `pi()` dan `abs()` untuk mendapatkan nilai π yang dibulatkan serta nilai absolut dari angka negatif.

```php
<?php
echo round(pi(), 2) . " " . abs(-6.7);
?>
```

Output:

```text
3.14 6.7
```

**Penjelasan:**
- `pi()` menghasilkan nilai π.
- `round(pi(), 2)` membulatkan nilai π menjadi dua angka desimal.
- `abs(-6.7)` mengubah angka negatif menjadi nilai absolut.
- Operator `.` digunakan untuk menggabungkan hasil menjadi satu teks.

### 2. Mencari Nilai Terkecil dan Terbesar (`min()` dan `max()`)

Contoh ini menggunakan `min()` dan `max()` untuk mencari angka terkecil dan terbesar dari beberapa nilai.

```php
<?php
echo min(0, 150, -8, -200) . " " . max(0, 150, -8, -200);
?>
```

Output:

```text
-200 150
```

**Penjelasan:**
- `min()` mencari angka terkecil, yaitu `-200`.
- `max()` mencari angka terbesar, yaitu `150`.
- Kedua fungsi dapat menerima beberapa argumen numerik.

### 3. Menghitung Akar Kuadrat (`sqrt()`)

Contoh ini menggunakan `sqrt()` untuk menghitung akar kuadrat dari angka 64.

```php
<?php
echo sqrt(64);
?>
```

Output:

```text
8
```

**Penjelasan:**
- `sqrt(64)` menghitung akar kuadrat dari 64.
- Hasilnya adalah `8` karena 8 × 8 = 64.

### 4. Membulatkan Angka (`round()`)

Contoh ini memperlihatkan cara membulatkan angka desimal menjadi bilangan bulat terdekat.

```php
<?php
echo round(3.60) . " " . round(0.49);
?>
```

Output:

```text
4 0
```

**Penjelasan:**
- `round(3.60)` menghasilkan `4`.
- `round(0.49)` menghasilkan `0`.
- Karena tidak diberikan argumen presisi, hasil pembulatan menggunakan nol angka di belakang koma.

### 5. Menghasilkan Angka Acak Berbatas (`rand()`)

Contoh ini menghasilkan bilangan bulat acak antara 10 dan 100, kemudian memeriksa apakah hasilnya berada dalam rentang tersebut.

```php
<?php
$n = rand(10, 100);

echo ($n >= 10 && $n <= 100) ? "OK" : "Gagal";
?>
```

Output:

```text
OK
```

**Penjelasan:**
- `rand(10, 100)` menghasilkan bilangan bulat acak antara 10 dan 100.
- Operator `&&` memastikan kedua kondisi harus benar.
- Operator ternary memilih teks `OK` jika angka berada dalam rentang yang ditentukan.
- Output dapat berbeda jika program menggunakan pemeriksaan atau kondisi yang berbeda, tetapi untuk rentang ini hasilnya selalu `OK`.

## Security and Privacy

Fungsi matematika PHP umumnya aman digunakan untuk operasi numerik biasa. Namun, beberapa hal perlu diperhatikan:

1. **Validasi input:** Pastikan nilai yang dimasukkan pengguna sesuai dengan tipe data yang dibutuhkan.
2. **Pembagian dan perhitungan:** Perhatikan kemungkinan hasil yang tidak valid, seperti `NAN` atau `INF`.
3. **Angka acak:** `rand()` tidak dirancang untuk kebutuhan keamanan kriptografis.
4. **Keamanan token:** Gunakan `random_int()` untuk menghasilkan angka acak yang digunakan dalam token, kode verifikasi, atau kebutuhan keamanan lainnya.
5. **Ketelitian angka:** Perhitungan angka desimal dapat mengalami keterbatasan presisi karena representasi floating-point.

## Technical Summary

Fungsi matematika PHP membantu melakukan berbagai operasi numerik tanpa harus membuat algoritma perhitungan dari awal.

| Kategori | Fungsi | Kegunaan |
|---|---|---|
| Konstanta matematika | `pi()` | Mendapatkan nilai π. |
| Perbandingan angka | `min()` | Mendapatkan nilai terkecil. |
| Perbandingan angka | `max()` | Mendapatkan nilai terbesar. |
| Nilai absolut | `abs()` | Menghilangkan tanda negatif. |
| Akar kuadrat | `sqrt()` | Menghitung akar kuadrat. |
| Pembulatan | `round()` | Membulatkan angka desimal. |
| Bilangan acak | `rand()` | Menghasilkan bilangan bulat acak. |

Hal penting yang perlu diingat:
- Gunakan `pi()` untuk mendapatkan konstanta π.
- Gunakan `min()` dan `max()` untuk membandingkan beberapa angka.
- Gunakan `abs()` untuk memperoleh nilai absolut.
- Gunakan `sqrt()` untuk menghitung akar kuadrat.
- Gunakan `round()` untuk membulatkan angka.
- Gunakan `rand()` untuk menghasilkan angka acak biasa.
- Gunakan `random_int()` jika angka acak diperlukan untuk tujuan keamanan.

## Specifications

- **Bahasa pemrograman:** PHP.
- **Kategori:** Fungsi matematika bawaan.
- **Jenis data:** Integer dan floating-point.
- **Fungsi konstanta:** `pi()`.
- **Fungsi perbandingan:** `min()` dan `max()`.
- **Fungsi perhitungan:** `abs()` dan `sqrt()`.
- **Fungsi pembulatan:** `round()`.
- **Fungsi bilangan acak:** `rand()`.
- **Fungsi acak untuk keamanan:** `random_int()`.
- **Ekstensi tambahan:** Fungsi-fungsi yang dibahas merupakan bagian dari fungsi inti PHP dan tidak memerlukan instalasi ekstensi matematika tambahan.

## Compatibility

| Fungsi | Ketersediaan |
|---|---|
| `pi()` | PHP |
| `min()` | PHP |
| `max()` | PHP |
| `abs()` | PHP |
| `sqrt()` | PHP |
| `round()` | PHP |
| `rand()` | PHP |
| `random_int()` | PHP 7.0 dan versi lebih baru |

Catatan: Perilaku dan hasil fungsi dapat dipengaruhi oleh tipe data, nilai masukan, serta versi PHP yang digunakan. Periksa dokumentasi resmi PHP untuk informasi kompatibilitas yang lebih rinci.

## Reference
W3Schools. (n.d.). W3Schools online web tutorials. https://www.w3schools.com
