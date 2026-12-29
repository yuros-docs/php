---
date: 2026-12-28T09:00:00+07:00
title: "PHP AJAX Poll"
group: "PHP AJAX Poll"
sorts: 1
terms: "programing"
owner: Fathimah Al Zahra
description: "Penjelasan polling dengan PHP dan AJAX beserta contohnya."
---

## General

Dengan AJAX, kita bisa membuat polling yang hasilnya langsung muncul tanpa memuat ulang halaman.

### Halaman HTML

Halaman berisi pertanyaan dan pilihan jawaban. Saat pengguna mengklik salah satu pilihan, event `onclick` menjalankan fungsi JavaScript `getVote()`.

Fungsi tersebut bekerja seperti ini:

- Membuat objek `XMLHttpRequest`.
- Menyiapkan fungsi yang dijalankan saat respons dari server sudah siap.
- Mengirim permintaan ke file di server.
- Menambahkan parameter `vote` pada URL, berisi pilihan pengguna.

### File PHP

JavaScript memanggil file PHP bernama `poll_vote.php`. Urutan kerjanya:

1. Membaca isi file `poll_result.txt`.
2. Memasukkan isinya ke variabel, lalu menambah 1 pada pilihan yang dipilih.
3. Menyimpan hasil terbaru ke `poll_result.txt`.
4. Menampilkan hasil polling dalam bentuk grafik.

### File Teks

Data polling disimpan di `poll_result.txt` dengan bentuk seperti ini:

```
0||0
```

Angka pertama adalah jumlah suara "Yes", angka kedua jumlah suara "No".

Web server (PHP) perlu izin untuk mengubah file ini. Jangan berikan akses ke semua orang.

## Attribute

| Bagian | Keterangan |
| --- | --- |
| `XMLHttpRequest` | mengirim permintaan tanpa memuat ulang |
| `onclick` | menjalankan fungsi saat diklik |
| `$_GET` | membaca parameter di URL |
| `file_put_contents()` | menyimpan hasil ke file |

## Example

Setiap contoh terdiri dari file HTML dan file PHP. Taruh keduanya di satu folder, lalu jalankan lewat server lokal. Output di bawah dihitung dari data yang masih kosong.

###  code 1

Pilihan Ekskul

`ekskul.html`

```html
<p>Kamu pilih ekskul apa?</p>
<button onclick="pilih('pramuka')">Pramuka</button>
<button onclick="pilih('futsal')">Futsal</button>
<p id="hasil"></p>

<script>
function pilih(ekskul) {
  const xhr = new XMLHttpRequest();
  xhr.onload = function () {
    document.getElementById("hasil").innerHTML = this.responseText;
  };
  xhr.open("GET", "ekskul.php?vote=" + ekskul);
  xhr.send();
}
</script>
```

`ekskul.php`

```php
<?php
$file = "ekskul.txt";
$data = file_exists($file) ? explode(",", file_get_contents($file)) : [0, 0];
$vote = $_GET["vote"] ?? "";

if ($vote == "pramuka") $data[0]++;
if ($vote == "futsal") $data[1]++;

file_put_contents($file, implode(",", $data), LOCK_EX);
echo "Pramuka: $data[0] suara<br>Futsal: $data[1] suara";
```

Output setelah klik Futsal satu kali:

```
Pramuka: 0 suara
Futsal: 1 suara
```

###  code 2

Menu Kantin Favorit

`kantin.html`

```html
<p>Jajanan favorit di kantin:</p>
<button onclick="kirim('bakso')">Bakso</button>
<button onclick="kirim('siomay')">Siomay</button>
<button onclick="kirim('batagor')">Batagor</button>
<p id="hasil"></p>

<script>
function kirim(menu) {
  const xhr = new XMLHttpRequest();
  xhr.onload = function () {
    document.getElementById("hasil").innerHTML = this.responseText;
  };
  xhr.open("GET", "kantin.php?menu=" + menu);
  xhr.send();
}
</script>
```

`kantin.php`

```php
<?php
$file = "kantin.json";
$data = ["bakso" => 0, "siomay" => 0, "batagor" => 0];

if (file_exists($file)) {
  $data = json_decode(file_get_contents($file), true);
}

$menu = $_GET["menu"] ?? "";
if (isset($data[$menu])) {
  $data[$menu]++;
  file_put_contents($file, json_encode($data), LOCK_EX);
}

foreach ($data as $nama => $jumlah) {
  echo ucfirst($nama) . ": " . $jumlah . "<br>";
}
```

Output setelah klik Siomay dua kali:

```
Bakso: 0
Siomay: 2
Batagor: 0
```

###  code 3

Jadwal Kerja Kelompok

`jadwal.html`

```html
<p>Kerja kelompok enaknya hari apa?</p>
<button onclick="pilihHari('sabtu')">Sabtu</button>
<button onclick="pilihHari('minggu')">Minggu</button>
<p id="hasil"></p>

<script>
function pilihHari(hari) {
  const xhr = new XMLHttpRequest();
  xhr.onload = function () {
    document.getElementById("hasil").innerHTML = this.responseText;
  };
  xhr.open("GET", "jadwal.php?hari=" + hari);
  xhr.send();
}
</script>
```

`jadwal.php`

```php
<?php
$file = "jadwal.json";
$data = ["sabtu" => 0, "minggu" => 0];

if (file_exists($file)) {
  $data = json_decode(file_get_contents($file), true);
}

$hari = $_GET["hari"] ?? "";
if (isset($data[$hari])) {
  $data[$hari]++;
  file_put_contents($file, json_encode($data), LOCK_EX);
}

$total = $data["sabtu"] + $data["minggu"];
if ($total > 0) {
  echo "Sabtu: " . round($data["sabtu"] / $total * 100) . "%<br>";
  echo "Minggu: " . round($data["minggu"] / $total * 100) . "%";
}
```

Output setelah 3 suara Sabtu dan 1 suara Minggu:

```
Sabtu: 75%
Minggu: 25%
```

###  code  4

Penilaian Presentasi

`nilai.html`

```html
<p>Nilai presentasi kelompok kami (1-5):</p>
<button onclick="beriNilai(1)">1</button>
<button onclick="beriNilai(2)">2</button>
<button onclick="beriNilai(3)">3</button>
<button onclick="beriNilai(4)">4</button>
<button onclick="beriNilai(5)">5</button>
<p id="hasil"></p>

<script>
function beriNilai(nilai) {
  const xhr = new XMLHttpRequest();
  xhr.onload = function () {
    document.getElementById("hasil").textContent = this.responseText;
  };
  xhr.open("GET", "nilai.php?nilai=" + nilai);
  xhr.send();
}
</script>
```

`nilai.php`

```php
<?php
$file = "nilai.txt";
$nilai = (int) ($_GET["nilai"] ?? 0);

if ($nilai >= 1 && $nilai <= 5) {
  file_put_contents($file, $nilai . "\n", FILE_APPEND | LOCK_EX);
}

$semua = file_exists($file) ? file($file, FILE_IGNORE_NEW_LINES) : [];
if (count($semua) > 0) {
  $rata = round(array_sum($semua) / count($semua), 1);
  echo "Rata-rata: $rata dari " . count($semua) . " penilai";
}
```

Output setelah diberi nilai 5, 4, dan 3:

```
Rata-rata: 4 dari 3 penilai
```

###  code  5

Pemilihan Ketua Kelas

`ketua.html`

```html
<p>Pilih ketua kelas:</p>
<input type="radio" name="calon" onclick="coblos('raka')"> Raka
<input type="radio" name="calon" onclick="coblos('nadia')"> Nadia
<div id="hasil"></div>

<script>
function coblos(calon) {
  const xhr = new XMLHttpRequest();
  xhr.onload = function () {
    document.getElementById("hasil").innerHTML = this.responseText;
  };
  xhr.open("GET", "ketua.php?calon=" + calon);
  xhr.send();
}
</script>
```

`ketua.php`

```php
<?php
$file = "ketua.json";
$data = ["raka" => 0, "nadia" => 0];

if (file_exists($file)) {
  $data = json_decode(file_get_contents($file), true);
}

$calon = $_GET["calon"] ?? "";
if (isset($data[$calon])) {
  $data[$calon]++;
  file_put_contents($file, json_encode($data), LOCK_EX);
}

foreach ($data as $nama => $suara) {
  $lebar = $suara * 20;
  echo "<p>" . ucfirst($nama) . " ($suara)</p>";
  echo "<div style='width:{$lebar}px; height:12px; background:teal'></div>";
}
```

Output setelah memilih Nadia satu kali (batang Nadia selebar 20px):

```
Raka (0)

Nadia (1)
▬
```

## Security and Privacy

- Contoh ini belum membatasi satu orang satu suara.
- Cek nilai yang dikirim pengguna di server.
- Untuk data yang mengubah isi server, metode POST lebih disarankan daripada GET.
- File hasil sebaiknya tidak bisa diakses publik.

## Technical Summary

JavaScript mengirim permintaan ke PHP, lalu respons ditampilkan di halaman. `LOCK_EX` mengunci file saat ditulis, tetapi pada pemakaian ramai database lebih cocok.

## Spesifications

`XMLHttpRequest` adalah Web API yang diatur dalam standar WHATWG.

## Compability

| Teknologi | Keterangan |
| --- | --- |
| Browser modern | mendukung `XMLHttpRequest` |
| PHP 7 dan 8 | didukung |
| XAMPP atau server lokal | bisa dipakai untuk menjalankan |

## Reference

- Mozilla. (n.d.). XMLHttpRequest. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest
- W3Schools. (n.d.). PHP AJAX poll. https://www.w3schools.com/php/php_ajax_poll.asp
