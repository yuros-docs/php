---
date: 2026-12-29T09:00:00+07:00
title: "PHP Arrays"
group: "PHP"
sorts: 4
terms: "progaming"
owner: Mutiara Rengganis
description: "Penjelasan lengkap mengenai array di PHP, jenis-jenis array (indexed, associative, multidimensional), cara manipulasi data, serta contoh kode dan output."
---

## General

**Array** dalam PHP adalah sebuah variabel khusus yang mampu menyimpan lebih dari satu nilai sekaligus dalam satu nama variabel. Jika memiliki daftar item (misalnya daftar nama buah, mobil, atau data pengguna), menyimpannya dalam satu array jauh lebih efisien daripada membuat variabel terpisah untuk setiap item.

Di dalam PHP, terdapat tiga jenis array utama:

* **Indexed Arrays:** Array dengan indeks numerik otomatis (dimulai dari angka `0`).
* **Associative Arrays:** Array yang menggunakan *key* (kunci) bernama yang Anda tentukan sendiri.
* **Multidimensional Arrays:** Array yang berisi satu atau lebih array lain di dalamnya (array bersarang).

## Attribute

Array di PHP bukanlah elemen HTML sehingga tidak memiliki atribut HTML, melainkan memiliki **sintaks konstruksi, tipe data elemen, dan fungsi bawaan (*built-in functions*)** yang berperan penting dalam pengelolaannya:

* **`array()` atau `[]`**: Sintaks untuk membuat array baru (penggunaan kurung siku `[]` adalah standar modern sejak PHP 5.4).
* **`count($array)`**: Fungsi untuk menghitung jumlah total elemen di dalam sebuah array.
* **Tipe Data Campuran**: Sebuah array di PHP dapat menyimpan berbagai tipe data sekaligus di dalamnya, seperti `string`, `integer`, `float`, `boolean`, `object`, hingga `function`.
* **`key` => `value`**: Pasangan kunci dan nilai yang digunakan pada *Associative Array*.
* **Pengurutan (*Sorting*)**: Mendukung fungsi bawaan seperti `sort()` (ascending), `rsort()` (descending), `asort()`, dan `ksort()`.

## Example

Berikut adalah lima contoh penerapan kasus sederhana menggunakan PHP Arrays beserta output hasil eksekusinya.

### code snipet 1: Membuat dan Mengakses *Indexed Array*

Contoh dasar membuat daftar nama buah menggunakan array berindeks angka dan menampilkan salah satu itemnya.

```php
<?php
$buah = ["Apel", "Jeruk", "Mangga"];

echo "Buah pertama: " . $buah[0] . "\n";
echo "Buah kedua: " . $buah[1];
?>
```

**Output:**

> Buah pertama: Apel
> Buah kedua: Jeruk

### code snipet 2: Menghitung Jumlah Item dan Mengubah Nilai Array

Menggunakan fungsi `count()` untuk mengetahui panjang array dan memperbarui salah satu elemennya.

```php
<?php
$warna = ["Merah", "Hijau", "Biru"];
$warna[1] = "Kuning"; // Mengubah "Hijau" menjadi "Kuning"

echo "Jumlah warna: " . count($warna) . "\n";
echo "Warna indeks 1 sekarang: " . $warna[1];
?>
```

**Output:**

> Jumlah warna: 3
> Warna indeks 1 sekarang: Kuning

### code snipet 3: Menampilkan Seluruh Isi Array dengan Perulangan `foreach`

Kasus praktis untuk mencetak semua item di dalam array secara berurutan tanpa memanggil indeksnya satu per satu.

```php
<?php
$hobi = ["Membaca", "Memasak", "Bersepeda"];

foreach ($hobi as $item) {
    echo "- " . $item . "\n";
}
?>
```

**Output:**

> - Membaca
> - Memasak
> - Bersepeda

### code snipet 4: *Associative Array* (Pasangan Kunci dan Nilai)

Menyimpan data profil sederhana menggunakan *key* bernama agar lebih mudah dibaca dan dipahami.

```php
<?php
$mahasiswa = [
    "nama" => "Mutiara",
    "jurusan" => "Informatika",
    "umur" => 20
];

echo "Nama: " . $mahasiswa["nama"] . "\n";
echo "Jurusan: " . $mahasiswa["jurusan"];
?>
```

**Output:**

> Nama: Mutiara
> Jurusan: Informatika

### code snipet 5: *Multidimensional Array* dan Menambahkan Item Baru

Contoh array di dalam array untuk menyimpan data beberapa produk, serta cara menambahkan item baru ke dalam array menggunakan `array_push()`.

```php
<?php
$produk = [
    ["Buku", 15000],
    ["Pulpen", 5000]
];

// Menambahkan produk baru
array_push($produk, ["Penghapus", 3000]);

echo $produk[0][0] . ": Rp" . $produk[0][1] . "\n";
echo $produk[2][0] . ": Rp" . $produk[2][1];
?>
```

**Output:**

> Buku: Rp15000
> Penghapus: Rp3000

## Security and Privacy

* **Validasi Indeks dan Kunci (*Undefined Key*):** Mengakses indeks atau *key* yang tidak ada pada array dapat memicu peringatan (*Warning*) di PHP yang berpotensi membocorkan struktur direktori atau logika aplikasi jika ditampilkan ke publik. Selalu gunakan `isset()` atau *null coalescing operator* (`??`) sebelum mengakses data dari array eksternal (seperti `$_GET` atau `$_POST`).
* **Sanitasi Data Masukan:** Jika nilai di dalam array berasal dari input pengguna dan akan dicetak kembali ke halaman HTML, selalu bersihkan menggunakan `htmlspecialchars()` untuk mencegah serangan *Cross-Site Scripting* (XSS).
* **Privasi Data Sensitif:** Hindari mencetak seluruh isi array konfigurasi atau array data pengguna menggunakan `print_r()` atau `var_dump()` pada lingkungan produksi (*production*), karena dapat mengekspos kata sandi, token API, atau informasi pribadi.

## Technical Summary

| Kategori | Detail Teknis |
| :--- | :--- |
| **Implementasi Internal** | *Ordered Map* (struktur data yang memetakan *value* ke *key* dalam bentuk *Hash Table*) |
| **Tipe Kunci (*Key*) yang Diizinkan** | `int` (bilangan bulat) dan `string` (teks) |
| **Tipe Nilai (*Value*) yang Diizinkan** | Semua tipe data PHP (primitif, objek, `null`, hingga array lain) |
| **Indeks Awal Default** | Dimulai dari `0` untuk *indexed array* |
| **Kompleksitas Akses** | Rata-rata $O(1)$ karena berbasis *Hash Table* |

## Spesifications

Behavior dan standar array di PHP ditetapkan dalam dokumentasi resmi bahasa PHP:

* **PHP Language Reference (Arrays):** Mendefinisikan sintaks pembuatan, konversi tipe (*type juggling*), dan perilaku *ordered map*.
* **PSR-12 (Extended Coding Style):** Menyarankan penggunaan sintaks array pendek (`[]`) dibandingkan `array()` untuk konsistensi kode modern.

## Compability

Array merupakan fitur inti dari PHP dan kompatibel dengan berbagai versi PHP serta format pertukaran data modern.

| Teknologi / Versi PHP | Dukungan Sintaks `array()` | Dukungan Sintaks Pendek `[]` | Catatan |
| :--- | :--- | :--- | :--- |
| **PHP 5.3 ke bawah** | Ya | Tidak | Harus menggunakan fungsi `array()` |
| **PHP 5.4 - 7.x** | Ya | Ya | Sintaks pendek `[]` mulai diperkenalkan |
| **PHP 8.0 - 8.x+** | Ya | Ya | Mendukung *Array Unpacking* (`...`) dengan *string keys* |
| **JSON (`json_encode`)** | Ya | Ya | *Indexed array* menjadi JSON Array, *Associative* menjadi JSON Object |
| **Database (PDO/MySQLi)** | Ya | Ya | Hasil *query* biasanya dikembalikan dalam bentuk *Associative Array* |

## Reference

* PHP Documentation Group. (2024). *Arrays*. PHP Manual. https://www.php.net/manual/en/language.types.array.php
* W3Schools. (2024). *PHP Arrays*. W3Schools Online Web Tutorials. https://www.w3schools.com/php/php_arrays.asp