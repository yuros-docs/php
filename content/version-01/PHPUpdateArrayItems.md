---
date: 2026-12-29T09:00:00+07:00
title: "PHP Update Array Items"
group: "PHP"
sorts: 12
terms: "progaming"
owner: Mutiara Rengganis
description: "Penjelasan lengkap mengenai cara memperbarui nilai item pada array di PHP (indexed, associative, dan menggunakan perulangan foreach dengan referensi), beserta contoh kode dan output."
---

## General

Dalam PHP, **memperbarui item array (*Update Array Items*)** adalah proses mengubah nilai elemen yang sudah ada di dalam sebuah array. Untuk memperbarui elemen array dapat merujuk langsung pada nomor indeksnya (untuk *Indexed Array*) atau nama kuncinya (untuk *Associative Array*).

Selain mengubah satu per satu, memperbarui **semua item di dalam array secara bersamaan** dapat menggunakan perulangan `foreach`. Namun, untuk mengubah nilai asli array di dalam `foreach`, wajib menambahkan simbol ampersand (`&`) di depan variabel nilai agar perubahan dilakukan berdasarkan **referensi (*by reference*)**, bukan sekadar salinan nilai sementara.

## Attribute

Proses pembaruan item array di PHP tidak menggunakan atribut HTML, melainkan mengandalkan **operator, sintaks akses, dan fungsi bawaan**:

* **`$array[index]` / `$array[key]`**: Sintaks untuk menargetkan posisi elemen tertentu yang nilainya akan ditimpa.
* **Operator Assignment (`=`)**: Digunakan untuk menetapkan nilai baru ke dalam elemen array yang dituju.
* **Reference Operator (`&`)**: Digunakan pada perulangan `foreach ($array as &$value)` agar perubahan pada variabel `$value` langsung memengaruhi array aslinya.
* **`unset($variable)`**: Fungsi penting yang wajib dipanggil setelah selesai melakukan `foreach` dengan referensi (`&`) guna memutus tautan referensi agar tidak terjadi *bug* tak terduga di baris kode selanjutnya.

## Example

Berikut adalah lima contoh penerapan kasus sederhana untuk memperbarui item pada array di PHP beserta output hasil eksekusinya.

### code snipet 1: Memperbarui Item pada *Indexed Array*

Mengubah nilai elemen pada indeks tertentu (ingat bahwa indeks dimulai dari `0`).

```php
<?php
$mobil = ["Volvo", "BMW", "Toyota"];
$mobil[1] = "Ford"; // Mengubah "BMW" menjadi "Ford"

echo "Daftar mobil setelah diperbarui:\n";
echo $mobil[0] . ", " . $mobil[1] . ", " . $mobil[2];
?>
```

**Output:**

> Daftar mobil setelah diperbarui:
> Volvo, Ford, Toyota

### code snipet 2: Memperbarui Item pada *Associative Array*

Mengubah nilai elemen berdasarkan nama *key* (kunci) yang telah ditentukan.

```php
<?php
$mobil = [
    "brand" => "Ford",
    "model" => "Mustang",
    "year" => 1964
];

$mobil["year"] = 2024; // Memperbarui tahun

echo "Tahun mobil sekarang: " . $mobil["year"];
?>
```

**Output:**

> Tahun mobil sekarang: 2024

### code snipet 3: Memperbarui Semua Item Menggunakan `foreach` (Dengan `&` dan `unset`)

Mengubah seluruh nilai di dalam array menjadi `"Ford"` dengan meneruskan referensi (`&$x`), lalu memutus referensi menggunakan `unset($x)`.

```php
<?php
$mobil = ["Volvo", "BMW", "Toyota"];

foreach ($mobil as &$x) {
    $x = "Ford";
}
unset($x); // Penting: memutus referensi terakhir

print_r($mobil);
?>
```

**Output:**

> Array
> (
>     [0] => Ford
>     [1] => Ford
>     [2] => Ford
> )

### code snipet 4: Bahaya Jika Lupa Memanggil `unset()` Setelah Referensi

Contoh kasus yang menunjukkan mengapa `unset($x)` sangat penting agar array asli tidak ikut berubah saat variabel `$x` digunakan lagi.

```php
<?php
$mobil = ["Volvo", "BMW", "Toyota"];

foreach ($mobil as &$x) {
    $x = "Ford";
}
// Tanpa unset($x), $x masih merujuk ke elemen terakhir ($mobil[2])

$x = "Ice cream"; // Ini akan menimpa $mobil[2]!

echo "Elemen terakhir sekarang: " . $mobil[2];
?>
```

**Output:**

> Elemen terakhir sekarang: Ice cream

### code snipet 5: Memperbarui Nilai Array secara Kondisional

Contoh praktis menaikkan harga semua produk di atas Rp10.000 sebesar 10% atau mengubah nilai spesifik di dalam perulangan.

```php
<?php
$harga = [5000, 15000, 20000];

foreach ($harga as &$nilai) {
    if ($nilai >= 10000) {
        $nilai = $nilai + ($nilai * 0.10); // Tambah 10%
    }
}
unset($nilai);

echo "Harga baru: " . implode(", ", $harga);
?>
```

**Output:**

> Harga baru: 5000, 16500, 22000

## Security and Privacy

* **Efek Samping Referensi (*Dangling Reference*):** Tidak memanggil `unset()` setelah menggunakan `foreach ($arr as &$val)` dapat menyebabkan bug logika yang fatal di mana data sensitif atau elemen terakhir array secara tidak sengaja tertimpa oleh nilai variabel biasa di bagian bawah kode.
* **Validasi Indeks/Key:** Saat memperbarui array berdasarkan input pengguna (misalnya dari formulir), pastikan *key* tersebut valid dan diizinkan (*allow-list*) agar penyerang tidak dapat menimpa kunci sistem penting (seperti `role` atau `is_admin` pada array profil pengguna).

## Technical Summary

| Kategori | Detail Teknis |
| :--- | :--- |
| **Mekanisme Akses** | Langsung melalui *key/index* dengan kompleksitas waktu $O(1)$ |
| **Pass by Value vs Reference** | Default PHP adalah *Copy-on-Write* (salinan); tambahkan `&` untuk *Pass by Reference* |
| **Pembersihan Memori** | Gunakan `unset($var)` setelah loop referensi selesai untuk menghindari *dangling reference* |
| **Perilaku Key Baru** | Jika Anda menetapkan nilai ke *key* yang belum ada (misal `$arr["baru"] = 1`), PHP akan otomatis menambahkannya |

## Spesifications

Aturan pembaruan elemen array dan perilaku referensi di PHP diatur oleh dokumentasi resmi bahasa PHP:

* **PHP Language Reference (Arrays - Modifying):** Menjelaskan sintaks penimpaan nilai dan pembuatan elemen baru.
* **PHP Language Reference (References Explained):** Mendefinisikan cara kerja simbol `&` dalam loop `foreach` serta risiko membiarkan referensi tetap aktif.

## Compability

Teknik pembaruan array dan penggunaan referensi dalam `foreach` didukung secara luas pada seluruh versi PHP modern.

| Versi PHP / Teknologi | Update Indeks / Key | `foreach (&$val)` | Catatan |
| :--- | :--- | :--- | :--- |
| **PHP 5.x** | Ya | Ya | Didukung penuh sejak PHP 5.0 |
| **PHP 7.x** | Ya | Ya | Peningkatan performa internal array (*HashTable*) |
| **PHP 8.x+** | Ya | Ya | Peringatan tipe lebih ketat jika mencoba mengubah *offset* pada nilai `null`/`false` |
| **Alternatif Modern (`array_map`)** | Ya | N/A | Untuk pembaruan massal tanpa risiko referensi `&`, disarankan menggunakan `array_map()` |

## Reference

* PHP Documentation Group. (2024). *Arrays: Creating/modifying with square bracket syntax*. PHP Manual. https://www.php.net/manual/en/language.types.array.php
* W3Schools. (2024). *PHP Update Array Items*. W3Schools Online Web Tutorials. https://www.w3schools.com/php/php_arrays_update.asp
