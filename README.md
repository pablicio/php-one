# PHP One

<p align="center">
  <a href="README.md"><img src="https://img.shields.io/badge/PT-Português-009739?style=for-the-badge" alt="Português"></a>
  &nbsp;
  <a href="en/README.md"><img src="https://img.shields.io/badge/EN-English-6b7280?style=for-the-badge" alt="English"></a>
</p>


<p align="center">
  <a href="pt/v1/"><img src="https://img.shields.io/badge/v1-PHP_e_SQL-009739?style=for-the-badge" alt="Volume 1 · PHP e SQL"></a>
  <a href="pt/v2/"><img src="https://img.shields.io/badge/v2-Laravel-009739?style=for-the-badge" alt="Volume 2 · Laravel"></a>
</p>
<p align="center">
  <a href="https://www.pensarbem.com.br/php-one-v1"><img src="docs/covers/php-one-v1.png" alt="Capa PHP One volume 1" width="180"></a>
  <a href="https://www.pensarbem.com.br/php-one-v2"><img src="docs/covers/php-one-v2.png" alt="Capa PHP One volume 2" width="180"></a>
</p>


A Biblioteca Casa Amarela ainda empresta com `include` e um arquivo que dois empréstimos no mesmo minuto não podem corromper os dois. O volume 1 ensina PHP moderno — tipos, SQL à mão, PDO, Composer, objetos — antes de qualquer framework. O volume 2 acelera com Laravel: a mesma biblioteca, agora uma API que o resto da cidade consegue chamar.

| Volume | Código | Livro |
|---|---|---|
| **1 · PHP e SQL** | [abrir](pt/v1/) | [prévia](https://www.pensarbem.com.br/php-one-v1) · [Amazon](https://www.amazon.com.br/dp/B0HKT9C4QJ) · [English](https://www.pensarbem.com.br/php-one-v1-en) |
| **2 · Laravel** | [abrir](pt/v2/) | [prévia](https://www.pensarbem.com.br/php-one-v2) · [Amazon](https://www.amazon.com.br/dp/B0HKTZR4MT) · [English](https://www.pensarbem.com.br/php-one-v2-en) |

## O sistema que os dois volumes constroem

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


O volume 1 existe para o Eloquent ter o que ser comparado. Quem pula o SQL à mão chega no volume 2 sem saber quando o ORM está mentindo.

## Rodar

O livro está em pensarbem.com.br. Aqui é o laboratório: o código da página, na ordem dos capítulos. Entre em `pt/v1`, monte a imagem e abra um terminal.

```bash
cd pt/v1
docker build -t livro .
docker run --rm -it -v "${PWD}:/projeto" livro bash
```

No PowerShell o volume fica `"${PWD}:/projeto"`. Quando tem `projeto-final/` (ou `projeto/`), é o sistema no último capítulo.


## Com quem este livro conversa

- **[PHP One · volume 2](pt/v2/)** — o Laravel em cima do PHP, do SQL e do PDO que o volume 1 ensinou
- **[SQL One](../sql-one/)** — JOIN, índice e transação com a profundidade que o Eloquent esconde
- **[Docker One](../docker-one/)** — PHP, Nginx e MySQL no mesmo compose
- **[JavaScript One](../javascript-one/)** — o painel que consome uma API REST como a da biblioteca

## Licença

O código é MIT (Thiago Nogueira / Editora Pensar Bem). O texto, as capas e as artes dos livros são da editora.

— [Editora Pensar Bem](https://www.pensarbem.com.br) · [catálogo de tecnologia](https://www.pensarbem.com.br/tecnologia)
