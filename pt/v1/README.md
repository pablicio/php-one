# PHP One · volume 1

<p align="center">
  <a href="../../README.md"><img src="https://img.shields.io/badge/PT-Português-009739?style=for-the-badge" alt="Português"></a>
  &nbsp;
  <a href="../../en/README.md"><img src="https://img.shields.io/badge/EN-English-6b7280?style=for-the-badge" alt="English"></a>
</p>


<p align="center">
  <a href="../v1/"><img src="https://img.shields.io/badge/v1-PHP_e_SQL-009739?style=for-the-badge" alt="Volume 1 · PHP e SQL"></a>
  <a href="../v2/"><img src="https://img.shields.io/badge/v2-Laravel-6b7280?style=for-the-badge" alt="Volume 2 · Laravel"></a>
</p>
<p align="center">
  <a href="https://www.pensarbem.com.br/php-one-v1"><img src="../../docs/covers/php-one-v1.png" alt="Capa PHP One volume 1" width="220"></a>
</p>

<p align="center">
  <a href="https://www.pensarbem.com.br/php-one-v1"><img src="https://img.shields.io/badge/Prévia-Pensar_Bem-009739?style=for-the-badge" alt="Prévia e compra"></a>
  <a href="https://www.amazon.com.br/dp/B0HKT9C4QJ"><img src="https://img.shields.io/badge/Amazon-comprar-FF9900?style=for-the-badge" alt="Amazon"></a>
  <a href="https://www.pensarbem.com.br/php-one-v1-en"><img src="https://img.shields.io/badge/English-edition-1D4ED8?style=for-the-badge" alt="English edition"></a>
</p>

PHP antes do framework. Empréstimo, atraso, o arquivo que dois processos escrevem, SQL com `WHERE`, PDO, autoload. `capitulos/` segue o livro; `projeto-final/` é a biblioteca no último estado.

```mermaid
flowchart LR
  SCRIPT[PHP] --> PDO[PDO]
  PDO --> SQL[SQL]
  SQL --> DB[(MySQL)]
```


## Rodar

O livro está em pensarbem.com.br. Aqui é o laboratório: o código da página, na ordem dos capítulos. Nesta pasta, monte a imagem e abra um terminal.

```bash
cd .
docker build -t livro .
docker run --rm -it -v "${PWD}:/projeto" livro bash
```

No PowerShell o volume fica `"${PWD}:/projeto"`. Quando tem `projeto-final/` (ou `projeto/`), é o sistema no último capítulo.


## Com quem este livro conversa

- **[Volume 2](../v2/)** — Laravel em cima deste chão
- **[SQL One](../../../sql-one/)** — o SQL com mais profundidade
