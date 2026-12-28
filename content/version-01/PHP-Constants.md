---
date: 2026-12-24 09:00:00 +0700
title: PHP Constants
group: PHP TUTORIAL
sorts: 19
terms: programming
owner: Intania Arzaqina
description: Declaring immutable constants in PHP with define() and const.
---

## General
Constants hold immutable values throughout script execution and do not use a leading `$`.

## Attribute
- `define()`, `const`, class constants.

## Example
```php
<?php
define("APP_NAME", "DocsPortal");
const DOC_VERSION = "1.0";
echo APP_NAME . " " . DOC_VERSION;
