# A — Eleição do Delegado de Turma

![Duas candidaturas, urna e gráfico de percentagens de votos](esquema.png)

Numa turma do 10.º ano, houve eleições para delegado de turma. Concorreram dois alunos e votaram 25 alunos no total. A Beatriz obteve 14 votos.

Consegues criar um pequeno programa em Python que calcule a percentagem de votos da Beatriz e verifique se ela venceu logo à primeira volta por **maioria absoluta (mais de 50% dos votos)**?

Para tornar o programa aplicável a outras eleições, considera que o número total de votos e os votos da Beatriz podem variar. Todos os votos são válidos e cada aluno votou num dos dois candidatos.

A percentagem da Beatriz obtém-se dividindo os votos que recebeu pelo total de votos e multiplicando o resultado por 100. Se tiver mais de metade dos votos, vence por maioria absoluta; com menos de metade, vence o outro candidato; com metade exata, existe empate.

## Entrada

Dois números inteiros, um por linha: primeiro, o número total de votos válidos; segundo, os votos recebidos pela Beatriz.

## Saída

Na primeira linha, apresentar `TOTAL X`, substituindo `X` pelo número total de votos.

Na segunda linha, apresentar `Beatriz P`, sendo `P` a percentagem com **uma casa decimal** e ponto como separador decimal, sem o símbolo %.

Se a Beatriz tiver maioria absoluta, apresentar `VENCEDOR` e, na linha seguinte, `Beatriz`. Se vencer o outro candidato, apresentar `VENCEDOR` e, na linha seguinte, `Outro`. Se houver empate, apresentar apenas `EMPATE`. Não apresentar mensagens adicionais.

## Restrições

- 1 ≤ total de votos ≤ 100 000.
- 0 ≤ votos da Beatriz ≤ total de votos.
- Todos os votos são atribuídos a um dos dois candidatos. Exatamente 50% não é maioria absoluta.

## Exemplos

**Exemplo 1**

#### Entrada

    25
    14

#### Saída

    TOTAL 25
    Beatriz 56.0
    VENCEDOR
    Beatriz

**Exemplo 2**

#### Entrada

    25
    11

#### Saída

    TOTAL 25
    Beatriz 44.0
    VENCEDOR
    Outro

**Exemplo 3**

#### Entrada

    24
    12

#### Saída

    TOTAL 24
    Beatriz 50.0
    EMPATE

## Nota

A decisão sobre a maioria absoluta deve usar os votos efetivos, e não a percentagem arredondada. O exercício pode ser resolvido com variáveis, operações aritméticas e `if`/`else`.

Para aprofundar o tema, podes consultar <a href="https://pt.wikipedia.org/wiki/Maioria_absoluta" target="_blank" rel="noopener noreferrer">Maioria absoluta — Wikipédia</a> e <a href="https://docs.python.org/3/tutorial/controlflow.html" target="_blank" rel="noopener noreferrer">Condições em Python — documentação oficial</a>.

[Enunciado original em HTML](Description.html)
