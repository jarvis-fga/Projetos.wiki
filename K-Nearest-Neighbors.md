O algoritmo de vizinhos mais próximos(K-NN) é um método de classificação não paramétrico usado para classificação e regressão. Na classificação usando o K-NN, a saída será a classe do objeto de teste. Na regressão a saída é o valor da propriedade para o objeto. Aqui abordaremos apenas o K-NN usado para classificação.

## Como o algoritmo funciona?

Ao receber um conjuto de dados, treina-se o classificador K-NN.
Agora, baseado no treinamento, queremos classificar um objeto de teste em uma das classes do problema.
Como exemplo, a figura abaixo ilustra um suposto conjunto de dados usados para treinar o classificador.
O objeto na cor cinza é o que desejamos classificar.

<inserir figura aqui>

Um classificador de vizinho mais próximo, procura o objeto de treinamento mais próximo do objeto de teste, este é o vizinho mais próximo. Em seguida, prevemos a classe do objeto de teste como sendo a classe do vizinho mais próximo.
Ainda no exemplo da figura, o objeto mais próximo do objeto de teste é vermelho (sua classe).
Baseado nisso podemos prever que a classe do nosso objeto também é vermelho.

## O papel do K

Agora, suponha que queiramos classificar o objeto de teste da figura abaixo. A sua distância aos objetos verde e vermelho são iguais. Como proceder nessa situação? Uma das forma simples, seria escolher uma das classes aleatoriamente. Mas há uma outra forma, é aí que entra o K. 

<iserir figura aqui, circulo empate>

K representa o número de vizinhos considerados quando fazemos nossa previsão. Por exemplo, se K = 1, Olhamos apenas para o objeto de treinamento mais próximo. Mas, se K = 3, Olhamos para os três mais próximos.
Na figura acima, os três objetos mais próximos, são dois verdes e um vermelho. Dessa forma, podemos votar e escolher a classe verde para o objeto de teste.

## O que acontece quando os dados possuem muitas características?

A distância geralmente usada para descobrir o vizinho mais próximo é a distância euclidiana. [...]

<inserir figura aqui, formula distancia euclidiana>