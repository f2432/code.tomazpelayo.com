# B — Distribuição de Mandatos pelo Método de Hondt

![Duas equipas e dois lugares para distribuir](esquema.png)

O clube de robótica da escola tem **2 mandatos para a direção** e duas equipas concorrentes. A Equipa Alfa obteve 300 votos e a Equipa Beta obteve 100 votos.

Pretende-se aplicar o **Método de Hondt** para distribuir os dois mandatos. Este método transforma votos em mandatos através de quocientes sucessivos: divide-se o número de votos de cada equipa por 1, 2, 3, etc. e atribuem-se os mandatos aos quocientes maiores.

Neste exercício com dois mandatos, para 300 e 100 votos, os quocientes são 300 e 150 para Alfa, e 100 e 50 para Beta. Assim, os dois maiores são de Alfa, que recebe os dois mandatos.

Consegues criar um programa que determine quantos mandatos recebe cada equipa para diferentes valores de votos?

Para o exemplo, os quocientes dos dois divisores são:

| Divisor | Alfa | Beta |
|---------|------|------|
| 1       | 300  | 100  |
| 2       | 150  | 50   |

Em cada atribuição, o quociente de uma equipa corresponde a **votos / (mandatos já recebidos + 1)**. Em empate escolhe-se primeiro a equipa com menos votos totais e, persistindo igualdade, a que tiver o nome alfabeticamente menor. Estes critérios aplicam-se em todas as atribuições como convenção deste exercício escolar; na aplicação legal portuguesa, a regra da lista menos votada refere-se ao empate no último mandato.

## Entrada

Dois números inteiros, um por linha: primeiro os votos da Equipa Alfa; depois os votos da Equipa Beta.

## Saída

Apresentar exatamente duas linhas, com nome da equipa e mandatos, separados por um espaço, pela ordem `Alfa` e `Beta`.

Não apresentar títulos nem cálculos intermédios. A soma dos mandatos deve ser 2.

## Restrições

- 1 ≤ votos de cada equipa ≤ 100 000.
- Existem exatamente duas equipas e dois mandatos.
- Comparar quocientes sem arredondamento.

## Exemplos

**Exemplo 1**

#### Entrada

    300
    100

#### Saída

    Alfa 2
    Beta 0

**Exemplo 2**

#### Entrada

    200
    150

#### Saída

    Alfa 1
    Beta 1

**Exemplo 3**

#### Entrada

    100
    200

#### Saída

    Alfa 1
    Beta 1

## Nota

Inicialmente cada equipa tem zero mandatos. Em cada atribuição, calcula-se o quociente dividindo os votos pelos mandatos já recebidos mais um. Em igualdade de quocientes, escolhe-se a equipa com menos votos totais; se também forem iguais, escolhe-se `Alfa`, pela ordem alfabética. Este último critério é uma convenção escolar. O critério português da lista menos votada aplica-se legalmente ao empate no último mandato.

Para aprofundar o tema, podes consultar <a href="https://www.cne.pt/content/metodo-de-hondt" target="_blank" rel="noopener noreferrer">Método de Hondt — Comissão Nacional de Eleições</a> e <a href="https://docs.python.org/3/tutorial/controlflow.html" target="_blank" rel="noopener noreferrer">Ciclos e condições em Python — documentação oficial</a>.

[Enunciado original em HTML](Description.html)
