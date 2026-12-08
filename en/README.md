# PHP One

<p align="center">
  <a href="../README.md"><img src="https://img.shields.io/badge/PT-Português-6b7280?style=for-the-badge" alt="Português"></a>
  &nbsp;
  <a href="README.md"><img src="https://img.shields.io/badge/EN-English-1D4ED8?style=for-the-badge" alt="English"></a>
</p>


<p align="center">
  <a href="../pt/v1/"><img src="https://img.shields.io/badge/v1-PHP_SQL-009739?style=for-the-badge" alt="Volume 1 · PHP and SQL"></a>
  <a href="../pt/v2/"><img src="https://img.shields.io/badge/v2-Laravel-009739?style=for-the-badge" alt="Volume 2 · Laravel"></a>
</p>
<p align="center">
  <a href="https://www.pensarbem.com.br/php-one-v1-en"><img src="../docs/covers/php-one-v1-en.png" alt="PHP One volume 1 cover" width="180"></a>
  <a href="https://www.pensarbem.com.br/php-one-v2-en"><img src="../docs/covers/php-one-v2-en.png" alt="PHP One volume 2 cover" width="180"></a>
</p>


Oakwood Public Library still lends with `include` and a file that two loans in the same minute must not both corrupt. Volume 1 teaches modern PHP — types, hand-written SQL, PDO, Composer, objects — before any framework. Volume 2 speeds up with Laravel: the same library, now an API the rest of the city can call.

| Volume | Code | Book |
|---|---|---|
| **1 · PHP and SQL** | [open](../pt/v1/) | [preview](https://www.pensarbem.com.br/php-one-v1-en) · [Amazon](https://www.amazon.com.br/dp/B0HKT9C4QJ) |
| **2 · Laravel** | [open](../pt/v2/) | [preview](https://www.pensarbem.com.br/php-one-v2-en) · [Amazon](https://www.amazon.com.br/dp/B0HKTZR4MT) |

## The system the two volumes build

```mermaid
flowchart TB
  subgraph v1 [Volume 1 · Biblioteca Casa Amarela]
    PHP[PHP 8] --> PDO[PDO]
    PDO --> SQL[SQL à mão]
    SQL --> MY[(MySQL)]
    PHP --> OO[Classes, exceções, enums]
  end
  subgraph v2 [Volume 2 · Laravel]
    HTTP2[HTTP] --> RT[Rotas Laravel]
    RT --> CTL2[Controllers]
    CTL2 --> EL[Eloquent]
    EL --> MY
  end
  v1 --> v2
```


## Run this

The book is at pensarbem.com.br. This folder is the lab: code from each page, in chapter order. Open `pt/v1`, build the image, start a shell.

```bash
cd pt/v1
docker build -t book .
docker run --rm -it -v "${PWD}:/projeto" book bash
```

In PowerShell the volume is `"${PWD}:/projeto"`. If `projeto-final/` (or `projeto/`) is there, that is the system at the last chapter.


## How this book connects

- **[PHP One · volume 2](../pt/v2/)** — Laravel on top of the PHP, SQL and PDO volume 1 taught
- **[SQL One](../../sql-one/en/README.md)** — JOIN, indexes and transactions at the depth Eloquent hides
- **[Docker One](../../docker-one/en/README.md)** — PHP, Nginx and MySQL in the same compose file
- **[JavaScript One](../../javascript-one/en/README.md)** — the dashboard that consumes a REST API like the library's

## License

Companion code is MIT (Thiago Nogueira / Editora Pensar Bem). Book text, covers and art belong to the publisher.

— [Editora Pensar Bem](https://www.pensarbem.com.br) · [technology catalog](https://www.pensarbem.com.br/tecnologia)
