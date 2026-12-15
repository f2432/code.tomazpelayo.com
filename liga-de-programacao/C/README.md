# C — Radar de Alturas

![Ilustração explicativa do desafio](images/esquema.png)

Um drone registou altitudes ao longo de um percurso. Descobre a altitude máxima e quantas medições atingiram esse valor.

## Entrada

A primeira linha contém `N`. A segunda contém `N` números inteiros separados por espaços, correspondentes às altitudes.

## Saída

Duas linhas: na primeira, a maior altitude; na segunda, o número de vezes que essa altitude foi registada.

## Restrições

1 ≤ N ≤ 1000; −1000 ≤ altitude ≤ 5000.

## Exemplos

**Exemplo 1**

#### Entrada

    7
    120 340 280 340 150 90 340

#### Saída

    340
    3

**Exemplo 2**

#### Entrada

    5
    -2 -8 -1 -1 -5

#### Saída

    -1
    2

**Exemplo 3**

#### Entrada

    1
    0

#### Saída

    0
    1

**Nota:** Conta todas as ocorrências do máximo, mesmo que surjam em posições não consecutivas.

Submete um programa em C ou Python 3. A saída deve conter apenas os valores pedidos.

[Enunciado em HTML](Description.html)
