---
date: 2026-12-29T09:00:00+07:00
title: "PHP foreach Loop"
group: "PHP"
sorts: 40
terms: "progaming"
owner: Mutiara Rengganis
description: "Dokumentasi lengkap mengenai perulangan foreach di PHP untuk mengiterasi indexed array, associative array, objek, penggunaan break/continue, dan referensi (&) beserta contoh kode dan output."
---

## General

Perulangan **`foreach`** adalah struktur perulangan khusus di PHP yang dirancang secara eksklusif untuk mengiterasi setiap elemen di dalam sebuah **array** atau **properti publik dari sebuah objek**. Berbeda dengan perulangan `for` yang memerlukan variabel penghitung (*counter*) dan batas panjang array, `foreach` bekerja secara otomatis dari elemen pertama hingga elemen terakhir.

Keunggulan utama menggunakan `foreach` adalah:

* **Lebih ringkas dan mudah dibaca** karena tidak perlu mengakses indeks secara manual.
* **Mengurangi risiko kesalahan indeks** (*off-by-one error*).
* **Fleksibel** untuk digunakan pada *Indexed Array*, *Associative Array*, maupun *Object*.
* Mendukung perubahan nilai asli array secara langsung menggunakan **referensi (`&`)**.

## Attribute

Perulangan `foreach` di PHP tidak menggunakan atribut HTML, melainkan mengandalkan **sintaks parameter, operator, dan kata kunci pengendali alur**:

* **`$array as $value`**: Bentuk dasar untuk membaca setiap nilai elemen pada *indexed array* atau *object*.
* **`$array as $key => $value`**: Bentuk untuk membaca sekaligus nama kunci (*key*) dan nilai (*value*) pada *associative array* atau indeks beserta nilainya.
* **Reference Operator (`&`)**: Digunakan pada `foreach ($array as &$value)` agar perubahan pada variabel `$value` langsung mengubah nilai asli di dalam array.
* **`break`**: Menghentikan paksa seluruh proses perulangan `foreach` saat kondisi tertentu terpenuhi.
* **`continue`**: Melewati iterasi saat ini dan langsung melanjutkan ke elemen array berikutnya.
* **`unset($value)`**: Fungsi untuk memutus tautan referensi setelah menggunakan `foreach` dengan simbol `&`.

## Example

Berikut adalah lima contoh penerapan kasus sederhana menggunakan perulangan `foreach` di PHP beserta output hasil eksekusinya.

### code snipet 1: `foreach` pada *Indexed Array*

Menampilkan setiap nama warna dari sebuah array secara berurutan tanpa menggunakan indeks angka.

```php
<?php
$warna = ["Merah", "Hijau", "Biru", "Kuning"];

foreach ($warna as $x) {
    echo "$x\n";
}
?>
```

**Output:**

> Merah
> Hijau
> Biru
> Kuning

### code snipet 2: `foreach` pada *Associative Array* (`$key => $value`)

Menampilkan nama beserta umur dari pasangan kunci dan nilai yang tersimpan dalam array asosiatif.

```php
<?php
$umur = ["Mutiara" => "21", "Budi" => "25", "Siti" => "23"];

foreach ($umur as $nama => $nilai) {
    echo "$nama berumur $nilai tahun\n";
}
?>
```

**Output:**

> Mutiara berumur 21 tahun
> Budi berumur 25 tahun
> Siti berumur 23 tahun

### code snipet 3: `foreach` pada Objek (*Object Properties*)

Mengiterasi seluruh properti publik yang ada di dalam sebuah objek kelas di PHP.

```php
<?php
class Mobil {
    public $warna;
    public $merek;
    public function __construct($warna, $merek) {
        $this->warna = $warna;
        $this->merek = $merek;
    }
}

$mobilSaya = new Mobil("Hitam", "Toyota");

foreach ($mobilSaya as $properti => $nilai) {
    echo "$properti: $nilai\n";
}
?>
```

**Output:**

> warna: Hitam
> merek: Toyota

### code snipet 4: Menggunakan `break` dan `continue` dalam `foreach`

Melewati warna `"Hijau"` menggunakan `continue` dan menghentikan perulangan saat mencapai `"Biru"` menggunakan `break`.

```php
<?php
$warna = ["Merah", "Hijau", "Biru", "Kuning"];

foreach ($warna as $x) {
    if ($x == "Hijau") continue;
    if ($x == "Biru") break;
    echo "$x\n";
}
?>
```

**Output:**

> Merah

### code snipet 5: Mengubah Nilai Asli Array dengan Referensi (`&`)

Secara default, perubahan di dalam `foreach` tidak mengubah array asli. Dengan menambahkan `&`, kita dapat memperbarui isi array secara langsung (jangan lupa memanggil `unset()`).

```php
<?php
$warna = ["Merah", "Hijau", "Biru"];

foreach ($warna as &$x) {
    if ($x == "Hijau") $x = "Pink";
}
unset($x); // Putus referensi agar aman

print_r($warna);
?>
```

**Output:**

> Array
> (
>     [0] => Merah
>     [1] => Pink
>     [2] => Biru
> )

## Security and Privacy

* **Risiko *Dangling Reference*:** Jika Anda menggunakan `foreach ($arr as &$val)` dan lupa memanggil `unset($val)` setelah perulangan selesai, variabel `$val` akan tetap terhubung ke elemen terakhir array. Mengubah variabel `$val` di baris kode berikutnya dapat menimpa data sensitif atau merusak integritas array secara tidak sengaja.
* **Validasi Tipe Data Sebelum Iterasi:** Jika data yang akan diiterasi berasal dari input eksternal (seperti API atau *request* pengguna), selalu pastikan variabel tersebut benar-benar bertipe array atau objek (`is_array()` atau `is_iterable()`) agar tidak memicu *warning* atau kebocoran informasi *stack trace* pada mode produksi.

## Technical Summary

| Kategori | Detail Teknis |
| :--- | :--- |
| **Tipe Data yang Didukung** | `array` dan objek yang mengimplementasikan interface `Traversable` (`iterable`) |
| **Mekanisme Iterasi** | Berjalan di atas salinan referensi internal array (*Copy-on-Write*) kecuali menggunakan `&` |
| **Kompleksitas Waktu** | $O(n)$, di mana $n$ adalah jumlah elemen di dalam array/objek |
| **Sintaks Alternatif** | Mendukung `foreach ($arr as $val): ... endforeach;` untuk file template HTML |
| **Dukungan Destrukturisasi** | Mendukung `list()` atau `[]` pada array multidimensi (`foreach ($data as [$a, $b])`) |

## Spesifications

Standar dan perilaku resmi perulangan `foreach` di PHP diatur dalam dokumentasi berikut:

* **PHP Language Reference (Control Structures - foreach):** Mendefinisikan cara kerja iterasi array, objek, penggunaan referensi `&`, serta destrukturisasi nilai.
* **PSR-12 (Extended Coding Style):** Menetapkan standar penulisan spasi di sekitar kata kunci `foreach`, `as`, `=>`, serta penempatan kurung kurawal blok kode.

## Compability

Perulangan `foreach` didukung di seluruh versi PHP modern dengan beberapa peningkatan keamanan dan performa pada rilis terbaru.

| Versi PHP / Teknologi | `foreach` Dasar | Destrukturisasi `[$a, $b]` | Catatan |
| :--- | :--- | :--- | :--- |
| **PHP 5.x** | Ya | Tidak (hanya `list()`) | `foreach` masih memodifikasi pointer internal array |
| **PHP 7.0+** | Ya | Ya (mulai PHP 7.1) | Lebih cepat dan tidak lagi mengganggu pointer internal array |
| **PHP 8.0+** | Ya | Ya | Peringatan tipe lebih ketat jika argumen bukan bertipe `iterable` |
| **Template Engine (Blade/Twig)** | Ya | Ya | Menjadi dasar sintaks `@foreach` di Laravel dan framework lain |

## Reference

* PHP Documentation Group. (2024). *foreach*. PHP Manual. https://www.php.net/manual/en/control-structures.foreach.php
* W3Schools. (2024). *PHP foreach Loop*. W3Schools Online Web Tutorials. https://www.w3schools.com/php/php_looping_foreach.asp
