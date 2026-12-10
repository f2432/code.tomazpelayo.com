# D — Método de Hondt com Três Equipas e Quatro Mandatos

![Três equipas a disputar quatro lugares](esquema.png)

O clube de robótica da escola vai realizar uma nova eleição para a sua direção. Desta vez existem **4 mandatos** para distribuir por três equipas: **Alfa, Beta e Gama**.

Pretende-se aplicar o Método de Hondt, comparando sucessivamente os quocientes de cada equipa e atribuindo os quatro mandatos.

Considera Alfa com 300 votos, Beta com 200 e Gama com 100. Os primeiros três mandatos correspondem aos quocientes 300, 200 e 150. Para o quarto existe empate a 100 entre as três equipas; segundo o desempate deste exercício, o mandato vai para Gama, a equipa com menos votos totais. O resultado é 2 para Alfa, 1 para Beta e 1 para Gama.

| Divisor | Alfa | Beta  | Gama  |
|---------|------|-------|-------|
| 1       | 300  | 200   | 100   |
| 2       | 150  | 100   | 50    |
| 3       | 100  | 66,67 | 33,33 |
| 4       | 75   | 50    | 25    |

Em cada atribuição, o quociente de uma equipa corresponde a **votos / (mandatos já recebidos + 1)**. Em empate escolhe-se primeiro a equipa com menos votos totais e, persistindo igualdade, a que tiver o nome alfabeticamente menor. Estes critérios aplicam-se em todas as atribuições como convenção deste exercício escolar; na aplicação legal portuguesa, a regra da lista menos votada refere-se ao empate no último mandato.

## Entrada

Três números inteiros, um por linha, correspondentes aos votos das equipas Alfa, Beta e Gama, por esta ordem.

## Saída

Apresentar três linhas, cada uma com o nome da equipa e o número de mandatos recebidos, separados por um espaço, pela ordem `Alfa`, `Beta`, `Gama`.

Não apresentar títulos nem cálculos intermédios. A soma dos valores deve ser 4.

## Restrições

- 1 ≤ votos de cada equipa ≤ 100 000.
- Exatamente três equipas e quatro mandatos.
- Uma equipa pode receber vários ou nenhum mandato. Comparar quocientes sem arredondamentos.

## Exemplos

**Exemplo 1**

#### Entrada

    300
    200
    100

#### Saída

    Alfa 2
    Beta 1
    Gama 1

**Exemplo 2**

#### Entrada

    500
    100
    50

#### Saída

    Alfa 4
    Beta 0
    Gama 0

**Exemplo 3**

#### Entrada

    100
    300
    200

#### Saída

    Alfa 1
    Beta 2
    Gama 1

## Nota

Inicialmente todas as equipas têm zero mandatos. Para escolher o próximo mandato, compara-se votos/(mandatos já recebidos + 1). Empates entre quocientes são resolvidos pela equipa com menos votos totais; se ainda houver empate, pelo nome alfabeticamente menor. Estes critérios são aplicados em cada atribuição como convenção escolar para garantir um resultado único.

[Enunciado original em HTML](Description.html)
