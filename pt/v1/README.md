# PHP One — Volume 1 · Fundamentos do PHP

<p align="center">
  <a href="../../README.md"><img src="https://img.shields.io/badge/PT-Português-009739?style=for-the-badge" alt="Português"></a>
  &nbsp;
  <a href="../../en/README.md"><img src="https://img.shields.io/badge/EN-English-6b7280?style=for-the-badge" alt="English"></a>
</p>


<p align="center">
  <a href="https://www.pensarbem.com.br/php-one-v1">
    <img src="../../docs/covers/php-one-v1.png" alt="Capa do livro PHP One Volume 1 · Fundamentos do PHP, Editora Pensar Bem" width="260">
  </a>
</p>


<p align="center">
  [![Prévia e compra](https://img.shields.io/badge/Pensar_Bem-prévia_e_compra-009739?style=for-the-badge)](https://www.pensarbem.com.br/php-one-v1)
  [![Amazon](https://img.shields.io/badge/Amazon-comprar-FF9900?style=for-the-badge)](https://www.amazon.com.br/dp/B0HKT9C4QJ)
  [![English edition](https://img.shields.io/badge/English-edition-1D4ED8?style=for-the-badge)](https://www.pensarbem.com.br/php-one-v1-en)
</p>

Código-fonte oficial para acompanhar o livro **PHP One: Volume 1 · Fundamentos do PHP**. Exemplos por capítulo, ambiente Docker e o projeto que o livro constrói. O e-book (PDF/EPUB) fica em [https://www.pensarbem.com.br/php-one-v1](https://www.pensarbem.com.br/php-one-v1).

PHP moderno do zero, antes de qualquer framework: tipos, arrays,
  funções, strings, SQL escrito à mão, PDO, Composer, orientação a objetos, exceções,
  tipagem estrita, enums, closures, arquivos, datas e erros. O primeiro volume de PHP One — o chão sobre o qual
  o Laravel do volume 2 é construído.

## Como executar

Abra esta pasta no terminal. Com o Docker instalado e aberto:

```bash
docker build -t php-one-v1 .
docker run --rm -it -v "${PWD}:/projeto" php-one-v1 bash
```

No PowerShell o volume é `"${PWD}:/projeto"`.

Cada capítulo do livro tem uma pasta em `capitulos/` (ou o equivalente deste volume). Entre na pasta do capítulo que está lendo e rode o arquivo. O primeiro é:

`capitulos/00-antes-de-comecar/multa.php`

## O que tem neste volume

- `capitulos/` — um arquivo por exemplo, na ordem do livro
- `Dockerfile` — versões fixadas para repetir a saída da página
- projeto final, quando o volume fecha um sistema (`projeto-final/`, `projeto/` ou equivalente)

### Arquivos por capítulo

| Capítulo | Arquivos |
|---|---|
| `00-antes-de-comecar` | `multa.php` |
| `03-primeiro-programa` | `ola.php`, `comentarios.php`, `saida.php`, `quebrado.php` |
| `04-variaveis-e-tipos` | `primeiras.php`, `tipos.php`, `aspas.php`, `chaves.php`, `tres_afirmacoes.php`, `o_defeito.php`, `tres_perguntas.php`, `explicito.php`, `constantes.php` |
| `05-conversao-automatica` | `login.php`, `casts.php`, `por_que_nao_float.php`, `dinheiro.php` |
| `06-operadores` | `aritmetica.php`, `divisoes.php`, `incremento.php`, `concatenar.php`, `composta.php`, `coalescencia.php`, `ternario.php`, `nave.php`, `atraso.php` |
| `07-condicionais` | `emprestimo.php`, `situacao.php`, `situacao_invertida.php`, `pode_emprestar.php`, `match.php`, `match_condicional.php` |
| `08-arrays` | `lista.php`, `acrescentar.php`, `mapa.php`, `dois_usos.php`, `a_regra.php`, `o_filtro_da_sexta.php`, `o_conserto.php`, `existe.php`, `copia.php`, `acervo.php`, `desempacotar.php`, `juntar.php` |
| `09-repeticoes` | `listar.php`, `com_chave.php`, `for.php`, `while.php`, `controle.php`, `acumulador.php`, `prontos.php`, `relatorio_lento.php`, `relatorio_rapido.php` |
| `10-funcoes` | `multa.php`, `chamadas.php`, `retorno.php`, `escopo.php`, `correto.php`, `conferir_multa.php`, `closure.php`, `use.php`, `arrow.php`, `map_filter.php`, `callable.php` |
| `11-strings` | `aspas.php`, `chaves.php`, `heredoc.php`, `recibo.php`, `recibo_correto.php`, `busca.php`, `normalizar.php` |
| `12-do-arquivo-ao-banco` | `volatil.php`, `salvar.php`, `carregar.php`, `emprestar.php`, `cadastrar.php`, `listar.php`, `emprestar_com_trava.php` |
| `14-duas-tabelas-conversando` | `esquema.sql` |
| `15-pdo` | `conexao.php`, `listar.php`, `busca_do_sistema.php`, `busca_segura.php`, `nomeados.php`, `formas.php`, `cadastrar.php`, `devolver.php`, `emprestar.php`, `conexao_ruim.php`, `buscar.php` |
| `16-do-include-ao-composer` | `conexao.php`, `recibo.php`, `relatorio.php`, `funcoes2.php`, `funcoes2_NOVO_final.php`, `renovar.php`, `composer.json`, `listar.php`, `composer.lock`, `.gitignore` |
| `17-classes-e-objetos` | `chaves.php`, `Livro.php`, `catalogo.php`, `Exemplar.php`, `acervo.php`, `listar.php`, `comparar.php`, `Leitor.php`, `carrinho.php` |
| `18-namespaces-e-autoload` | `importar.php`, `Livro.php`, `composer.json`, `carregador.php`, `src/Acervo/Livro.php`, `listar.php` |
| `19-encapsulamento` | `src/Acervo/Exemplar.php`, `src/Leitores/Leitor.php`, `src/Emprestimos/Multa.php`, `contador.php` |
| `20-heranca-interfaces-e-traits` | `src/Acervo/LivroInfantil.php`, `src/Acervo/LivroReferencia.php`, `src/Circulacao/Emprestavel.php`, `src/Acervo/Exemplar.php`, `relatorio.php`, `src/Circulacao/ItemDeAcervo.php`, `src/Circulacao/RegistraHistorico.php`, `src/Acervo/Classificacao.php`, `src/Acervo/Livro.php` |
| `21-excecoes` | `protegido.php`, `importar.php`, `src/Circulacao/ExemplarIndisponivel.php`, `emprestar.php`, `src/Circulacao/LimiteDeEmprestimosAtingido.php`, `sincroniza.php` |
| `22-tipagem-estrita` | `src/Acervo/Livro.php`, `multa.php`, `relatorio.php`, `src/Circulacao/Guarda.php`, `src/Emprestimos/Caixa.php`, `phpstan.neon`, `src/Emprestimos/consultas.php` |
| `23-enums-datas-e-valores` | `src/Acervo/StatusExemplar.php`, `src/Acervo/repositorio.php`, `fuso.php`, `mutavel.php`, `imutavel.php`, `src/Emprestimos/Dinheiro.php`, `src/Emprestimos/StatusEmprestimo.php`, `src/Emprestimos/PrazoDeEmprestimo.php`, `cobranca.php` |
| `24-escopo-e-referencias` | `copia.php`, `referencia.php`, `devolucoes.php`, `objeto.php`, `clone.php`, `cache.php` |
| `25-funcoes-anonimas-e-closures` | `atrasados.php`, `relatorio.php`, `filtros.php`, `combinar.php` |
| `26-manipulacao-de-arquivos` | `tudo.php`, `linha-a-linha.php`, `csv.php`, `exportar.php` |
| `27-datas-e-horarios` | `prazo.php`, `atraso.php`, `relogio.php`, `entrada.php` |
| `28-erros-e-debug` | `niveis.php`, `bootstrap.php`, `src/Registro.php` |
| `29-como-organizar-um-projeto-php` | `composer.json`, `.gitignore`, `config/app.php`, `src/funcoes.php`, `bootstrap.php`, `src/Servicos.php`, `bin/importar-doacoes.php` |


Se um arquivo aparece em mais de um capítulo, a pasta de cada capítulo guarda a versão daquele ponto do livro.

## Comprar o livro

- Página e prévia: [https://www.pensarbem.com.br/php-one-v1](https://www.pensarbem.com.br/php-one-v1)
- Catálogo de tecnologia: [https://www.pensarbem.com.br/tecnologia](https://www.pensarbem.com.br/tecnologia)
- Amazon: [https://www.amazon.com.br/dp/B0HKT9C4QJ](https://www.amazon.com.br/dp/B0HKT9C4QJ)

Série completa: [README da série](../../README.md).

Fonte: Editora Pensar Bem · https://www.pensarbem.com.br
