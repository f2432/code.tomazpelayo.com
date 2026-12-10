# J — Classificação do Torneio

![Taça e tabela simples com três participantes](esquema.png)

Uma escola organiza um torneio de programação em que os participantes recebem pontos pela resolução dos problemas.

No final do torneio, é necessário produzir uma classificação ordenada de todos os participantes.

A **ordenação** consiste em organizar um conjunto de valores segundo um determinado critério. Em Python, é possível ordenar listas utilizando `sort()` ou `sorted()`. A ordem pode ser crescente ou decrescente e, quando existem vários dados associados a cada participante, é possível utilizar critérios adicionais para decidir a posição de cada um.

Podes consultar a <a href="https://pt.wikipedia.org/wiki/Algoritmo_de_ordena%C3%A7%C3%A3o" target="_blank" rel="noopener noreferrer">Wikipédia (algoritmo de ordenação)</a> e a <a href="https://docs.python.org/3/howto/sorting.html" target="_blank" rel="noopener noreferrer">documentação oficial de Python sobre ordenação, com exemplos</a>.

Cada participante tem um identificador numérico único e uma pontuação final.

A classificação deve obedecer às seguintes regras:

1.  Os participantes com maior pontuação aparecem primeiro.
2.  Quando dois ou mais participantes tiverem a mesma pontuação, aparece primeiro o participante com o menor identificador.

Escreve um programa que produza a classificação final.

## Entrada

A primeira linha contém um inteiro `N`, correspondente ao número de participantes.

As `N` linhas seguintes contêm dois inteiros, identificador e pontuação, separados por um espaço.

Os identificadores são únicos.

## Saída

Apresenta `N` linhas, uma por participante, ordenadas segundo os critérios definidos.

Cada linha deve conter o identificador e a pontuação do participante, separados por um espaço.

## Restrições

`1 ≤ N ≤ 100000`  
`1 ≤ identificador ≤ 1000000000`  
`0 ≤ pontuacao ≤ 10000`

## Exemplos

**Exemplo 1**

#### Entrada

    5
    17 12
    4 20
    9 12
    3 20
    8 5

#### Saída

    3 20
    4 20
    9 12
    17 12
    8 5

**Exemplo 2**

#### Entrada

    4
    10 0
    2 3
    7 1
    5 2

#### Saída

    2 3
    5 2
    7 1
    10 0

**Exemplo 3**

#### Entrada

    1
    99 100

#### Saída

    99 100

[Enunciado original em HTML](Description.html)
