---
date: 2026-12-29T09:18:00+07:00
title: "PHP and JSON"
group: "php"
sorts: 3
terms: "programing"
owner: Rizziq Akbar
description: "Documentation for PHP and JSON covering json_encode(), json_decode() into objects or associative arrays, property access, foreach loops, and exercise answer."
---

## General
JSON (*JavaScript Object Notation*) adalah format teks untuk menyimpan dan bertukar data antar-sistem. PHP menyediakan fungsi bawaan `json_encode()` untuk mengubah nilai PHP menjadi string JSON dan `json_decode()` untuk menguraikan string JSON menjadi objek `stdClass` (bawaan) atau *associative array* (saat parameter kedua bernilai `true`).

Untuk soal latihan (*What PHP function is used to encode a value into JSON format?*), jawaban yang tepat adalah `json_encode()`.

## Attribute

| Fungsi / Parameter | Jenis | Deskripsi |
| :--- | :--- | :--- |
| `json_encode($value)` | Function | Mengonversi nilai/array PHP menjadi string berformat JSON. |
| `json_decode($json, $associative)` | Function | Menguraikan string JSON menjadi objek PHP (bawaan) atau *associative array* jika `true`. |
| `$obj->key` | Object access | Mengakses nilai hasil dekode berbasis objek `stdClass`. |
| `$arr["key"]` | Array access | Mengakses nilai hasil dekode berbasis *associative array*. |
| `foreach` | Control structure | Melakukan iterasi pasangan kunci dan nilai pada objek atau array hasil dekode. |

## Example

### 1. Encode Associative Array dan Indexed Array
Mengubah struktur array PHP menjadi objek JSON dan array JSON.

```php
<?php
$age = array("Peter" => 35, "Ben" => 37, "Joe" => 43);
echo json_encode($age); // {"Peter":35,"Ben":37,"Joe":43}

$cars = array("Volvo", "BMW", "Toyota");
echo json_encode($cars); // ["Volvo","BMW","Toyota"]
```

### 2. Decode JSON ke Objek dan Associative Array
Membandingkan hasil bawaan (`stdClass`) dan mode asosiatif (`true`).

```php
<?php
$jsonobj = '{"Peter":35,"Ben":37,"Joe":43}';

var_dump(json_decode($jsonobj));
var_dump(json_decode($jsonobj, true));
```

### 3. Mengakses Nilai Hasil Decode
Membaca properti objek atau elemen array setelah dekode.

```php
<?php
$jsonobj = '{"Peter":35,"Ben":37,"Joe":43}';

$obj = json_decode($jsonobj);
echo $obj->Peter;
echo $obj->Ben;
echo $obj->Joe;

$arr = json_decode($jsonobj, true);
echo $arr["Peter"];
echo $arr["Ben"];
echo $arr["Joe"];
```

### 4. Iterasi Nilai dengan `foreach`
Menampilkan seluruh pasangan kunci dan nilai menggunakan perulangan.

```php
<?php
$jsonobj = '{"Peter":35,"Ben":37,"Joe":43}';

$obj = json_decode($jsonobj);
foreach ($obj as $key => $value) {
    echo $key . " => " . $value . "<br>";
}

$arr = json_decode($jsonobj, true);
foreach ($arr as $key => $value) {
    echo $key . " => " . $value . "<br>";
}
```

### 5. Penanganan Kesalahan Dekode dengan `JSON_THROW_ON_ERROR`
Memastikan JSON rusak terdeteksi secara eksplisit pada PHP modern.

```php
<?php
$raw = '{"Peter":35,"Ben":37,"Joe":43}';
$data = json_decode($raw, true, 512, JSON_THROW_ON_ERROR);
```

## Security and Privacy
Selalu validasi dan sanitasi nilai hasil `json_decode()` sebelum dipakai pada kueri, file, atau respons HTML; gunakan `htmlspecialchars()` saat mencetak kunci/nilai ke halaman web agar terhindar dari XSS, serta jangan meng-encode data sensitif tanpa kontrol akses.

## Technical Summary
`json_encode()` menyerialisasi struktur PHP ke UTF-8 JSON, sedangkan `json_decode()` mem-parsing teks JSON ke `stdClass` atau array asosiatif sesuai bendera asosiatif dan batas kedalaman.

## Spesifications
PHP JSON Extension (`json_encode`, `json_decode`, `JSON_THROW_ON_ERROR`).

## Compability

| Teknologi / Target | Status Kompatibilitas | Catatan |
| :--- | :--- | :--- |
| PHP 7.x / 8.x (CLI & FPM) | Didukung penuh | Ekstensi JSON aktif secara bawaan. |
| Web Server (Apache / Nginx + PHP) | Didukung penuh | Cocok untuk pertukaran payload REST/JSON. |
| Integrasi API Lintas Bahasa | Didukung penuh | Format JSON standar interoperabel. |

## Reference
- W3Schools. (n.d.). *PHP and JSON*. Retrieved December 29, 2026, from https://www.w3schools.com/php/php_json.asp
- PHP Manual. (n.d.). *json_encode* & *json_decode*. Retrieved December 29, 2026, from https://www.php.net/manual/en/function.json-encode.php
