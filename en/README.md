# PHP One

<p align="center">
  <a href="../README.md"><img src="https://img.shields.io/badge/PT-Português-6b7280?style=for-the-badge" alt="Português"></a>
  &nbsp;
  <a href="README.md"><img src="https://img.shields.io/badge/EN-English-1D4ED8?style=for-the-badge" alt="English"></a>
</p>

<p align="center">
  <a href="https://www.pensarbem.com.br/php-one-v1-en"><img src="../docs/covers/php-one-v1-en.png" alt="PHP One volume 1 cover" width="180"></a>
  <a href="https://www.pensarbem.com.br/php-one-v2-en"><img src="../docs/covers/php-one-v2-en.png" alt="PHP One volume 2 cover" width="180"></a>
</p>


Oakwood Public Library still lends with `include` and a file that two loans in the same minute must not both corrupt. Volume 1 teaches modern PHP — types, hand-written SQL, PDO, Composer, objects — before any framework. Volume 2 speeds up with Laravel: the same library, now an API the rest of the city can call.

<p align="center">
  [![Preview](https://img.shields.io/badge/Pensar_Bem-preview-009739?style=for-the-badge)](https://www.pensarbem.com.br/php-one-v1-en)
  [![Amazon](https://img.shields.io/badge/Amazon-buy-FF9900?style=for-the-badge)](https://www.amazon.com.br/dp/B0HKT9C4QJ)
</p>
<p align="center">
  [![Preview](https://img.shields.io/badge/Pensar_Bem-preview-009739?style=for-the-badge)](https://www.pensarbem.com.br/php-one-v2-en)
  [![Amazon](https://img.shields.io/badge/Amazon-buy-FF9900?style=for-the-badge)](https://www.amazon.com.br/dp/B0HKTZR4MT)
</p>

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


## How to follow the book

The e-book teaches; this folder lets the program run. Open `pt/v1`, build the image and start a shell. Each chapter has an examples folder — the file **as it stood at that point in the story**, not the finished system.

```bash
cd pt/v1
docker build -t book .
docker run --rm -it -v "${PWD}:/projeto" book bash
```

In PowerShell the volume is `"${PWD}:/projeto"`. The final project, when present, is the whole system at the last chapter — useful once you have built the pieces.


## How this book connects

- **[PHP One · volume 2](../pt/v2/)** — Laravel on top of the PHP, SQL and PDO volume 1 taught
- **[SQL One](../../sql-one/en/README.md)** — JOIN, indexes and transactions at the depth Eloquent hides
- **[Docker One](../../docker-one/en/README.md)** — PHP, Nginx and MySQL in the same compose file
- **[JavaScript One](../../javascript-one/en/README.md)** — the dashboard that consumes a REST API like the library's

## License

Companion code is MIT (Thiago Nogueira / Editora Pensar Bem). Book text, covers and art belong to the publisher.

— [Editora Pensar Bem](https://www.pensarbem.com.br) · [technology catalog](https://www.pensarbem.com.br/tecnologia)
