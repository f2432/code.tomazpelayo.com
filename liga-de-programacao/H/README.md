# H — Consumo de Energia

![Gráfico simples de consumos elétricos de uma escola, sem números](esquema.png)

Uma escola instalou sensores para acompanhar o consumo de energia elétrica dos seus edifícios. Todos os dias, o sistema guarda a quantidade de energia consumida, em Wh (watt-hora).

Ao analisar os dados, a equipa responsável precisa frequentemente de calcular o consumo total entre duas datas. Se existirem milhares de dias e muitas consultas, voltar a somar os valores desde o início para cada pedido torna o processamento desnecessariamente demorado.

Uma forma de tornar estes cálculos mais eficientes consiste em utilizar **somas acumuladas**, também conhecidas por *prefix sums*. A ideia é guardar, para cada posição, a soma de todos os valores anteriores, incluindo o valor dessa posição. Por exemplo, para os consumos `4, 2, 5`, as somas acumuladas seriam `4, 6, 11`. Com esta informação, é possível calcular rapidamente o total correspondente a qualquer intervalo.

Para conhecer melhor esta técnica, podes consultar a <a href="https://en.wikipedia.org/wiki/Prefix_sum" target="_blank" rel="noopener noreferrer">Wikipédia (prefix sum)</a> e uma <a href="https://vulntech.com/tutorials/dsa-python/dsa-prefix-sums/" target="_blank" rel="noopener noreferrer">explicação de prefix sums com exemplos em Python</a>.

O sistema dispõe dos consumos registados durante `N` dias consecutivos. Para cada consulta, são fornecidos dois dias, `L` e `R`, e pretende-se saber o consumo total desde o dia `L` até ao dia `R`, incluindo ambos.

Escreve um programa que responda a todas as consultas.

## Entrada

A primeira linha contém dois inteiros, `N` e `Q`, separados por um espaço, correspondentes ao número de dias registados e ao número de consultas.

A segunda linha contém `N` inteiros não negativos, separados por espaços, correspondentes aos consumos diários em Wh.

As `Q` linhas seguintes contêm dois inteiros, `L` e `R`, que identificam o primeiro e o último dia do intervalo a consultar. Os dias são numerados a partir de 1.

## Saída

Para cada consulta, apresenta uma linha com o consumo total no intervalo indicado, incluindo os dois dias.

## Restrições

`1 ≤ N, Q ≤ 100000`  
`0 ≤ consumo_i ≤ 1000000`  
`1 ≤ L ≤ R ≤ N`

## Exemplos

**Exemplo 1**

#### Entrada

    6 4
    3 5 2 4 1 6
    1 3
    2 5
    4 4
    1 6

#### Saída

    10
    12
    4
    21

**Exemplo 2**

#### Entrada

    5 3
    0 0 8 0 2
    1 2
    3 5
    5 5

#### Saída

    0
    10
    2

**Exemplo 3**

#### Entrada

    1 2
    999999
    1 1
    1 1

#### Saída

    999999
    999999

[Enunciado original em HTML](Description.html)
