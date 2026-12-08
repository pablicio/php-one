# PHP One — companion source code

<p align="center">
  <a href="../README.md"><img src="https://img.shields.io/badge/PT-Português-6b7280?style=for-the-badge" alt="Português"></a>
  &nbsp;
  <a href="README.md"><img src="https://img.shields.io/badge/EN-English-1D4ED8?style=for-the-badge" alt="English"></a>
</p>


<p align="center">
  <a href="https://www.pensarbem.com.br/php-one-v1-en"><img src="../docs/covers/php-one-v1-en.png" alt="Cover PHP One Volume 1 · PHP Fundamentals" width="180"></a>
  <a href="https://www.pensarbem.com.br/php-one-v2-en"><img src="../docs/covers/php-one-v2-en.png" alt="Cover PHP One Volume 2 · Speeding Up with Laravel" width="180"></a>
</p>

**PHP fundamentals and Laravel — from a library still using include to a live API.**

Official examples, Docker images and final projects for the **PHP One** series from [Editora Pensar Bem](https://www.pensarbem.com.br/tecnologia). The e-book is not in this repository. What you get here is the code the book builds, chapter by chapter, so you can run it, break it and fix it.

<p align="center">
  [![Preview and buy](https://img.shields.io/badge/Pensar_Bem-preview-009739?style=for-the-badge)](https://www.pensarbem.com.br/php-one-v1-en)
  [![Amazon](https://img.shields.io/badge/Amazon-buy-FF9900?style=for-the-badge)](https://www.amazon.com.br/dp/B0HKT9C4QJ)
  [![Portuguese edition](https://img.shields.io/badge/Edição-português-009739?style=for-the-badge)](https://www.pensarbem.com.br/php-one-v1)
</p>
<p align="center">
  [![Preview and buy](https://img.shields.io/badge/Pensar_Bem-preview-009739?style=for-the-badge)](https://www.pensarbem.com.br/php-one-v2-en)
  [![Amazon](https://img.shields.io/badge/Amazon-buy-FF9900?style=for-the-badge)](https://www.amazon.com.br/dp/B0HKTZR4MT)
  [![Portuguese edition](https://img.shields.io/badge/Edição-português-009739?style=for-the-badge)](https://www.pensarbem.com.br/php-one-v2)
</p>

## Why this repository exists

Every Pensar Bem programming book teaches by building a real system. This repository is the lab bench: one folder per chapter, the file as it stood at that point in the story, a Dockerfile with pinned versions, and a final project when the volume ships a full system.

Search terms this archive is built to answer: source code PHP Laravel Composer PDO MySQL Eloquent REST API.

## Volumes in this repository

| Book | Folder | Page |
|---|---|---|
| PHP One · Volume 1 · PHP Fundamentals | [../pt/v1/](../pt/v1/) | [https://www.pensarbem.com.br/php-one-v1](https://www.pensarbem.com.br/php-one-v1) |
| PHP One · Volume 2 · Speeding Up with Laravel | [../pt/v2/](../pt/v2/) | [https://www.pensarbem.com.br/php-one-v2](https://www.pensarbem.com.br/php-one-v2) |

## How to run it

1. Clone this repository.
2. Open the volume folder. English trees live under `en/v1` when the English edition has its own filenames; otherwise use `pt/v1` (chapter slugs match the Portuguese edition, which the English book also uses).
3. Follow that folder's README for the Docker command.

```bash
git clone <this-repo-url> php-one
cd php-one/pt/v1
```

In PowerShell the Docker volume is `"${PWD}:/projeto"`.

## The book, not the zip

PDF and EPUB — story, commented failures and a free preview — live at [pensarbem.com.br/tecnologia](https://www.pensarbem.com.br/tecnologia). If a file appears in more than one chapter, each chapter folder keeps the version from that point in the book.

### PHP One — Volume 1 · PHP Fundamentals

Modern PHP from scratch, before any framework: types, arrays,
  functions, strings, hand-written SQL, PDO, Composer, object orientation,
  exceptions, strict typing, enums, closures, files, dates and errors. The first
  volume of PHP One — the ground on which volume 2

Code: `pt/v1/` (Portuguese filenames, same programs). Book: [https://www.pensarbem.com.br/php-one-v1](https://www.pensarbem.com.br/php-one-v1).
### PHP One — Volume 2 · Speeding Up with Laravel

The Oakwood Public Library API, from raw HTTP to deploy: REST, a
  forty-line framework written by hand, Laravel, Eloquent, validation, API
  Resources, standardized errors, the service container, Sanctum, Policies,
  queues, caching, tests, documentation, deploy — and life after it: uploads,
  e-mail, notifications and queues in production. The second volume of PHP One.

Code: `pt/v2/` (Portuguese filenames, same programs). Book: [https://www.pensarbem.com.br/php-one-v2](https://www.pensarbem.com.br/php-one-v2).


## Languages

- **Português:** [../README.md](../README.md) and code under `pt/`.
- **English:** this page. English-named sources, when they exist, live under `en/`.

## License

Companion code is MIT (Thiago Nogueira / Editora Pensar Bem). Book text, covers and art belong to the publisher and are not in this repository.

— [Editora Pensar Bem](https://www.pensarbem.com.br) · [technology catalog](https://www.pensarbem.com.br/tecnologia)
