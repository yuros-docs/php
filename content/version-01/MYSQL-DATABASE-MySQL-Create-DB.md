---
date: 2026-12-29T09:31:00+07:00
title: "MySQL Create DB"
group: "MySQL"
sorts: 113
terms: "programing"
owner: Ayu Kamila
description: "Learning SQL commands to create a new database and display a list of databases."
---

## General
### MySQL CREATE DATABASE Statement
Perintah CREATE DATABASE digunakan untuk membuat database SQL baru di MySQL. Database yang dibuat akan menjadi tempat penyimpanan data yang nantinya dapat digunakan dalam pengelolaan basis data.
Untuk membuat database baru, pengguna perlu memiliki hak akses administratif (administrative privileges). Hak akses ini diperlukan agar pengguna dapat menjalankan perintah pembuatan database pada server MySQL.

### Syntax
Sintaks dasar untuk membuat database baru adalah:
```
CREATE DATABASE database_name;
```
Keterangan:
- CREATE DATABASE merupakan perintah untuk membuat database.
- database_name merupakan nama database yang ingin dibuat.
Nama database dapat diganti sesuai kebutuhan pengguna.

### CREATE DATABASE Example
Contoh berikut menunjukkan cara membuat database baru dengan nama testDB.
```
CREATE DATABASE testDB;
```
Perintah tersebut akan membuat database dengan nama testDB apabila dijalankan oleh pengguna yang memiliki hak akses yang diperlukan.

### Show Databases
Setelah database berhasil dibuat, pengguna dapat memeriksa daftar database yang tersedia menggunakan perintah SHOW DATABASES.

Sintaksnya adalah:
```
SHOW DATABASES;
```

Perintah tersebut akan menampilkan daftar database yang terdapat pada server MySQL sehingga pengguna dapat memeriksa database yang telah dibuat.

## Attribute
- CREATE DATABASE: Perintah untuk membuat database baru.
- database_name: Nama database yang akan dibuat.
- SHOW DATABASES: Perintah untuk menampilkan daftar database.
- Administrative privileges: Hak akses yang diperlukan untuk membuat database baru.
  
## Example
###  code snipet 1: Membuat Database testDB
```
CREATE DATABASE testDB;
```
**Output:** 
```
Query OK
```
**Penjelasan:** Perintah ini digunakan untuk membuat database baru dengan nama testDB.

###  code snipet 2: Menampilkan Daftar Database
```
SHOW DATABASES;
```
**Output:** 
```
Database
information_schema
mysql
performance_schema
testDB
```
**Penjelasan:** Perintah ini menampilkan daftar database yang tersedia, termasuk database testDB yang telah dibuat.

###  code snipet 3: Membuat Database dengan Nama sekolah
```
CREATE DATABASE sekolah;
```
**Output:** 
```
Query OK
```
**Penjelasan:** Perintah ini membuat database baru bernama sekolah.

###  code snipet 4: Membuat Database dengan Nama perpustakaan
```
CREATE DATABASE perpustakaan;
```
**Output:** 
```
Query OK
```
**Penjelasan:** Perintah ini membuat database baru bernama perpustakaan.


###  code snipet 5: Memeriksa Daftar Database
```
SHOW DATABASES;
```
**Output:** 
```
Database
information_schema
mysql
performance_schema
perpustakaan
sekolah
testDB
```
**Penjelasan:** Perintah ini digunakan untuk melihat daftar database yang tersedia setelah proses pembuatan database dilakukan.

## Security and Privacy
Pembuatan database membutuhkan hak akses administratif (administrative privileges) agar perintah CREATE DATABASE dapat dijalankan.

## Technical Summary
- CREATE DATABASE digunakan untuk membuat database baru.
- Pembuatan database membutuhkan hak akses administratif.
- SHOW DATABASES digunakan untuk melihat daftar database yang tersedia.

## Spesifications
- Bahasa: SQL.
- Sistem: MySQL.
- Perintah utama: CREATE DATABASE.
- Perintah tambahan: SHOW DATABASES.

## Compability
| Sistem Database | Dukungan |
|---|---|
| MySQL | Mendukung CREATE DATABASE dan SHOW DATABASES. |

## Reference
- W3Schools. (n.d.). MySQL Create DB. https://www.w3schools.com/mysql/mysql_create_db.asp
