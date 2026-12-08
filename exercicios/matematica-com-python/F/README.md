# F — Método de Hondt com Número Variável de Equipas e Mandatos

![Várias equipas com gráfico de votos e lugares a distribuir](esquema.png)

O clube de robótica da escola vai realizar uma nova eleição para a direção. Desta vez, **o número de equipas e o número de mandatos podem variar**.

Pretende-se criar um programa que receba o número de equipas, os respetivos nomes e votos e o número de mandatos, aplicando o Método de Hondt para distribuir todos os mandatos.

Dividem-se os votos de cada equipa por 1, 2, 3, 4, etc.; os mandatos correspondem aos maiores quocientes. Por exemplo, com Alfa=300, Beta=200, Gama=100 e Delta=80 e cinco mandatos, os três primeiros quocientes vencedores são 300, 200 e 150. Para os dois mandatos seguintes há quocientes iguais a 100, atribuídos primeiro a Gama e depois a Beta, pelas regras de desempate definidas no problema.

| Divisor | Alfa (300) | Beta (200) | Gama (100) | Delta (80) |
|---------|------------|------------|------------|------------|
| 1       | 300        | 200        | 100        | 80         |
| 2       | 150        | 100        | 50         | 40         |
| 3       | 100        | 66,67      | 33,33      | 26,67      |
| 4       | 75         | 50         | 25         | 20         |
| 5       | 60         | 40         | 20         | 16         |

Em cada atribuição, o quociente de uma equipa corresponde a **votos / (mandatos já recebidos + 1)**. Em empate escolhe-se primeiro a equipa com menos votos totais e, persistindo igualdade, a que tiver o nome alfabeticamente menor. Estes critérios aplicam-se em todas as atribuições como convenção deste exercício escolar; na aplicação legal portuguesa, a regra da lista menos votada refere-se ao empate no último mandato.

## Entrada

Na primeira linha, um inteiro `N`, o número de equipas. Nas `N` linhas seguintes, os nomes das equipas, um por linha. Nas `N` linhas seguintes, os votos de cada equipa, pela mesma ordem. Na última linha, um inteiro `M`, o número de mandatos a distribuir.

## Saída

Apresentar exatamente `N` linhas. Em cada uma, mostrar o nome da equipa, tal como foi lido, seguido de um espaço e do número inteiro de mandatos recebidos.

As equipas devem aparecer pela ordem em que foram introduzidas, incluindo as que não receberam mandatos. Não apresentar títulos, mensagens adicionais nem quocientes intermédios.

## Restrições

- 3 ≤ N ≤ 20.
- 1 ≤ votos de cada equipa ≤ 100 000.
- 1 ≤ M ≤ 50.
- Nomes diferentes, com uma única palavra, sem espaços nem acentos; começam por maiúscula e continuam com minúsculas.
- Uma equipa pode ter zero ou vários mandatos. A soma dos mandatos atribuídos tem de ser M.
- Os quocientes devem ser comparados exatamente, sem arredondamentos que alterem a distribuição.

## Exemplos

**Exemplo 1**

#### Entrada

    4
    Alfa
    Beta
    Gama
    Delta
    300
    200
    100
    80
    5

#### Saída

    Alfa 2
    Beta 2
    Gama 1
    Delta 0

**Exemplo 2**

#### Entrada

    3
    Alfa
    Beta
    Gama
    500
    100
    50
    4

#### Saída

    Alfa 4
    Beta 0
    Gama 0

**Exemplo 3**

#### Entrada

    3
    Gama
    Beta
    Alfa
    120
    120
    120
    2

#### Saída

    Gama 0
    Beta 1
    Alfa 1

## Nota

Começar com zero mandatos em todas as equipas. Em cada atribuição, calcular votos/(mandatos já recebidos + 1) e escolher o maior. Em igualdade de quocientes, escolher a equipa com menos votos totais e, persistindo igualdade, a equipa de nome alfabeticamente menor. Esta convenção escolar é aplicada em todas as atribuições para garantir resultado único; a regra legal portuguesa da lista menos votada aplica-se ao empate no último mandato.

[Enunciado original em HTML](Description.html)
