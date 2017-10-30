## Definição
<p align="justify">&emsp;&emsp;

**Redes Neurais**

Na biologia existem neurônios que compõem redes neurais, os quais recebem sinais pelos dendritos fazem modificações conforme a necessidade da alteração e em seguida os axônios enviam para as terminações sinápticas onde são geradas a saídas e dessa forma milhões de neurônios se comunicam. De maneira semelhante redes neurais da inteligencia artificial realizam comunicação de seus dados, nesse documento será mostrado especificamente algoritmos de kohonen.

**Mapas auto organizáveis de Kohonen(Self-Organizing Map - SOM)** trata-se de um algoritmo não supervisionado estudado no tópico redes competitivas. Sabemos que durante a execução de algoritmos no geral, tem-se entradas e saídas, todavia se nem todas as saídas puderem ser ativadas, apenas uma haverá uma competição entre as mesmas esse tipo de algoritmo é chamado de redes competitivas, assim, as unidades de saída competem entre si para ser a que deve estar ativa como resposta a uma entrada determinada como mostra a Figura 1.</p>

![Imgur](https://i.imgur.com/IEoait9.png)

<p align="center">&emsp;&emsp;Figura 1 - Entradas representado pelos neuronios(i, j) e a saída por x(t). </p>


## Características
* Organizar informações de entradas classificando-as.
* Os neurônios se auto organizam por estímulos externos.

## Funcionamento

**Passo 1:** Iniciação dos pesos sinápticos W(i,j,k)

**Passo 2:** Escolhendo um padrão entre o conjunto de padrões de treinamento

**Passo 3:** Para cada neurônio no mapa, calcular a distância euclidiana entre o padrão de entrada x e o vetor de pesos sinápticos

**Passo 4 :** Avaliar o neurônio vencedor, aquele cuja distância é a menor

**Passo 5:** Atualize os pesos sinápticos do neurônio vencedor e seus vizinhos de acordo com o regra da atualização dos pesos como mostra a Figura 2, no qual a função alfa representa o ritmo de aprendizagem de acordo com o tempo e determina a variação dos pesos dos neurônios como mostra a Figura 3 e **H** é a função de bairro que determina quais neurônios são vizinhos do ganhador.

![Imgur](https://i.imgur.com/w9bMMnr.png)

Figura 2 - Regra de atualização dos pesos 

![Imgur](https://i.imgur.com/SBuHZYB.png)

Figura 3 - Ritmo de aprendizagem de acordo com o tempo