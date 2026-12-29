---
date: 2026-12-29T00:27:00+07:00
title: "Switch"
group: "PHP"
sorts: 68
terms: "programing"
owner: Ahmad Haikal Farrih
description: "Explanation of the switch statement in PHP for performing different actions based on different conditions."
---

## General

Pernyataan `switch` pada PHP digunakan untuk memilih salah satu dari beberapa blok kode yang akan dieksekusi berdasarkan nilai dari suatu ekspresi. Penggunaan `switch` umumnya menjadi alternatif yang lebih rapi dibandingkan rangkaian `if...elseif...else` yang panjang ketika seluruh kondisi membandingkan satu variabel yang sama.

Cara kerjanya adalah dengan mengevaluasi ekspresi satu kali, lalu membandingkan hasilnya dengan setiap nilai pada blok `case`. Apabila ditemukan kecocokan, blok kode tersebut akan dijalankan. Kata kunci `break` digunakan untuk menghentikan eksekusi agar tidak berlanjut ke blok `case` berikutnya, sedangkan `default` digunakan sebagai blok cadangan apabila tidak ada satu pun `case` yang cocok.

## Attribute

* **`switch (expression)`**: Mengevaluasi satu ekspresi untuk dibandingkan dengan beberapa kemungkinan nilai.
* **`case value:`**: Mendefinisikan nilai pembanding dan blok kode yang akan dijalankan jika cocok.
* **`break;`**: Menghentikan proses di dalam blok `switch` setelah satu `case` selesai dijalankan.
* **`default:`**: Blok kode opsional yang dijalankan apabila tidak ada `case` yang bernilai cocok.

## Example

### code snipet 1

Menentukan nama hari kerja atau libur sederhana menggunakan `switch`.

```php
<?php
$day = "Senin";

switch ($day) {
    case "Senin":
        echo "Awal pekan kerja";
        break;
    case "Jumat":
        echo "Menjelang akhir pekan";
        break;
    case "Minggu":
        echo "Hari libur";
        break;
    default:
        echo "Hari kerja biasa";
}
?>
```

**Output:**

```text
Awal pekan kerja
```

### code snipet 2

Menggunakan `switch` untuk menampilkan keterangan status pesanan berdasarkan kode angka.

```php
<?php
$statusCode = 2;

switch ($statusCode) {
    case 1:
        echo "Menunggu pembayaran";
        break;
    case 2:
        echo "Pesanan sedang dikemas";
        break;
    case 3:
        echo "Pesanan dalam pengiriman";
        break;
    default:
        echo "Status tidak diketahui";
}
?>
```

**Output:**

```text
Pesanan sedang dikemas
```

### code snipet 3

Menggabungkan beberapa `case` yang memiliki hasil sama tanpa `break` di antaranya.

```php
<?php
$grade = "B";

switch ($grade) {
    case "A":
    case "B":
        echo "Lulus dengan baik";
        break;
    case "C":
        echo "Lulus cukup";
        break;
    default:
        echo "Perlu mengulang";
}
?>
```

**Output:**

```text
Lulus dengan baik
```

### code snipet 4

Menunjukkan fungsi blok `default` ketika nilai variabel tidak cocok dengan satu pun `case`.

```php
<?php
$paymentMethod = "QRIS";

switch ($paymentMethod) {
    case "Transfer":
        echo "Pembayaran melalui transfer bank";
        break;
    case "COD":
        echo "Pembayaran di tempat";
        break;
    default:
        echo "Metode pembayaran lain dipilih";
}
?>
```

**Output:**

```text
Metode pembayaran lain dipilih
```

### code snipet 5

Memilih tarif biaya kirim berdasarkan wilayah tujuan.

```php
<?php
$zone = "Jabodetabek";

switch ($zone) {
    case "Jabodetabek":
        $cost = 10000;
        break;
    case "Jawa":
        $cost = 20000;
        break;
    default:
        $cost = 35000;
}

echo "Biaya kirim: Rp" . $cost;
?>
```

**Output:**

```text
Biaya kirim: Rp10000
```

## Security and Privacy

Pastikan selalu menyertakan blok `default` untuk menangani nilai di luar perkiraan apabila nilai pembanding berasal dari input pengguna.

## Technical Summary

Pernyataan `switch` di PHP melakukan perbandingan longgar (*loose comparison* / `==`) antara ekspresi utama dan setiap nilai pada `case`.

## Spesifications

* Struktur kontrol alur standar PHP.
* Kata kunci `break` diperlukan untuk mencegah *fall-through* antar `case`.

## Compability

| Teknologi | Status | Keterangan |
| :--- | :--- | :--- |
| PHP 5 / 7 / 8 | Kompatibel | Didukung di seluruh versi PHP. |

## Reference

* W3Schools. (n.d.). *PHP Switch*. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/php/php_switch.asp
