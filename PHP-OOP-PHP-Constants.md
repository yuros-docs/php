| **date**       | 2026-12-29 09:46:00 +0700                                                                |
|----------------|------------------------------------------------------------------------------------------|
| **title**      | PHP OOP - Class Constants                                                                |
| **group**      | PHP OOP                                                                                  |
| **sorts**      | 98                                                                                       |
| **terms**      | programming                                                                              |
| **owner**      | Kayla Muthmainnah                                                                        |
| **description**| Translation and documentation regarding Class Contants in PHP Object-Oriented Progamming |

## General
unakan konstanta kelas (class constants) untuk menyimpan nilai tetap di dalam sebuah kelas. Deklarasikan dengan kata kunci const. Namanya bersifat case-sensitive dan, menurut konvensi, ditulis dengan huruf kapital semua.

Cara mengakses konstanta kelas:

Dari luar kelas: Tulis nama kelas, operator resolusi cakupan ::, lalu nama konstanta (NamaKelas::NAMA_KONSTANTA).
Dari dalam kelas: Pakai self:: diikuti nama konstanta (self::NAMA_KONSTANTA).

## Atribute

| Kata Kunci / Operator | Deskripsi                                              |
|-----------------------|--------------------------------------------------------| 
| const	                | Mendeklarasikan konstanta di dalam kelas               |
| ::	                | Operator resolusi cakupan (scope resolution operator)  |
| self::                | Mengakses konstanta dari dalam kelas itu sendiri       |

## Example

### code snipet 1

Mendefinisikan dan mengakses konstanta kelas dari luar kelas:

<?php
class Goodbye {
  const LEAVING_MESSAGE = "Terima kasih telah mengunjungi W3Schools.com!";
}

echo Goodbye::LEAVING_MESSAGE;
?>

### code snipet 2

Mengakses konstanta kelas dari dalam kelas menggunakan self:::

<?php
class Goodbye {
  const LEAVING_MESSAGE = "Terima kasih telah mengunjungi W3Schools.com!";
  public function byebye() {
    echo self::LEAVING_MESSAGE;
  }
}

$goodbye = new Goodbye();
$goodbye->byebye();
?>

### code snipet 3

Konstanta bertipe angka untuk perhitungan di dalam kelas:

<?php
class Lingkaran {
  const PI = 3.14159;
}
echo Lingkaran::PI;
?>

### code snipet 4

Konstanta dengan modifier visibilitas (public, private, protected):

<?php
class Config {
  public const APP_NAME = "MyApp";
  private const SECRET_KEY = "rahasia";
}
echo Config::APP_NAME;
?>

### code snipet 5

Konstanta bernilai array (PHP 5.6+):

<?php
class Colors {
  const LIST = ["Merah", "Hijau", "Biru"];
}
echo Colors::LIST[0]; // Merah
?>

## Security and Privacy
Program tidak bisa mengubah konstanta kelas saat berjalan, sehingga konstanta cocok untuk nilai konfigurasi tetap. Jangan tulis kunci rahasia di kode sumber. Simpan di variabel lingkungan atau secret manager. Kalau Anda memakai file .env, keluarkan file itu dari Git dan direktori publik.

## Technical Summary
- Nilai konstanta kelas tidak dapat diubah ulang setelah dideklarasikan.
- Operator :: digunakan tanpa tanda dolar ($) di depan nama konstanta.

## Spesifications
- Bahasa: PHP 8.x (OOP)
- Kategori: Class Constants

## Compability
| Teknologi / Versi PHP | Status Kompatibilitas | Keterangan                               |
|-----------------------|-----------------------|------------------------------------------|
| PHP 7.1+	        | Kompatibel penuh      | Mendukung modifier visibilitas pada const|

## Reference
W3Schools. (2026). PHP OOP Class Constants. W3Schools. https://www.w3schools.com/php/php_oop_constants.asp