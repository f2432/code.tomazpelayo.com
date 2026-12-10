# K — Resultados da Olimpíada

![Quadro de resultados com dois primeiros lugares empatados](esquema.png)

Uma olimpíada de programação reúne participantes de várias escolas.

Durante a competição, cada participante resolve problemas de diferentes dificuldades e recebe pontos de acordo com os resultados obtidos.

No final, a organização pretende produzir uma classificação que tenha em conta não apenas a pontuação total, mas também outros indicadores de desempenho.

Para cada participante são conhecidos quatro valores: o seu identificador, a pontuação total, o número de problemas resolvidos e o tempo de penalização acumulado.

A classificação deve ser construída utilizando os seguintes critérios, por ordem de importância:

1.  Maior pontuação total.
2.  Em caso de igualdade na pontuação, maior número de problemas resolvidos.
3.  Se persistir a igualdade, menor tempo de penalização.

Os participantes que apresentem exatamente os mesmos valores nos três critérios são considerados **empatados e recebem a mesma posição na classificação**.

Quando existirem participantes empatados, devem aparecer por ordem crescente do identificador, sem que este critério altere a posição atribuída.

As posições seguem a classificação de competição: se dois participantes ficarem em primeiro lugar, ambos recebem a posição 1 e o participante seguinte recebe a posição 3.

Escreve um programa que produza a classificação final.

## Entrada

A primeira linha contém um inteiro `N`, correspondente ao número de participantes.

Cada uma das `N` linhas seguintes contém quatro inteiros, separados por espaços:

`identificador pontuacao problemas tempo`

O identificador é único. O tempo é expresso em minutos.

## Saída

Apresenta `N` linhas, ordenadas segundo os critérios definidos.

Cada linha contém dois inteiros separados por um espaço: a posição na classificação e o identificador do participante.

## Restrições

`1 ≤ N ≤ 100000`  
`1 ≤ identificador ≤ 1000000000`  
`0 ≤ pontuacao ≤ 1000000`  
`0 ≤ problemas ≤ 20`  
`0 ≤ tempo ≤ 1000000000`

## Exemplos

**Exemplo 1**

#### Entrada

    6
    101 500 5 420
    205 500 5 390
    303 500 5 390
    104 480 7 500
    107 500 4 100
    110 480 7 500

#### Saída

    1 205
    1 303
    3 101
    4 107
    5 104
    5 110

**Exemplo 2**

#### Entrada

    4
    50 80 2 250
    10 70 4 60
    40 80 2 200
    90 80 1 80

#### Saída

    1 40
    2 50
    3 90
    4 10

**Exemplo 3**

#### Entrada

    3
    8 100 1 10
    2 100 1 10
    5 100 1 10

#### Saída

    1 2
    1 5
    1 8

[Enunciado original em HTML](Description.html)
