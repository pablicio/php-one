# PHP One — código-fonte dos livros

<p align="center">
  <a href="README.md"><img src="https://img.shields.io/badge/PT-Português-009739?style=for-the-badge" alt="Português"></a>
  &nbsp;
  <a href="en/README.md"><img src="https://img.shields.io/badge/EN-English-6b7280?style=for-the-badge" alt="English"></a>
</p>


<p align="center">
  <a href="https://www.pensarbem.com.br/php-one-v1"><img src="docs/covers/php-one-v1.png" alt="Capa PHP One Volume 1 · Fundamentos do PHP" width="180"></a>
  <a href="https://www.pensarbem.com.br/php-one-v2"><img src="docs/covers/php-one-v2.png" alt="Capa PHP One Volume 2 · Acelerando com Laravel" width="180"></a>
</p>

**Fundamentos do PHP e Laravel — da biblioteca que ainda usa include à API no ar.**

Acervo oficial de exemplos, Docker e projetos finais da série **PHP One**, da [Editora Pensar Bem](https://www.pensarbem.com.br/tecnologia). O e-book não entra neste repositório: aqui está o código que o livro constrói, capítulo a capítulo, para você rodar, quebrar e consertar.

<p align="center">
  [![Prévia e compra](https://img.shields.io/badge/Pensar_Bem-prévia_e_compra-009739?style=for-the-badge)](https://www.pensarbem.com.br/php-one-v1)
  [![Amazon](https://img.shields.io/badge/Amazon-comprar-FF9900?style=for-the-badge)](https://www.amazon.com.br/dp/B0HKT9C4QJ)
  [![English edition](https://img.shields.io/badge/English-edition-1D4ED8?style=for-the-badge)](https://www.pensarbem.com.br/php-one-v1-en)
</p>

<p align="center">
  [![Prévia e compra](https://img.shields.io/badge/Pensar_Bem-prévia_e_compra-009739?style=for-the-badge)](https://www.pensarbem.com.br/php-one-v2)
  [![Amazon](https://img.shields.io/badge/Amazon-comprar-FF9900?style=for-the-badge)](https://www.amazon.com.br/dp/B0HKTZR4MT)
  [![English edition](https://img.shields.io/badge/English-edition-1D4ED8?style=for-the-badge)](https://www.pensarbem.com.br/php-one-v2-en)
</p>

## Por que este repositório existe

Cada livro da Pensar Bem ensina construindo um sistema de verdade. Este repositório é o laboratório: pastas por capítulo, a versão do arquivo naquele ponto da história, o Dockerfile com as versões fixadas e, quando o volume fecha um sistema, o projeto final.

Palavras que o leitor busca e que este acervo cobre: código-fonte PHP Laravel Composer PDO MySQL Eloquent API REST.

## Volumes neste repositório

| Livro | Pasta | Página |
|---|---|---|
| [PHP One · Volume 1 · Fundamentos do PHP](pt/v1/) | [`pt/v1/`](pt/v1/) | [https://www.pensarbem.com.br/php-one-v1](https://www.pensarbem.com.br/php-one-v1) |
| [PHP One · Volume 2 · Acelerando com Laravel](pt/v2/) | [`pt/v2/`](pt/v2/) | [https://www.pensarbem.com.br/php-one-v2](https://www.pensarbem.com.br/php-one-v2) |

## Como usar

1. Clone este repositório (ou baixe só o volume que está lendo).
2. Entre na pasta do volume, em português: `pt/v1`, `pt/v2`, …
3. Siga o `README.md` da pasta — o comando Docker está lá.
4. Abra a pasta `capitulos/` do capítulo que está lendo e rode o arquivo.

```bash
git clone <url-deste-repositorio> php-one
cd php-one/pt/v1
```

No PowerShell o volume do Docker é `"${PWD}:/projeto"`.

## O livro, não o zip

O PDF e o EPUB — com a história, os erros comentados e a prévia grátis — ficam em [pensarbem.com.br/tecnologia](https://www.pensarbem.com.br/tecnologia). Este código é o acompanhamento. Se um arquivo aparece em mais de um capítulo, a pasta de cada capítulo guarda a versão daquele ponto do livro.

### PHP One — Volume 1 · Fundamentos do PHP

PHP moderno do zero, antes de qualquer framework: tipos, arrays,
  funções, strings, SQL escrito à mão, PDO, Composer, orientação a objetos, exceções,
  tipagem estrita, enums, closures, arquivos, datas e erros. O primeiro volume de PHP One — o chão sobre o qual
  o Laravel do volume 2 é construído.

Código em [`pt/v1/`](pt/v1/). Livro: [https://www.pensarbem.com.br/php-one-v1](https://www.pensarbem.com.br/php-one-v1).
### PHP One — Volume 2 · Acelerando com Laravel

A API da Biblioteca Casa Amarela, do HTTP cru ao deploy: REST, um
  framework de quarenta linhas escrito à mão, Laravel, Eloquent, validação, API
  Resources, erros padronizados, service container, Sanctum, Policies, filas,
  cache, testes, documentação, deploy — e a vida depois dele: upload,
  e-mail, notificações e filas em produção. O segundo volume de PHP One.

Código em [`pt/v2/`](pt/v2/). Livro: [https://www.pensarbem.com.br/php-one-v2](https://www.pensarbem.com.br/php-one-v2).


## Idiomas

- **Português:** código em `pt/`, documentação neste README.
- **English:** [en/README.md](en/README.md). Quando a edição em inglês tem nomes de arquivo próprios, o código fica em `en/v1`, `en/v2`, …

## Licença

O código deste acervo está sob a licença MIT (Thiago Nogueira / Editora Pensar Bem). O texto, as capas e as artes dos livros são da editora e não entram neste repositório.

— [Editora Pensar Bem](https://www.pensarbem.com.br) · [catálogo de tecnologia](https://www.pensarbem.com.br/tecnologia)
