# PHP One · volume 2

<p align="center">
  <a href="../../README.md"><img src="https://img.shields.io/badge/PT-Português-009739?style=for-the-badge" alt="Português"></a>
  &nbsp;
  <a href="../../en/README.md"><img src="https://img.shields.io/badge/EN-English-6b7280?style=for-the-badge" alt="English"></a>
</p>

<p align="center">
  <a href="https://www.pensarbem.com.br/php-one-v2"><img src="../../docs/covers/php-one-v2.png" alt="Capa PHP One volume 2" width="220"></a>
</p>

<p align="center">
  [![Prévia e compra](https://img.shields.io/badge/Pensar_Bem-prévia_e_compra-009739?style=for-the-badge)](https://www.pensarbem.com.br/php-one-v2)
  [![Amazon](https://img.shields.io/badge/Amazon-comprar-FF9900?style=for-the-badge)](https://www.amazon.com.br/dp/B0HKTZR4MT)
  [![English edition](https://img.shields.io/badge/English-edition-1D4ED8?style=for-the-badge)](https://www.pensarbem.com.br/php-one-v2-en)
</p>

Laravel na Casa Amarela: rota, controller, Eloquent, o deploy. O volume 1 continua valendo — cada mágica do framework tem o PHP cru correspondente.

```mermaid
flowchart LR
  HTTP[HTTP] --> L[Laravel]
  L --> EL[Eloquent]
  EL --> DB[(MySQL)]
```


## Como acompanhar o livro

O e-book ensina; esta pasta deixa o programa rodando. Entre em `.`, construa a imagem e abra um terminal nela. Cada capítulo do livro tem uma pasta de exemplos — a versão do arquivo **naquele ponto da história**, não a versão final.

```bash
cd .
docker build -t livro .
docker run --rm -it -v "${PWD}:/projeto" livro bash
```

No PowerShell o volume é `"${PWD}:/projeto"`. O projeto final, quando existe, é o sistema inteiro no estado do último capítulo — útil para ver o desenho completo depois de ter construído as peças.


## Com quem este livro conversa

- **[Volume 1](../v1/)** — o PHP e o SQL que este volume assume
- **[SQL One](../../../sql-one/)** — quando o Eloquent não basta
