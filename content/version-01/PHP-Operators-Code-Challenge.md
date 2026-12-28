---
date: 2026-12-24 09:00:00 +0700
title: PHP Operators Code Challenge
group: PHP TUTORIAL
sorts: 50
terms: programming
owner: Intania Arzaqina
description: Arithmetic, comparison, logical, and conditional operators in PHP.
---

## General
Operators perform arithmetic, comparison, logical, assignment, and conditional evaluations in PHP.

## Attribute
- `+`, `-`, `*`, `/`, `%`, `===`, `&&`, `||`, `??`, ternary `?:`.

## Example
```php
<?php
$n = 10;
$parity = ($n % 2 === 0) ? "Even" : "Odd";
echo $parity;
