---
date: 2026-12-24 09:00:00 +0700
title: MySQL Update Data
group: MYSQL DATABASE
sorts: 124
terms: programming
owner: Intania Arzaqina
description: Updating existing MySQL records safely using UPDATE and prepared statements.
---

## General
SQL `UPDATE` modifies existing rows in a MySQL table; always pair it with `WHERE` and parameterized queries.

## Attribute
- `SET`, `WHERE`, PDO prepared statements (`prepare` / `execute`).

## Example
```php
<?php
$stmt =$pdo->prepare("UPDATE users SET name = :name WHERE id = :id");
$stmt->execute(["name" => "Intania", "id" => 1]);
