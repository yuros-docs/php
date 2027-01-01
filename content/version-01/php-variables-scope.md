---
date: 2026-12-29T13:07:00+07:00
title: "PHP Variable Scope"
group: "PHP"
sorts: 73
terms: "programming"
owner: Sarah Nabila Ramadhanti
description: "Documentation for PHP variable scopes (global, local, static), the global keyword, and the $GLOBALS superglobal array based on W3Schools PHP Variable Scope."
---
## General
Cakupan variabel (variable scope) pada PHP menentukan bagian skrip tempat suatu variabel dapat diakses atau diubah.
## Attribute
- Global scope
- Local scope
- Static scope (static)
- global keyword
- $GLOBALS[index]
## Example
### Code snippet 1
```php
$x = 5; // global scope
```
### Code snippet 2
```php
function myTest() { $x = 5; // local scope }
```
### Code snippet 3
```php
function myTest() { static $x = 0; // static scope }
```
### Code snippet 4
```php
global $x,$y;
```
### Code snippet 5
```php
$GLOBALS['y'] = $GLOBALS['x'] +$GLOBALS['y'];
```
## Security and Privacy
Hindari mutasi state global yang tidak terkontrol dan isolasi data pada worker persisten.
## Technical Summary
PHP memisahkan symbol table lokal dan global per pemanggilan fungsi.
## Spesifications
- Bahasa: PHP
- Jenis Cakupan: global, local, static
## Compability
| Teknologi / Komponen | Status Kompatibilitas | Keterangan |
| --- | --- | --- |
| PHP Server Runtime | Kompatibel | Mendukung penuh |
## Reference
- W3Schools. (n.d.). PHP variable scope. W3Schools Online Web Tutorials. https://www.w3schools.com/php/php_variables_scope.asp
- The PHP Group. (n.d.). Variable scope. PHP Manual. https://www.php.net/manual/en/language.variables.scope.php
