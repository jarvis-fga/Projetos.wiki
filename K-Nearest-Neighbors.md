O algoritmo de vizinhos mais próximos(K-NN) é um método de classificação não paramétrico usado para classificação e regressão. Na classificação usando o K-NN, a saída será a classe do objeto de teste. Na regressão a saída é o valor da propriedade para o objeto. Aqui abordaremos apenas o K-NN usado para classificação.

## Como o algoritmo funciona?

Ao receber um conjuto de dados, treina-se o classificador K-NN.
Agora, baseado no treinamento, queremos classificar um objeto de teste em uma das classes do problema.
Como exemplo, a figura abaixo ilustra um conjunto de dados usados para treinar o classificador.
O objeto na cor verde é o que desejamos classificar.

![image.jpg](https://raw.githubusercontent.com/wiki/jarvis-fga/agua-oceanos/images/knn.jpg)

Um classificador de vizinho mais próximo, procura o objeto de treinamento mais próximo do objeto de teste, este é o vizinho mais próximo. Em seguida, prevemos a classe do objeto de teste como sendo a classe do vizinho mais próximo.
Ainda no exemplo da figura, o objeto mais próximo do objeto de teste é um triâgulo vermelho (sua classe).
Baseado nisso podemos prever que a classe do nosso objeto também é um triângulo vermelho.

## O papel do K

Agora, suponha que queiramos classificar um objeto cuja distância aos objetos quadrados azuis e triângulos vermelhos são iguais. Como proceder nessa situação? Uma das forma simples, seria escolher uma das classes aleatoriamente. Mas há uma outra forma, é aí que entra o K. 

O K representa o número de vizinhos considerados quando fazemos nossa previsão. Como exemplo, voltemos a observar a figura, se tivermos K = 3, olhamos para os três objetos de treinamento mais próximo. Nesse caso, os três mais próximos estão dentro do círculo de linha contínua, temos três triâgulos e um quadrado como vizinhos mais próxios, logo, podemos classificar nosso ponto de teste como sendo um triâgulo. Mas, se K = 5, círculo de linha pontilhada, temos três quadrados e dois triâgulos como vizinhos mais próximos, então, o classificamos como um quadrado.


## A distância entre os pontos

A princípio, pode-se utilizar qualquer medida de distância entre os pontos. Mas, é comum utilizar s distância euclidiana para a classificação

## Implementação

A biblioteca `<scikit-learn>` , implementa dois diferentes classificadores de vizinhos mais próximo: `<KNeighborsClassifier>` que implementa a aprendizagem baseada nos para vizinhos mais próximos de cada ponto de consulta, onde `<k>` é um valor inteiro especificado pelo usuário. `<RadiusNeighborsClassifier>` que implementa aprendizagem baseada no número de vizinhos num raio fixo de cada ponto de formação, onde o raio é um valor de ponto flutuante especificado pelo usuário.

Para um exemplo de uso do K-NN no scikit clique [aqui](http://scikit-learn.org/stable/auto_examples/neighbors/plot_classification.html#sphx-glr-auto-examples-neighbors-plot-classification-py)