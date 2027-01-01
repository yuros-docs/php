---
date: 2026-12-24T17:40:00+07:00
title: "AJAX Database"
group: "PHP - AJAX"
sorts: 131
terms: "programing"
owner: Azmia El Fakhira Averus
description: "Explanation of interactive communication between PHP, AJAX XMLHttpRequest, and MySQL databases based on W3Schools."
---

## General
**AJAX Database** memungkinkan halaman web mengambil dan menampilkan data dari database MySQL secara asinkron tanpa memuat ulang seluruh halaman. Pada materi W3Schools, pilihan pada elemen `<select>` memicu event `onchange` untuk memanggil fungsi JavaScript yang mengirim permintaan `GET` memakai `XMLHttpRequest` ke skrip PHP (`family.php`), lalu PHP menjalankan kueri ke MySQL dan mengembalikan tabel HTML ke wadah target (`txtHint`).

## Attribute
| Atribut / API | Deskripsi |
| :--- | :--- |
| **`onchange`** | Event pada `<select>` yang memicu fungsi permintaan data saat pilihan berubah |
| **`XMLHttpRequest`** | Objek JavaScript untuk mengirim permintaan HTTP asinkron (`open("GET", ...)`, `send()`) |
| **`readyState` / `status`** | Memastikan respons selesai (`4`) dan berhasil (`200`) sebelum membaca `responseText` |
| **`intval($_GET['q'])`** | Mengonversi parameter kueri URL menjadi bilangan bulat di sisi PHP |
| **`mysqli_connect()` / `mysqli_query()`** | Fungsi ekstensi MySQLi untuk menghubungkan, memilih database, dan menjalankan kueri |

## Example

### code snipet 1
```javascript
function muatDetailMenu(kodeMenu) {
  const target = document.getElementById("detail-menu");
  if (!kodeMenu) {
    target.innerHTML = "";
    return;
  }
  const xhr = new XMLHttpRequest();
  xhr.onreadystatechange = function () {
    if (this.readyState === 4 && this.status === 200) {
      target.innerHTML = this.responseText;
    }
  };
  xhr.open("GET", "menu_item.php?kode=" + encodeURIComponent(kodeMenu), true);
  xhr.send();
}
```

### code snipet 2
```html
<select id="cabang" onchange="muatDetailMenu(this.value)">
  <option value="">Pilih cabang...</option>
  <option value="TNG-01">Tangerang Kota</option>
  <option value="BSD-02">BSD City</option>
</select>
<div id="detail-menu">Belum ada cabang dipilih.</div>
```

### code snipet 3
```php
<?php
$idCabang = isset($_GET["id"]) ? intval($_GET["id"]) : 0;
$koneksi = mysqli_connect("localhost", "root", "", "db_kedai");
if (!$koneksi) {
  exit("Koneksi gagal");
}
$stmt = mysqli_prepare($koneksi, "SELECT nama_menu, harga FROM menu WHERE id_cabang = ?");
mysqli_stmt_bind_param($stmt, "i", $idCabang);
mysqli_stmt_execute($stmt);
$hasil = mysqli_stmt_get_result($stmt);
while ($baris = mysqli_fetch_assoc($hasil)) {
  echo htmlspecialchars($baris["nama_menu"]) . " - " . intval($baris["harga"]) . "<br>";
}
mysqli_close($koneksi);
?>
```

### code snipet 4
```javascript
async function cekStok(sku) {
  const res = await fetch(`stok.php?sku=${encodeURIComponent(sku)}`);
  document.getElementById("info-stok").textContent = await res.text();
}
```

### code snipet 5
```php
<?php
header("Content-Type: text/html; charset=UTF-8");
$q = isset($_GET["q"]) ? intval($_GET["q"]) : 0;
echo $q > 0 ? "<p>ID valid: {$q}</p>" : "<p>ID tidak valid</p>";
?>
```

## Security and Privacy
- Hindari konkatenasi langsung variabel ke string SQL seperti pada contoh lama W3Schools; gunakan *prepared statement* dan `intval()` untuk mencegah SQL injection.
- Jangan menaruh kredensial database aktif di kode sumber publik, dan lakukan sanitasi output (`htmlspecialchars()`) sebelum merender respons HTML ke DOM.

## Technical Summary
- Alur kerja terdiri dari tiga tahap: pemicu DOM (`onchange`), pengiriman asinkron (`XMLHttpRequest` / `fetch`), dan pembentukan fragmen HTML oleh PHP.
- Penutupan koneksi (`mysqli_close()`) membantu menjaga ketersediaan pool koneksi pada server database.

## Spesifications
- Sisi klien: JavaScript (`XMLHttpRequest`, event `onchange`), HTML `<select>` & `<div>`.
- Sisi server: PHP dengan ekstensi MySQLi dan database MySQL.

## Compability
- Didukung oleh seluruh browser modern dan lingkungan PHP yang mengaktifkan ekstensi `mysqli`.
- Pada pengembangan modern, pola `XMLHttpRequest` sering berdampingan dengan `fetch()` serta *prepared statement* `mysqli` atau PDO.

## Reference
- W3Schools. (n.d.). PHP AJAX introduction. W3Schools. [https://www.w3schools.com/php/php_ajax_intro.asp]
