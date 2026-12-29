---
date: 2026-12-29T09:00:00+07:00
title: "PHP Magic Constants"
group: "php"
sorts: 43
terms: "programing"
owner:
  - "Andini Aida Ramadhani"
description: "An explanation of the nine built-in PHP Magic Constants such as __LINE__, __FILE__, __DIR__, __FUNCTION__, and __CLASS__ whose values change based on context."
---

## General

PHP menyediakan sembilan konstanta bawaan yang disebut **Magic Constants** (Konstanta Ajaib), di mana nilainya dapat berubah secara otomatis bergantung pada tempat konstanta tersebut digunakan di dalam skrip.

Berikut adalah contoh kode asli dari dokumentasi W3Schools yang menampilkan nama kelas menggunakan `__CLASS__`:

```php
class Fruits {
  public function myValue(){
    return __CLASS__;
  }
}
$kiwi = new Fruits();
echo $kiwi->myValue();
```

## Attribute

Kesembilan *Magic Constants* di PHP selalu diawali dan diakhiri dengan dua garis bawah (*double underscore*) dan bersifat *case-insensitive*:

1. **`__CLASS__`:** Mengembalikan nama kelas tempat konstanta berada.
2. **`__DIR__`:** Mengembalikan jalur direktori lengkap tempat file skrip disimpan.
3. **`__FILE__`:** Mengembalikan jalur lengkap beserta nama file skrip yang sedang dijalankan.
4. **`__FUNCTION__`:** Mengembalikan nama fungsi tempat konstanta dipanggil.
5. **`__LINE__`:** Mengembalikan nomor baris kode saat ini di dalam file.
6. **`__METHOD__`:** Mengembalikan nama kelas beserta nama metode yang dijalankan.
7. **`__NAMESPACE__`:** Mengembalikan nama *namespace* aktif saat ini.
8. **`__TRAIT__`:** Mengembalikan nama *trait* tempat konstanta digunakan.
9. **`ClassName::class`:** Mengembalikan nama lengkap kelas beserta *namespace*-nya.

## Example

Berikut adalah lima contoh penerapan *Magic Constants* di dalam bahasa PHP beserta hasil keluarannya:

### code snipet 1

```php
<?php
echo "Kode ini berada di baris ke-" . __LINE__;
?>
```

**Output:**
```text
Kode ini berada di baris ke-2
```

### code snipet 2

```php
<?php
echo "Direktori: " . __DIR__ . "\n";
echo "File lengkap: " . __FILE__;
?>
```

**Output:**
```text
Direktori: /var/www/html/belajar
File lengkap: /var/www/html/belajar/index.php
```

### code snipet 3

```php
<?php
function cekStatus() {
  return "Sedang menjalankan fungsi: " . __FUNCTION__;
}

echo cekStatus();
?>
```

**Output:**
```text
Sedang menjalankan fungsi: cekStatus
```

### code snipet 4

```php
<?php
class Mahasiswa {
  public function infoKelas() {
    return "Nama kelas ini adalah: " . __CLASS__;
  }
}

$mhs = new Mahasiswa();
echo $mhs->infoKelas();
?>
```

**Output:**
```text
Nama kelas ini adalah: Mahasiswa
```

### code snipet 5

```php
<?php
class Buku {
  public function tampilJudul() {
    return "Metode aktif: " . __METHOD__;
  }
}

$b = new Buku();
echo $b->tampilJudul();
?>
```

**Output:**
```text
Metode aktif: Buku::tampilJudul
```

## Security and Privacy

Jangan pernah menampilkan nilai `__FILE__` atau `__DIR__` ke tampilan halaman web publik karena mengekspos struktur direktori internal server (*Information Disclosure*) yang dapat dimanfaatkan penyerang untuk serangan *Path Traversal*. Gunakan hanya pada pencatatan log kesalahan internal server.

## Technical Summary

*Magic Constants* diselesaikan pada tahap **compile-time** oleh parser Zend Engine sebelum skrip dieksekusi, di mana token konstanta langsung digantikan dengan nilai string atau bilangan bulat statis sesuai posisi baris dan berkas tempat token tersebut ditulis.

## Spesifications

* **Bahasa Pemrograman:** PHP 5.3+ hingga PHP 8.x
* **Waktu Penyelesaian Nilai:** Compile-time
* **Kepekaan Huruf:** Case-insensitive

## Compability

| Konstanta Ajaib | PHP 5.3 | PHP 5.4 | PHP 5.5+ | PHP 7.x & 8.x |
| :--- | :--- | :--- | :--- | :--- |
| **`__LINE__`, `__FILE__`, `__FUNCTION__`, `__CLASS__`, `__METHOD__`** | Didukung | Didukung | Didukung | Didukung |
| **`__DIR__` & `__NAMESPACE__`** | Didukung | Didukung | Didukung | Didukung |
| **`__TRAIT__`** | Belum Ada | Didukung | Didukung | Didukung |
| **`ClassName::class`** | Belum Ada | Belum Ada | Didukung | Didukung |

## Reference

- Refsnes Data. (2024). *PHP Magic Constants*. W3Schools. https://w3schools.com
- The PHP Group. (2024). *Magic constants — Constants | PHP Manual*. PHP Official Documentation. https://php.net
