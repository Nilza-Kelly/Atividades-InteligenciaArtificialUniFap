
# Lista de Exercícios: Lista de Revisão AVP2

# Árvores de decisão

## Enunciado
Questão 1. Explique o que é uma árvore de decisão. Na sua resposta, diga o que são a raiz, os nós internos e as folhas, e descreva como a árvore faz a previsão para um novo exemplo.

**Resposta:**

Uma árvore de decisão é um modelo que faz previsões por meio de uma sequência de perguntas sobre os atributos dos dados (por exemplo, "idade ≤ 30?").

- Raiz: é o primeiro nó da árvore, que recebe todos os exemplos e faz a primeira pergunta.

- Nós internos: são os nós intermediários. Cada um testa um atributo e envia o exemplo para um dos filhos de acordo com a resposta.

- Folhas: são os nós finais, que não fazem mais perguntas e guardam a resposta (uma classe ou um valor).

Para prever um novo exemplo, ele começa na raiz, responde a cada pergunta e segue o ramo correspondente até chegar a uma folha. A previsão é a resposta dessa folha. Na classificação, é a classe mais frequente entre os exemplos de treino que chegaram até ela.

## Enunciado
Questão 2. Desenhe uma árvore de decisão que represente cada uma das funções lógicas abaixo, em que A e B são atributos binários (verdadeiro ou falso):

a) A ∧ B (E);

b) A ∨ B (OU);

c) A XOR B (verdadeiro quando exatamente um dos dois é verdadeiro).

**Resposta:**

| A | B | A ∧ B | A ∨ B | A XOR B |
| --- | --- | --- | --- | --- |
| F | F | F | F | F |
| F | V | F | V | V |
| V | F | F | V | V |
| V | V | V | V | F |

a) A ∧ B

```
        A?
      /    \
     F      V
     |      |
   Falso    B?
           /  \
          F    V
       Falso  Verdadeiro
```

b) A ∨ B

```
        A?
      /    \
     F      V
     |      |
     B?   Verdadeiro
    /  \
   F    V
Falso  Verdadeiro
```

c) A XOR B

```
            A?
         /      \
        F        V
        |        |
        B?       B?
       /  \     /  \
      F    V   F    V
   Falso Verd. Verd. Falso
```

No XOR, saber apenas o valor de A não é suficiente, por isso B precisa ser testado nos dois ramos.

## Enunciado
Questão 3. A impureza Gini de um nó é G = 1 − ∑n k=1 pk², em que pk é a proporção de exemplos da classe k no nó e n é o número de classes. Calcule o Gini dos nós abaixo, em que cada vetor indica o número de exemplos de cada classe:

a) [10, 0];

b) [5, 5];

c) [8, 2];

d) [2, 2, 4].

Qual deles é o mais puro? Qual é o mais impuro?

**Resposta:**

a) [10, 0]

Total = 10

p1 = 10/10 = 1 e p2 = 0/10 = 0

G = 1 − (1² + 0²)

G = 1 − 1

G = 0

b) [5, 5]

Total = 10

p1 = 5/10 = 0,5 e p2 = 5/10 = 0,5

G = 1 − (0,5² + 0,5²)

G = 1 − (0,25 + 0,25)

G = 1 − 0,5

G = 0,5

c) [8, 2]

Total = 10

p1 = 8/10 = 0,8 e p2 = 2/10 = 0,2

G = 1 − (0,8² + 0,2²)

G = 1 − (0,64 + 0,04)

G = 1 − 0,68

G = 0,32

d) [2, 2, 4]

Total = 8

p1 = 2/8 = 0,25, p2 = 2/8 = 0,25 e p3 = 4/8 = 0,5

G = 1 − (0,25² + 0,25² + 0,5²)

G = 1 − (0,0625 + 0,0625 + 0,25)

G = 1 − 0,375

G = 0,625

O nó mais puro é o a) [10, 0], com G = 0. O mais impuro é o d) [2, 2, 4], com G = 0,625.

## Enunciado
Questão 4. A entropia de um nó é H = − ∑n k=1 pk log2(pk), considerando 0 · log2 0 = 0. Calcule a entropia dos nós [8, 0], [4, 4] e [2, 6]. Use log2 3 ≈ 1,585. Em seguida, compare a entropia e o Gini: o que as duas medidas têm em comum?

**Resposta:**

[8, 0]

p1 = 8/8 = 1 e p2 = 0

H = −(1 · log2 1 + 0 · log2 0)

H = −(1 · 0 + 0)

H = 0

[4, 4]

p1 = 4/8 = 0,5 e p2 = 0,5

log2 0,5 = −1

H = −(0,5 · (−1) + 0,5 · (−1))

H = −(−0,5 − 0,5)

H = 1

[2, 6]

p1 = 2/8 = 0,25 e p2 = 6/8 = 0,75

log2 0,25 = −2

log2 0,75 = log2 3 − log2 4 = 1,585 − 2 = −0,415

H = −(0,25 · (−2) + 0,75 · (−0,415))

H = −(−0,5 − 0,311)

H ≈ 0,811

As duas medidas avaliam a impureza de um nó. Ambas valem 0 quando o nó é puro (todos os exemplos são da mesma classe) e atingem o valor máximo quando as classes estão igualmente misturadas (com 2 classes, Gini = 0,5 e entropia = 1).

## Enunciado
Questão 5. Um nó de uma árvore tem 12 exemplos: 6 da classe A e 6 da classe B. Uma divisão envia 4 exemplos para a esquerda (4 da classe A e nenhum da classe B) e 8 para a direita (2 da classe A e 6 da classe B). O custo de uma divisão no CART é

J = (mesq/m) Gesq + (mdir/m) Gdir,

em que m é o número de exemplos do nó dividido, mesq e mdir são os números de exemplos em cada filho, e Gesq e Gdir são as impurezas Gini dos filhos.

a) Calcule o Gini do nó antes da divisão.

b) Calcule o Gini de cada filho.

c) Calcule o custo J da divisão.

d) A divisão reduziu a impureza? Justifique.

**Resposta:**

a) Nó [6, 6]

p(A) = 6/12 = 0,5 e p(B) = 6/12 = 0,5

G = 1 − (0,25 + 0,25)

G = 0,5

b) Esquerda [4, 0]

p(A) = 4/4 = 1 e p(B) = 0

Gesq = 1 − (1 + 0) = 0

Direita [2, 6]

p(A) = 2/8 = 0,25 e p(B) = 6/8 = 0,75

Gdir = 1 − (0,0625 + 0,5625)

Gdir = 1 − 0,625

Gdir = 0,375

c) J = (4/12) · 0 + (8/12) · 0,375

J = 0 + 3/12

J = 0,25

d) Sim. A impureza caiu de 0,5 (nó antes da divisão) para 0,25 (custo J da divisão), ou seja, os filhos ficaram mais puros que o nó original.

## Enunciado
Questão 6. Um nó tem 10 exemplos: 5 clientes que compraram e 5 que não compraram. Duas divisões estão sendo avaliadas:

• Divisão 1: esquerda com 5 exemplos (4 compraram e 1 não); direita com 5 exemplos (1 comprou e 4 não).

• Divisão 2: esquerda com 2 exemplos (2 compraram); direita com 8 exemplos (3 compraram e 5 não).

Calcule o custo J de cada divisão e diga qual delas o CART escolhe. Justifique.

**Resposta:**

Divisão 1:

Esquerda [4, 1]: p = 4/5 = 0,8 e 1/5 = 0,2

G = 1 − (0,64 + 0,04) = 0,32

Direita [1, 4]: p = 0,2 e 0,8

G = 1 − (0,04 + 0,64) = 0,32

J1 = (5/10) · 0,32 + (5/10) · 0,32

J1 = 0,16 + 0,16

J1 = 0,32

Divisão 2:

Esquerda [2, 0]: nó puro, G = 0

Direita [3, 5]: p = 3/8 = 0,375 e 5/8 = 0,625

G = 1 − (0,140625 + 0,390625)

G = 1 − 0,53125

G ≈ 0,469

J2 = (2/10) · 0 + (8/10) · 0,469

J2 = 0 + 0,375

J2 = 0,375

O CART escolhe a Divisão 1, pois ela tem o menor custo (0,32 < 0,375). A Divisão 2 gera um filho puro, mas ele tem apenas 2 exemplos, enquanto o filho maior, que pesa 80% no custo, continua bastante misturado.

## Enunciado
Questão 7. Considere a árvore de decisão abaixo, treinada com 150 flores. Em cada folha, o vetor indica quantas flores de treino de cada espécie [setosa, versicolor, virginica] chegaram até ela:

• raiz: comprimento da pétala ≤ 2,45 cm? Se sim, folha [50, 0, 0];

• se não: largura da pétala ≤ 1,75 cm? Se sim, folha [0, 49, 5]; se não, folha [0, 1, 45].

Para cada flor abaixo, indique o caminho percorrido, a espécie prevista e a probabilidade estimada de cada espécie:

a) comprimento 1,4 cm e largura 0,2 cm;

b) comprimento 4,5 cm e largura 1,5 cm;

c) comprimento 6,0 cm e largura 2,2 cm.

**Resposta:**

A probabilidade de cada espécie é a quantidade dessa espécie na folha dividida pelo total de exemplos da folha.

a) 1,4 ≤ 2,45? Sim → folha [50, 0, 0] (total 50)

Setosa = 50/50 = 1; versicolor = 0; virginica = 0

Espécie prevista: setosa

b) 4,5 ≤ 2,45? Não → 1,5 ≤ 1,75? Sim → folha [0, 49, 5] (total 54)

Setosa = 0; versicolor = 49/54 ≈ 0,907; virginica = 5/54 ≈ 0,093

Espécie prevista: versicolor

c) 6,0 ≤ 2,45? Não → 2,2 ≤ 1,75? Não → folha [0, 1, 45] (total 46)

Setosa = 0; versicolor = 1/46 ≈ 0,022; virginica = 45/46 ≈ 0,978

Espécie prevista: virginica

## Enunciado
Questão 8. Árvores de decisão tendem ao overfitting quando crescem sem restrições. Explique o que cada hiperparâmetro abaixo controla e diga se, para regularizar mais o modelo, ele deve ser aumentado ou diminuído:

a) max_depth;

b) min_samples_split;

c) min_samples_leaf;

d) max_leaf_nodes.

**Resposta:**

a) max_depth: profundidade máxima da árvore. Para regularizar, deve ser diminuído.

b) min_samples_split: número mínimo de exemplos que um nó precisa ter para poder ser dividido. Para regularizar, deve ser aumentado.

c) min_samples_leaf: número mínimo de exemplos que cada folha precisa ter. Para regularizar, deve ser aumentado.

d) max_leaf_nodes: número máximo de folhas da árvore. Para regularizar, deve ser diminuído.

De forma geral, para regularizar diminuímos os hiperparâmetros max_ e aumentamos os min_.

## Enunciado
Questão 9. Em uma árvore de regressão, uma folha contém quatro exemplos de treino, com valores-alvo 10, 12, 14 e 20.

a) Qual valor a árvore prevê para um novo exemplo que chega a essa folha?

b) Qual é a diferença entre a previsão de uma árvore de regressão e a de uma árvore de classificação?

**Resposta:**

a) A previsão é a média dos valores da folha:

(10 + 12 + 14 + 20) / 4

56 / 4

14

b) A árvore de regressão prevê um valor numérico, que é a média dos valores-alvo da folha (e escolhe as divisões pelo erro quadrático, MSE). A árvore de classificação prevê uma classe, que é a classe mais frequente na folha (e escolhe as divisões pelo Gini ou pela entropia).

## Enunciado
Questão 10. Sobre as limitações das árvores de decisão:

a) Por que se diz que as fronteiras de decisão de uma árvore são ortogonais aos eixos? Que consequência isso tem quando os dados são rotacionados?

b) O que significa dizer que as árvores são modelos instáveis?

c) Cite uma forma de reduzir essa instabilidade.

**Resposta:**

a) Cada nó testa apenas um atributo por vez (por exemplo, x1 ≤ 3), o que gera cortes paralelos aos eixos. Por isso a fronteira de decisão tem formato de "escada". Quando os dados são rotacionados e a separação fica na diagonal, a árvore precisa de muitos degraus para aproximá-la, fica mais complexa e generaliza pior.

b) Significa que pequenas mudanças nos dados de treinamento podem gerar árvores muito diferentes.

c) Utilizar uma Floresta Aleatória, que combina as previsões de várias árvores e reduz essa variação.

# Ensembles e Florestas Aleatórias

## Enunciado
Questão 11. O que é um ensemble? Explique por que combinar vários preditores pode dar um resultado melhor do que usar o melhor deles sozinho, e por que é importante que os preditores sejam diferentes entre si.

**Resposta:**

Um ensemble é um conjunto de preditores cujas previsões são combinadas, por voto ou por média, para gerar a previsão final. Ele pode ser melhor que o melhor preditor sozinho porque os erros de cada modelo tendem a se compensar: quando um modelo erra, os outros podem acertar, e a decisão da maioria acerta mais. Para isso, os preditores precisam ser diferentes entre si, pois se forem muito parecidos vão errar nos mesmos exemplos e a combinação não trará ganho. Os erros precisam ser o mais independentes possível.

## Enunciado
Questão 12. Explique a diferença entre bagging e pasting. O que significa amostrar com reposição (bootstrap)?

**Resposta:**

Nos dois métodos, cada preditor é treinado com uma amostra aleatória do conjunto de treinamento. No bagging, a amostragem é feita com reposição. No pasting, a amostragem é feita sem reposição.

Amostrar com reposição (bootstrap) significa que, depois de sortear um exemplo, ele volta para o conjunto e pode ser sorteado novamente. Assim, a mesma amostra pode ter exemplos repetidos, e alguns exemplos podem não aparecer.

## Enunciado
Questão 13. Um conjunto de treino tem cinco exemplos, numerados de 1 a 5. Para cada amostra abaixo, diga se ela poderia ter sido gerada por bagging, por pasting ou pelos dois métodos. Justifique.

a) {1, 1, 3, 5, 5};

b) {2, 4, 5};

c) {3, 3, 3}.

**Resposta:**

a) Apenas bagging, pois há exemplos repetidos (1 e 5), o que só é possível com reposição.

b) Pelos dois métodos, pois não há repetição. O pasting nunca repete exemplos, e o bagging também pode, por acaso, sortear exemplos sem repetir.

c) Apenas bagging, pois o exemplo 3 aparece repetido.

## Enunciado
Questão 14. Um ensemble com sete classificadores recebe um novo exemplo, e as classes previstas são: A, B, A, C, A, B, A. Qual é a previsão do ensemble por voto majoritário? Quantos classificadores precisariam mudar de voto para B para que o resultado fosse B?

**Resposta:**

Contagem dos votos:

A = 4

B = 2

C = 1

A previsão por voto majoritário é A.

Mudando votos de A para B:

1 mudança: A = 3 e B = 3 (empate)

2 mudanças: A = 2 e B = 4 (B vence)

São necessários 2 classificadores mudando o voto de A para B.

## Enunciado
Questão 15. Três classificadores estimam as probabilidades das classes [1, 2, 3] para um novo exemplo:

• classificador 1: [0,9; 0,1; 0,0];

• classificador 2: [0,4; 0,5; 0,1];

• classificador 3: [0,4; 0,5; 0,1].

a) Qual classe cada classificador escolhe sozinho? Qual é o resultado do voto majoritário?

b) Calcule a média das probabilidades de cada classe. Qual classe é escolhida por esse critério?

c) Explique por que os dois critérios deram resultados diferentes.

**Resposta:**

a) Classificador 1: classe 1 (0,9)

Classificador 2: classe 2 (0,5)

Classificador 3: classe 2 (0,5)

Voto majoritário: classe 2 (2 votos contra 1)

b) Classe 1 = (0,9 + 0,4 + 0,4) / 3 = 1,7 / 3 ≈ 0,567

Classe 2 = (0,1 + 0,5 + 0,5) / 3 = 1,1 / 3 ≈ 0,367

Classe 3 = (0,0 + 0,1 + 0,1) / 3 = 0,2 / 3 ≈ 0,067

Pela média das probabilidades, a classe escolhida é a classe 1.

c) O voto majoritário considera apenas a classe escolhida por cada classificador, e cada voto tem o mesmo peso. A média das probabilidades considera a confiança de cada um. O classificador 1 estava muito confiante na classe 1 (0,9), enquanto os classificadores 2 e 3 estavam quase indecisos (0,5 contra 0,4). Por isso a média favoreceu a classe 1.

## Enunciado
Questão 16. Explique a ideia do boosting. Em que ele difere do bagging quanto à forma de treinar os preditores?

**Resposta:**

No boosting, os preditores são treinados em sequência, e cada novo preditor tenta corrigir os erros do anterior, dando mais atenção aos exemplos que foram errados. No bagging, os preditores são treinados de forma independente, cada um com sua própria amostra, e podem ser treinados em paralelo. No boosting, o treinamento é sequencial, porque cada preditor depende do resultado do anterior.

## Enunciado
Questão 17. No AdaBoost, um primeiro classificador fraco é treinado com cinco exemplos de pesos iguais e erra os exemplos 2 e 5.

a) O que acontece com os pesos dos exemplos 2 e 5 antes do treino do segundo classificador? E com os pesos dos demais?

b) Qual é o efeito disso no segundo classificador?

c) Como o classificador final é obtido a partir dos classificadores fracos?

**Resposta:**

a) Os pesos dos exemplos 2 e 5, que foram classificados errado, aumentam. Os pesos dos exemplos 1, 3 e 4 diminuem em relação aos demais após a normalização.

Exemplo numérico:

Pesos iniciais = 1/5 = 0,2 para cada exemplo

Erro = 2/5 = 0,4

Fator para os exemplos errados = (1 − 0,4) / 0,4 = 1,5

Exemplos errados: 0,2 · 1,5 = 0,3

Soma dos pesos = 0,3 + 0,3 + 0,2 + 0,2 + 0,2 = 1,2

Normalizando (dividindo por 1,2):

Exemplos 2 e 5: 0,3 / 1,2 = 0,25

Exemplos 1, 3 e 4: 0,2 / 1,2 ≈ 0,167

b) O segundo classificador vai dar mais importância aos exemplos 2 e 5 e tentar classificá-los corretamente.

c) O classificador final é obtido por um voto ponderado de todos os classificadores fracos. Cada classificador recebe um peso de acordo com o seu desempenho, então os classificadores que acertam mais têm mais influência na decisão final.

## Enunciado
Questão 18. Sobre o stacking:

a) O que é o blender (ou meta learner) e o que ele recebe como entrada?

b) Três regressores preveem 3,1, 2,7 e 2,9 para um novo exemplo. O blender treinado é ŷ = 0,5 p1 + 0,2 p2 + 0,3 p3, em que p1, p2 e p3 são as previsões dos três regressores, nessa ordem. Qual é a previsão final?

c) Em que o stacking difere de simplesmente tirar a média das previsões?

**Resposta:**

a) O blender (ou meta learner) é um modelo treinado para combinar as previsões dos outros modelos. A entrada dele são as previsões dos preditores da primeira camada, e não os dados originais.

b) ŷ = 0,5 · 3,1 + 0,2 · 2,7 + 0,3 · 2,9

ŷ = 1,55 + 0,54 + 0,87

ŷ = 2,96

c) Na média simples, todos os modelos têm o mesmo peso (aqui daria (3,1 + 2,7 + 2,9) / 3 = 2,9). No stacking, a forma de combinar as previsões é aprendida a partir dos dados, ou seja, o blender aprende em quais modelos confiar mais.

## Enunciado
Questão 19. Uma Floresta Aleatória será treinada em um conjunto de dados com N = 1000 exemplos e M = 20 características.

a) Descreva como são escolhidos os dados usados para treinar cada árvore.

b) Por que usar apenas um subconjunto das características em cada árvore ajuda o ensemble?

c) Como a floresta faz a previsão para um novo exemplo em um problema de classificação?

**Resposta:**

a) Cada árvore é treinada com uma amostra bootstrap: são sorteados 1000 exemplos com reposição a partir dos 1000 exemplos originais. Assim, alguns exemplos aparecem repetidos e outros ficam de fora.

b) Se todas as árvores pudessem usar todas as características, elas tenderiam a escolher sempre os mesmos atributos mais fortes e ficariam parecidas. Usando apenas um subconjunto aleatório das características (por exemplo, √20 ≈ 4), as árvores ficam mais diferentes entre si, e seus erros se compensam melhor no ensemble.

c) Cada árvore prevê uma classe, e a floresta escolhe a classe mais votada (ou a classe com maior probabilidade média).

## Enunciado
Questão 20. Compare uma única árvore de decisão com uma Floresta Aleatória quanto a: (i) interpretabilidade; (ii) estabilidade diante de pequenas mudanças no conjunto de treino; (iii) tendência ao overfitting; (iv) custo de treino e de previsão.

**Resposta:**

| Critério | Árvore de decisão | Floresta Aleatória |
| --- | --- | --- |
| Interpretabilidade | Alta, as regras podem ser lidas | Baixa, são muitas árvores |
| Estabilidade | Instável | Mais estável |
| Tendência ao overfitting | Alta | Menor |
| Custo de treino e previsão | Baixo | Alto |

# Máquinas de Vetores de Suporte (SVM)

## Enunciado
Questão 21. Explique a ideia central do SVM linear. Na sua resposta, defina hiperplano de separação, margem e vetores de suporte, e diga o que o SVM procura maximizar.

**Resposta:**

O SVM linear procura a reta (ou hiperplano) que separa as classes com a maior distância possível entre elas.

- Hiperplano de separação: é a fronteira de decisão que separa as classes, definida por w · x + b = 0.

- Margem: é a distância entre as bordas f(x) = +1 e f(x) = −1, ou seja, a "faixa" livre entre as classes. A largura é 2/‖w‖.

- Vetores de suporte: são os exemplos que ficam sobre as bordas da margem. São eles que definem a posição da fronteira.

O SVM procura maximizar a margem.

## Enunciado
Questão 22. Um SVM linear tem função de decisão f(x) = w · x + b, com w = (3, 4) e b = −5. Um ponto é classificado como +1 se f(x) ≥ 0 e como −1 caso contrário. As bordas da margem são as retas f(x) = ±1, e a largura da margem é 2/‖w‖.

a) Calcule ‖w‖ e a largura da margem.

b) Calcule f(x) e indique a classe dos pontos A = (1, 1), B = (0, 1) e C = (1; 0,5).

c) Qual desses pontos está sobre uma borda da margem? Qual está sobre a fronteira de decisão?

**Resposta:**

a) ‖w‖ = √(3² + 4²)

‖w‖ = √(9 + 16)

‖w‖ = √25

‖w‖ = 5

Largura da margem = 2/5 = 0,4

b) f(x) = 3x1 + 4x2 − 5

A = (1, 1): f = 3 · 1 + 4 · 1 − 5 = 3 + 4 − 5 = 2 → classe +1

B = (0, 1): f = 3 · 0 + 4 · 1 − 5 = 0 + 4 − 5 = −1 → classe −1

C = (1; 0,5): f = 3 · 1 + 4 · 0,5 − 5 = 3 + 2 − 5 = 0 → classe +1 (pois f(x) ≥ 0)

c) O ponto B está sobre uma borda da margem, pois f(B) = −1. O ponto C está sobre a fronteira de decisão, pois f(C) = 0.

## Enunciado
Questão 23. Um SVM linear tem w = (0, 2) e b = −4, isto é, f(x) = 2x2 − 4.

a) Desenhe, no plano (x1, x2), a fronteira de decisão e as duas bordas da margem. Qual é a largura da margem?

b) Marque os pontos A = (1, 3), B = (4; 2,5), C = (2; 2,2) e D = (3, 1) e calcule f(x) para cada um.

c) Para cada ponto, diga a classe atribuída e se ele está fora da margem, sobre uma borda ou dentro da margem.

**Resposta:**

a) Fronteira de decisão: 2x2 − 4 = 0 → 2x2 = 4 → x2 = 2

Borda superior: 2x2 − 4 = 1 → 2x2 = 5 → x2 = 2,5

Borda inferior: 2x2 − 4 = −1 → 2x2 = 3 → x2 = 1,5

```
x2
 3  |   A•
2,5 |- - - - - - - - B• - -   borda (f = +1)
2,2 |        C•
 2  |──────────────────────   fronteira (f = 0)
1,5 |- - - - - - - - - - - -   borda (f = −1)
 1  |            D•
    +----------------------- x1
        1    2    3    4
```

‖w‖ = √(0² + 2²) = √4 = 2

Largura da margem = 2/2 = 1

b) A = (1, 3): f = 2 · 3 − 4 = 2

B = (4; 2,5): f = 2 · 2,5 − 4 = 1

C = (2; 2,2): f = 2 · 2,2 − 4 = 0,4

D = (3, 1): f = 2 · 1 − 4 = −2

c)

| Ponto | f(x) | Classe | Posição |
| --- | --- | --- | --- |
| A | 2 | +1 | Fora da margem |
| B | 1 | +1 | Sobre a borda |
| C | 0,4 | +1 | Dentro da margem |
| D | −2 | −1 | Fora da margem |

## Enunciado
Questão 24. Dois SVMs lineares separam corretamente o mesmo conjunto de dados. O primeiro tem w1 = (3, 4) e o segundo tem w2 = (6, 8).

a) Calcule a largura da margem de cada um.

b) Qual é a relação entre ‖w‖ e a largura da margem?

c) Por que o treino do SVM procura o menor ‖w‖ possível?

**Resposta:**

a) ‖w1‖ = √(9 + 16) = √25 = 5 → margem = 2/5 = 0,4

‖w2‖ = √(36 + 64) = √100 = 10 → margem = 2/10 = 0,2

b) São inversamente proporcionais: quanto maior ‖w‖, menor a margem, pois a margem é 2/‖w‖. Quando ‖w‖ dobrou, a margem caiu pela metade.

c) Porque minimizar ‖w‖ é o mesmo que maximizar a margem, que é o objetivo do SVM. Uma margem maior tende a generalizar melhor para novos dados.

## Enunciado
Questão 25. Explique a diferença entre SVM de margem rígida e SVM de margem suave. Dê um exemplo de situação em que a margem rígida não funciona ou dá um resultado ruim.

**Resposta:**

No SVM de margem rígida, nenhum exemplo pode ficar dentro da margem ou do lado errado da fronteira. No SVM de margem suave, algumas violações da margem são permitidas, buscando um equilíbrio entre uma margem larga e poucos erros.

A margem rígida não funciona quando os dados não são linearmente separáveis, por exemplo, quando existe um ponto de uma classe no meio dos pontos da outra classe. Também dá um resultado ruim quando existe um outlier próximo da outra classe, pois a margem fica muito estreita e o modelo generaliza mal.

## Enunciado
Questão 26. No SVM de margem suave, o parâmetro C penaliza as violações da margem.

a) O que acontece com a largura da margem e com o número de violações quando C é muito grande? E quando é muito pequeno?

b) Se um SVM apresenta overfitting, C deve ser aumentado ou diminuído? Justifique.

**Resposta:**

a) Quando C é muito grande, as violações são muito penalizadas, então a margem fica mais estreita e há poucas violações. Quando C é muito pequeno, as violações são pouco penalizadas, então a margem fica mais larga e há mais violações.

b) C deve ser diminuído. Assim o modelo aceita algumas violações no treinamento em troca de uma margem maior, o que reduz o overfitting e melhora a generalização.

## Enunciado
Questão 27. Um SVM linear foi treinado e tem três vetores de suporte. Considere duas mudanças no conjunto de treino, feitas uma de cada vez: (i) remover um ponto corretamente classificado e muito distante da margem; (ii) remover um dos vetores de suporte. Em qual dos casos a fronteira de decisão pode mudar? Justifique.

**Resposta:**

A fronteira de decisão pode mudar apenas no caso (ii). A fronteira do SVM é definida somente pelos vetores de suporte. Um ponto distante da margem não influencia a posição da fronteira, então removê-lo não muda nada. Já remover um vetor de suporte pode mudar a margem e a posição da fronteira.

## Enunciado
Questão 28. Em um conjunto de dados, os pontos da classe A são (1, 0) e (0, −1), e os pontos da classe B são (3, 0), (0, 3) e (−3, 0).

a) Desenhe os pontos no plano. Existe uma reta que separe as duas classes?

b) Calcule a nova característica ϕ(x) = x1² + x2² para cada ponto.

c) Usando apenas ϕ(x), proponha um limiar que separe as duas classes.

d) Relacione esse exercício com a ideia de kernel no SVM.

**Resposta:**

a)

```
            x2
             3 B
             |
             |
 B ----------+--A------- B   x1
-3           |  1        3
            -1 A
```

Os pontos da classe A estão próximos da origem, e os pontos da classe B estão ao redor deles. Não existe uma reta que separe as duas classes.

b)

(1, 0): ϕ = 1² + 0² = 1

(0, −1): ϕ = 0² + (−1)² = 1

(3, 0): ϕ = 3² + 0² = 9

(0, 3): ϕ = 0² + 3² = 9

(−3, 0): ϕ = (−3)² + 0² = 9

c) Qualquer limiar entre 1 e 9. Por exemplo: ϕ(x) < 5 → classe A e ϕ(x) ≥ 5 → classe B.

d) A ideia do kernel é transformar os dados para um novo espaço em que eles se tornam linearmente separáveis. No espaço original, o limiar x1² + x2² = 5 corresponde a um círculo, ou seja, uma fronteira não linear. O kernel permite que o SVM faça isso sem calcular a transformação explicitamente.

## Enunciado
Questão 29. Considere o kernel polinomial K(x, y) = (x · y)² e a transformação ϕ(x1, x2) = (x1², √2 x1x2, x2²). Para x = (2, 1) e y = (1, 3):

a) calcule K(x, y) diretamente;

b) calcule ϕ(x), ϕ(y) e o produto interno ϕ(x) · ϕ(y);

c) compare os dois resultados e explique qual é a vantagem de usar o kernel.

**Resposta:**

a) x · y = 2 · 1 + 1 · 3 = 2 + 3 = 5

K(x, y) = 5² = 25

b) ϕ(x) = (2², √2 · 2 · 1, 1²) = (4, 2√2, 1)

ϕ(y) = (1², √2 · 1 · 3, 3²) = (1, 3√2, 9)

ϕ(x) · ϕ(y) = 4 · 1 + 2√2 · 3√2 + 1 · 9

ϕ(x) · ϕ(y) = 4 + 6 · 2 + 9

ϕ(x) · ϕ(y) = 4 + 12 + 9

ϕ(x) · ϕ(y) = 25

c) Os dois resultados são iguais (25). A vantagem do kernel é calcular o produto interno no espaço transformado sem precisar calcular ϕ(x) explicitamente. Isso é mais rápido e permite trabalhar com espaços de dimensão muito grande.

## Enunciado
Questão 30. Um conjunto de dados tem uma única característica x. Os exemplos da classe −1 estão em x = 1 e x = 2, e os da classe +1 estão em x = 4 e x = 5.

a) Qual é o ponto de separação de margem máxima?

b) Quais exemplos são os vetores de suporte? Qual é a largura da margem?

c) Encontre w e b tais que f(x) = wx + b valha −1 e +1 nos vetores de suporte.

**Resposta:**

a) Os pontos mais próximos entre as classes são x = 2 (classe −1) e x = 4 (classe +1). O ponto de separação fica no meio deles:

(2 + 4) / 2 = 3

b) Os vetores de suporte são x = 2 e x = 4.

Largura da margem = 4 − 2 = 2

c) f(2) = −1 → 2w + b = −1

f(4) = +1 → 4w + b = 1

Subtraindo a primeira equação da segunda:

(4w + b) − (2w + b) = 1 − (−1)

2w = 2

w = 1

Substituindo na primeira equação:

2 · 1 + b = −1

b = −3

f(x) = x − 3

# Redes neurais

## Enunciado
Questão 31. Descreva um neurônio artificial. Na sua resposta, explique o papel das entradas, dos pesos, do viés (bias) e da função de ativação, e escreva a fórmula que calcula a saída.

**Resposta:**

- Entradas: são os valores recebidos pelo neurônio.

- Pesos: indicam a importância de cada entrada. Pesos positivos estimulam a ativação e pesos negativos inibem.

- Viés (bias): é um valor somado que desloca o limiar, deixando o neurônio mais ou menos fácil de ativar.

- Função de ativação: transforma a soma ponderada na saída do neurônio (por exemplo, degrau, ReLU ou sigmoide).

z = w1x1 + w2x2 + ... + wnxn + b

saída = f(z)

## Enunciado
Questão 32. Um neurônio com função degrau (saída 1 se z ≥ 0 e 0 caso contrário) tem pesos w = (2, −1) e viés b = −1, de modo que z = 2x1 − x2 − 1. Calcule z e a saída para as entradas (0, 0), (0, 1), (1, 0) e (1, 1).

**Resposta:**

(0, 0): z = 2 · 0 − 0 − 1 = −1 → saída 0

(0, 1): z = 2 · 0 − 1 − 1 = −2 → saída 0

(1, 0): z = 2 · 1 − 0 − 1 = 1 → saída 1

(1, 1): z = 2 · 1 − 1 − 1 = 0 → saída 1 (pois z ≥ 0)

## Enunciado
Questão 33. Considere as funções de ativação degrau, ReLU(z) = max(0, z) e sigmoide, σ(z) = 1/(1 + e^−z).

a) Calcule a saída da função degrau e da ReLU para z = −2, z = 0 e z = 3.

b) Quanto vale σ(0)? De quais valores σ(z) se aproxima quando z é muito grande e quando z é muito negativo?

c) Desenhe o gráfico das três funções.

**Resposta:**

a)

| z | Degrau | ReLU |
| --- | --- | --- |
| −2 | 0 | max(0, −2) = 0 |
| 0 | 1 | max(0, 0) = 0 |
| 3 | 1 | max(0, 3) = 3 |

b) σ(0) = 1 / (1 + e⁰)

σ(0) = 1 / (1 + 1)

σ(0) = 0,5

Quando z é muito grande, e^−z fica próximo de 0, então σ(z) se aproxima de 1. Quando z é muito negativo, e^−z fica muito grande, então σ(z) se aproxima de 0.

c)

```
Degrau                ReLU                  Sigmoide
 1 |     _______       |        /            1 |          ____
   |    |              |       /               |        /
   |    |              |      /            0,5 |------•
 0 |____|              |_____/               0 |____/
        0                    0                        0
```

- Degrau: vale 0 para z < 0 e salta para 1 em z = 0.

- ReLU: vale 0 para z < 0 e é igual a z para z ≥ 0.

- Sigmoide: curva em formato de "S" entre 0 e 1, passando por 0,5 em z = 0.

## Enunciado
Questão 34. Para um neurônio com duas entradas binárias e função degrau, proponha valores de pesos e viés que façam o neurônio calcular:

a) a função OU;

b) a função E.

Proponha também o peso e o viés de um neurônio com uma única entrada que calcule a função NÃO. Verifique cada resposta testando todas as entradas possíveis.

**Resposta:**

a) OU: w = (1, 1) e b = −0,5, ou seja, z = x1 + x2 − 0,5

| x1 | x2 | z | Saída |
| --- | --- | --- | --- |
| 0 | 0 | −0,5 | 0 |
| 0 | 1 | 0,5 | 1 |
| 1 | 0 | 0,5 | 1 |
| 1 | 1 | 1,5 | 1 |

b) E: w = (1, 1) e b = −1,5, ou seja, z = x1 + x2 − 1,5

| x1 | x2 | z | Saída |
| --- | --- | --- | --- |
| 0 | 0 | −1,5 | 0 |
| 0 | 1 | −0,5 | 0 |
| 1 | 0 | −0,5 | 0 |
| 1 | 1 | 0,5 | 1 |

NÃO: w = −1 e b = 0,5, ou seja, z = −x + 0,5

| x | z | Saída |
| --- | --- | --- |
| 0 | 0,5 | 1 |
| 1 | −0,5 | 0 |

## Enunciado
Questão 35. Marque no plano (x1, x2) as quatro entradas binárias possíveis e a saída do XOR para cada uma. Use o desenho para explicar por que um único neurônio com função degrau não consegue calcular o XOR.

**Resposta:**

```
x2
 1 |  ● (1)      ○ (0)
   |
 0 |  ○ (0)      ● (1)
   +-------------------- x1
      0           1
```

As entradas com saída 1, (0, 1) e (1, 0), ficam em uma diagonal, e as entradas com saída 0, (0, 0) e (1, 1), ficam na outra diagonal. Um único neurônio com função degrau separa o plano com apenas uma reta (w1x1 + w2x2 + b = 0), e não existe uma reta que deixe os dois pontos com saída 1 de um lado e os dois com saída 0 do outro. Por isso o XOR não é linearmente separável e precisa de pelo menos uma camada oculta.

## Enunciado
Questão 36. Na rede abaixo, o número sobre cada conexão é o peso. Os nós em cinza são os nós de bias: emitem sempre o valor 1, e o peso de cada conexão que sai deles é o viés do neurônio de destino. Todos os neurônios usam a função degrau (saída 1 se z ≥ 0 e 0 caso contrário).

(Rede: x1 → h1 com peso 1; x1 → h2 com peso −1; x2 → h1 com peso −1; x2 → h2 com peso 1; bias → h1 e bias → h2 com peso −0,5; h1 → ŷ e h2 → ŷ com peso 1; bias → ŷ com peso −0,5.)

a) Escreva a expressão de z para h1, h2 e ŷ.

b) Calcule h1, h2 e ŷ para as entradas (0, 0), (0, 1), (1, 0) e (1, 1).

c) Qual função lógica a rede calcula?

**Resposta:**

a) z(h1) = x1 − x2 − 0,5

z(h2) = −x1 + x2 − 0,5

z(ŷ) = h1 + h2 − 0,5

b) Entrada (0, 0):

z(h1) = 0 − 0 − 0,5 = −0,5 → h1 = 0

z(h2) = 0 + 0 − 0,5 = −0,5 → h2 = 0

z(ŷ) = 0 + 0 − 0,5 = −0,5 → ŷ = 0

Entrada (0, 1):

z(h1) = 0 − 1 − 0,5 = −1,5 → h1 = 0

z(h2) = 0 + 1 − 0,5 = 0,5 → h2 = 1

z(ŷ) = 0 + 1 − 0,5 = 0,5 → ŷ = 1

Entrada (1, 0):

z(h1) = 1 − 0 − 0,5 = 0,5 → h1 = 1

z(h2) = −1 + 0 − 0,5 = −1,5 → h2 = 0

z(ŷ) = 1 + 0 − 0,5 = 0,5 → ŷ = 1

Entrada (1, 1):

z(h1) = 1 − 1 − 0,5 = −0,5 → h1 = 0

z(h2) = −1 + 1 − 0,5 = −0,5 → h2 = 0

z(ŷ) = 0 + 0 − 0,5 = −0,5 → ŷ = 0

| x1 | x2 | h1 | h2 | ŷ |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 1 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 0 |

c) A rede calcula a função XOR. O neurônio h1 detecta "x1 e não x2", o h2 detecta "x2 e não x1", e a saída faz o OU entre os dois.

## Enunciado
Questão 37. Uma rede neural tem duas entradas, dois neurônios ocultos com ativação ReLU e um neurônio de saída linear:

h1 = ReLU(2x1 − x2 + 1), h2 = ReLU(−x1 + 3x2 − 2), ŷ = h1 − 2h2 + 3.

Calcule h1, h2 e ŷ para as entradas x = (1, 1) e x = (0, 2).

**Resposta:**

x = (1, 1):

h1 = ReLU(2 · 1 − 1 + 1) = ReLU(2) = 2

h2 = ReLU(−1 + 3 · 1 − 2) = ReLU(0) = 0

ŷ = 2 − 2 · 0 + 3 = 5

x = (0, 2):

h1 = ReLU(2 · 0 − 2 + 1) = ReLU(−1) = 0

h2 = ReLU(−0 + 3 · 2 − 2) = ReLU(4) = 4

ŷ = 0 − 2 · 4 + 3 = 0 − 8 + 3 = −5

## Enunciado
Questão 38. Uma rede neural totalmente conectada tem 3 entradas, uma camada oculta com 4 neurônios e uma camada de saída com 2 neurônios. Cada neurônio das camadas oculta e de saída tem um viés.

a) Quantos pesos há entre a camada de entrada e a camada oculta? E entre a camada oculta e a de saída?

b) Quantos vieses a rede tem?

c) Qual é o número total de parâmetros?

**Resposta:**

a) Entrada → oculta: 3 · 4 = 12 pesos

Oculta → saída: 4 · 2 = 8 pesos

b) Vieses: 4 (camada oculta) + 2 (camada de saída) = 6

c) Total: 12 + 8 + 6 = 26 parâmetros

## Enunciado
Questão 39. Uma rede tem uma entrada x, um neurônio oculto e um neurônio de saída, ambos com ativação linear (identidade): h = 2x + 1 e ŷ = 3h − 4.

a) Escreva ŷ diretamente em função de x.

b) O que esse resultado mostra sobre redes com várias camadas e ativações lineares?

c) Por que as funções de ativação não lineares são necessárias?

**Resposta:**

a) ŷ = 3(2x + 1) − 4

ŷ = 6x + 3 − 4

ŷ = 6x − 1

b) Mostra que a combinação de camadas com ativação linear resulta em outra função linear. Uma rede com várias camadas lineares equivale a uma única camada, então adicionar camadas não aumenta a capacidade do modelo.

c) As funções de ativação não lineares permitem que a rede aprenda relações e fronteiras de decisão não lineares, como no caso do XOR. Sem elas, a rede só consegue representar funções lineares.

## Enunciado
Questão 40. Uma empresa precisa escolher um modelo para prever se um cliente vai cancelar o serviço. Compare árvore de decisão, Floresta Aleatória, SVM e rede neural quanto a: (i) interpretabilidade do modelo; (ii) capacidade de aprender fronteiras de decisão não lineares; (iii) principais hiperparâmetros que controlam o overfitting. Em que situação você recomendaria cada um?

**Resposta:**

| Critério | Árvore de decisão | Floresta Aleatória | SVM | Rede neural |
| --- | --- | --- | --- | --- |
| Interpretabilidade | Alta | Baixa | Baixa (com kernel) | Muito baixa |
| Fronteiras não lineares | Sim, em formato de "escada" | Sim | Sim, com kernel | Sim, as mais flexíveis |
| Hiperparâmetros contra overfitting | max_depth, min_samples_split, min_samples_leaf, max_leaf_nodes | Os da árvore, número de árvores e número de características por divisão | C e parâmetros do kernel (ex.: gamma) | Número de camadas e neurônios, regularização, dropout, parada antecipada |

Árvore de decisão: quando é importante explicar o motivo da previsão, por exemplo, mostrar para a equipe por que um cliente tende a cancelar.

Floresta Aleatória: boa escolha para dados em tabela, pois tem boa precisão com pouco ajuste.

SVM: quando o conjunto de dados é pequeno ou médio e tem muitas características.

Rede neural: quando existe uma grande quantidade de dados e padrões complexos, e a interpretabilidade não é prioridade.
