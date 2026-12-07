# C — Eleição do Delegado com Três Candidatos

![Três candidaturas e gráfico circular com três setores](esquema.png)

Numa turma do 10.º ano, houve uma nova eleição para delegado de turma. Desta vez concorreram três alunos: **Beatriz, Diogo e Leonor**. Todos os alunos votaram num dos candidatos, sem votos brancos ou nulos.

Pretende-se criar um programa que calcule a percentagem de votos de cada candidato e determine se algum deles venceu à primeira volta por **maioria absoluta (mais de 50%)**.

Se nenhum candidato conseguir maioria absoluta, será necessária uma segunda volta entre os dois mais votados. Estes são apresentados por ordem decrescente de votos. Em empate, aplica-se a ordem alfabética: Beatriz, Diogo, Leonor. Esta é uma convenção do exercício escolar.

## Entrada

Três inteiros, um por linha: os votos da Beatriz, os votos do Diogo e os votos da Leonor, por esta ordem.

## Saída

Na primeira linha, `TOTAL X`, onde `X` é a soma dos votos.

Nas três linhas seguintes, apresentar `Nome P`, pela ordem Beatriz, Diogo e Leonor, sendo `P` a percentagem com uma casa decimal e sem o símbolo %.

Se existir maioria absoluta, apresentar `VENCEDOR` e o nome do vencedor na linha seguinte. Caso contrário, apresentar `SEGUNDA_VOLTA` e, nas duas linhas seguintes, os nomes dos dois candidatos selecionados, pela ordem estabelecida.

## Restrições

- 0 ≤ votos de cada candidato ≤ 100 000.
- 1 ≤ total de votos ≤ 100 000.
- Todos os votos são válidos; exatamente 50% não constitui maioria absoluta.

## Exemplos

**Exemplo 1**

#### Entrada

    14
    7
    4

#### Saída

    TOTAL 25
    Beatriz 56.0
    Diogo 28.0
    Leonor 16.0
    VENCEDOR
    Beatriz

**Exemplo 2**

#### Entrada

    9
    10
    6

#### Saída

    TOTAL 25
    Beatriz 36.0
    Diogo 40.0
    Leonor 24.0
    SEGUNDA_VOLTA
    Diogo
    Beatriz

**Exemplo 3**

#### Entrada

    8
    8
    8

#### Saída

    TOTAL 24
    Beatriz 33.3
    Diogo 33.3
    Leonor 33.3
    SEGUNDA_VOLTA
    Beatriz
    Diogo

## Nota

Usar os votos exatos para decidir a maioria absoluta e as percentagens formatadas apenas para apresentação. Não é obrigatório utilizar listas.

[Enunciado original em HTML](Description.html)
