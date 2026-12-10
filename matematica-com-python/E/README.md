# E — Eleição do Delegado com Número Variável de Candidatos

![Vários candidatos, boletins de voto e gráfico de resultados](esquema.png)

Numa turma do ensino secundário vão realizar-se eleições para delegado de turma. Desta vez, **o número de candidatos não é conhecido antecipadamente**. Cada candidato apresenta-se à eleição e os alunos votam naquele que pretendem eleger.

Pretende-se criar um programa que receba o número de candidatos, os respetivos nomes e os votos obtidos por cada um, calcule o total de votos e as percentagens e determine se alguém venceu à primeira volta por **maioria absoluta (mais de 50% dos votos válidos)**.

Se ninguém conseguir maioria absoluta, há uma segunda volta entre os dois candidatos mais votados, apresentados por ordem decrescente de votos. Em empate, utiliza-se a ordem alfabética dos nomes, como convenção do exercício.

## Entrada

Na primeira linha, um inteiro `N` com o número de candidatos. Nas `N` linhas seguintes, os nomes dos candidatos, um por linha. Nas `N` linhas seguintes, os respetivos votos, também um por linha e pela mesma ordem dos nomes.

## Saída

Na primeira linha, apresentar `TOTAL X`, onde `X` é a soma de todos os votos.

Nas `N` linhas seguintes, apresentar `Nome P`, com o nome exatamente como foi lido, pela ordem de entrada, e `P` a percentagem com uma casa decimal, sem o símbolo %.

Se houver maioria absoluta, apresentar `VENCEDOR` e, na linha seguinte, o nome do candidato vencedor. Caso contrário, apresentar `SEGUNDA_VOLTA` e, nas duas linhas seguintes, os nomes dos dois candidatos mais votados, segundo os critérios de ordenação estabelecidos. Não apresentar mensagens adicionais.

## Restrições

- 3 ≤ N ≤ 20.
- 0 ≤ votos de cada candidato ≤ 100 000, com 1 ≤ soma dos votos ≤ 100 000.
- Nomes diferentes, com uma única palavra, sem espaços nem acentos; começam por maiúscula e continuam com minúsculas.
- As decisões baseiam-se nos votos exatos, não nas percentagens arredondadas.

## Exemplos

**Exemplo 1**

#### Entrada

    3
    Beatriz
    Diogo
    Leonor
    13
    8
    4

#### Saída

    TOTAL 25
    Beatriz 52.0
    Diogo 32.0
    Leonor 16.0
    VENCEDOR
    Beatriz

**Exemplo 2**

#### Entrada

    4
    Beatriz
    Diogo
    Leonor
    Miguel
    14
    8
    6
    2

#### Saída

    TOTAL 30
    Beatriz 46.7
    Diogo 26.7
    Leonor 20.0
    Miguel 6.7
    SEGUNDA_VOLTA
    Beatriz
    Diogo

**Exemplo 3**

#### Entrada

    3
    Carla
    Ana
    Bruno
    8
    8
    8

#### Saída

    TOTAL 24
    Carla 33.3
    Ana 33.3
    Bruno 33.3
    SEGUNDA_VOLTA
    Ana
    Bruno

## Nota

Podes guardar os nomes e os votos em listas e percorrê-los com ciclos. As percentagens são apresentadas com uma casa decimal; a maioria absoluta exige mais de metade dos votos reais.

[Enunciado original em HTML](Description.html)
