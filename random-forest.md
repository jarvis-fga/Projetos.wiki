| Data       | Autor(es)   |Versão| Mudança realizada              |  
|------------|---------------|------|--------------------------------|
|**13/11/2017**| Daniel Moura    | 1.0  | Versão inical do documento |
|**13/11/2017**| Julliana Couto    | 1.1  | Árvore de Decisão x Random Forest |

## Conceito
O algoritmo Random Forest é um tipo de ensemble learning, método que gera muitos classificadores e combina o seu resultado.

No caso do Random Forest, ele gera várias árvores de decisão, cada um com suas particularidades e combinada o resultado da classificação de todos eles. Essa combinação de modelos, torna ele um algoritmo muito mais poderoso do que a árvore de decisão.

[![random_forest.png](https://s17.postimg.org/jeytibs1b/random_forest.png)](https://postimg.org/image/uek0txigb/)

## Características

### Prós

### Contras

## Aplicações

## Árvore de decisão x Random Forest
### Árvores de decisão
[![Screenshot_from_2017-11-13_20-11-07.png](https://s17.postimg.org/bvabtuo6n/Screenshot_from_2017-11-13_20-11-07.png)](https://postimg.org/image/9qpysrmjv/)
Pegar 14 dias de verão e 14 dias de inverno gera árvores de decisão completamente diferente, o que significa que árvore está muito dependente do conjunto de treino ou seja o classificador ´e muito especialista. Uma maneira de contornar é não treinar até ter conjuntos puros.
[![Screenshot_from_2017-11-13_20-11-27.png](https://s17.postimg.org/9dykmn1q7/Screenshot_from_2017-11-13_20-11-27.png)](https://postimg.org/image/4s2geag6z/)
Nesse caso se o tempo estiver ensolarado não se tem certeza se o  João joga tênis ou não. Se eu juntar resultados de várias árvores fracas, terei um resultado mais apurado, que é o que o algoritmo ensemble faz, nesse caso com árvores de decisão:

[![Screenshot_from_2017-11-13_20-11-39.png](https://s17.postimg.org/pc7acsyj3/Screenshot_from_2017-11-13_20-11-39.png)](https://postimg.org/image/g4f1w3rgr/)

**SOLUÇÃO**
Segundo artigo x, a solução proposta trata-se de um modelo é baseado no método da floresta aleatória desenvolvido em [1], a qual prevê quase dois séculos de decisões históricas (1816-2015) e compara os resultados obtidos com múltiplos modelos nulos (basais). Usando apenas dados disponíveis antes da decisão, o modelo produzido supera todos os modelos de linha de base em nível de observação da Justiça como do Tribunal em testes paramétricos e não paramétricos.
