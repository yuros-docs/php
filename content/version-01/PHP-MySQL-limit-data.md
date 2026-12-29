---
date: 2026-12-27 18:10:00 +0700
title: PHP MySQL Limit Data Selections
group: MYSQL Database
sorts: 5
terms: Programming, php, mysql, select, limit, offset
owner: Shofi Naqiyya Zahida
description: Limiting the number of data displayed from a MySQL table using LIMIT and OFFSET.
---
## General
MySQL LIMIT digunakan untuk membatasi jumlah data yang ditampilkan melalui perintah SELECT.
## Attributes
### 1. LIMIT
`LIMIT` digunakan untuk menentukan jumlah data yang ingin ditampilkan.
### 2. OFFSET
`OFFSET` digunakan untuk menentukan posisi awal pengambilan data.
### 3. LIMIT dengan Koma
`LIMIT` juga dapat ditulis menggunakan tanda koma untuk menentukan posisi awal dan jumlah data.
## Example
### 1. Menampilkan 30 Data
Contoh berikut menampilkan maksimal 30 data pertama dari tabel Orders.
```
<?php
$sql = "SELECT * FROM Orders LIMIT 30";
?>
```
### 2. Menampilkan 10 Data Mulai dari Data ke-16
Contoh berikut melewati 15 data pertama, kemudian mengambil 10 data berikutnya.
```
<?php
$sql = "SELECT * FROM Orders LIMIT 10 OFFSET 15";
?>
```
### 3. Menggunakan LIMIT dengan Koma
Contoh berikut memiliki fungsi yang sama dengan contoh nomor 2.
```
<?php
$sql = "SELECT * FROM Orders LIMIT 15, 10";
?>
```
### 4. Menampilkan 5 Data Pertama
Contoh berikut mengambil maksimal 5 data dari tabel Customers.
```
<?php
$sql = "SELECT * FROM Customers LIMIT 5";
?>
```
### 5. Menampilkan 3 Data Mulai dari Data ke-4
Contoh berikut melewati 3 data pertama, kemudian mengambil 3 data berikutnya dari tabel Products.
```
<?php
$sql = "SELECT * FROM Products LIMIT 3 OFFSET 3";
?>
```
## Technical Summary
`LIMIT` digunakan untuk membatasi jumlah data yang ditampilkan, sedangkan `OFFSET` menentukan posisi awal pengambilan data. Keduanya membantu menampilkan data secara bertahap dari tabel MySQL.
## Reference
W3Schools. (n.d.). _PHP MySQL limit data selections._ [W3schools](https://www.w3schools.com/php/php_mysql_select_limit.asp)
