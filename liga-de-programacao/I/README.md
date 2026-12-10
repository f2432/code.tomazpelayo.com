# I — Percursos de Entrega

![Estrada com cinco pontos de entrega e uma carrinha de distribuição](esquema.png)

Uma empresa de distribuição realiza entregas em várias localidades ligadas por uma estrada principal.

Ao longo dessa estrada existem `N` pontos de entrega, numerados de 1 a N. Os pontos encontram-se dispostos pela ordem em que aparecem na estrada, e entre cada par de pontos consecutivos existe um troço com uma distância conhecida.

Os veículos circulam apenas nesta estrada e podem deslocar-se nos dois sentidos. Não existem atalhos nem ligações alternativas.

A empresa recebe diariamente muitos pedidos de entrega. Para planear cada percurso, necessita de calcular a distância total que um veículo terá de percorrer entre dois pontos.

Como o número de pedidos pode ser muito elevado, pretende-se que as distâncias sejam calculadas de forma eficiente, evitando percorrer novamente todos os troços da estrada para cada pedido.

Escreve um programa que determine a distância entre os dois pontos indicados em cada consulta.

## Entrada

A primeira linha contém dois inteiros, `N` e `Q`, correspondentes ao número de pontos de entrega e ao número de consultas.

A segunda linha contém `N − 1` inteiros positivos, separados por espaços. O primeiro representa a distância, em metros, entre os pontos 1 e 2, o segundo entre os pontos 2 e 3, e assim sucessivamente.

Cada uma das `Q` linhas seguintes contém dois inteiros, `A` e `B`, correspondentes aos pontos de partida e de destino.

## Saída

Para cada consulta, apresenta uma linha com a distância total, em metros, entre os dois pontos indicados.

Se o ponto de partida e o ponto de destino forem iguais, a distância é zero.

## Restrições

`2 ≤ N ≤ 100000`  
`1 ≤ Q ≤ 100000`  
`1 ≤ distancia_i ≤ 1000000`  
`1 ≤ A, B ≤ N`

## Exemplos

**Exemplo 1**

#### Entrada

    6 4
    4 7 2 5 3
    1 4
    5 2
    3 3
    6 1

#### Saída

    13
    14
    0
    21

**Exemplo 2**

#### Entrada

    2 3
    9
    1 2
    2 1
    2 2

#### Saída

    9
    9
    0

**Exemplo 3**

#### Entrada

    5 3
    1000000 1000000 1000000 1000000
    1 5
    2 4
    4 5

#### Saída

    4000000
    2000000
    1000000

[Enunciado original em HTML](Description.html)
