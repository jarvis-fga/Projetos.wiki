## Definição

<p align="justify">&emsp;&emsp;Mapas auto organizáveis de Kohonen(Self-Organizing Map - SOM) trata-se de um algoritmo não supervisionado estudado no tópico redes competitivas. Sabemos que durante a execução de algoritmos no geral, tem-se entradas e saídas, todavia se nem todas as saídas puderem ser ativadas, apenas uma haverá uma competição entre as mesmas esse tipo de algoritmo é chamado de redes competitivas, assim, as unidades de saída competem entre si para ser a que deve estar ativa como resposta a uma entrada determinada como mostra a Figura 1.</p>

![Imgur](https://i.imgur.com/IEoait9.png)

<p align="center">&emsp;&emsp;Figura 1 - Entradas representado pelos neuronios(i, j) e a saída por x(t). </p>


## Características
* Organizar informações de entradas classificando-as.
* Os neurônios se auto organizam por estímulos externos.

## Funcionamento

**Passo 1:** São gerado agrupamentos de acordo com função de distribuição de probabilidade pré estabelecida.

**Passo 2:** São definidas as possíveis saídas em valores discretos ou sejas faixa de valores.

**Passo 3:** É definida uma função de vizinhança variante no tempo ao redor do neurônio vencedor.

**Passo 4:** Um parametro razão de aprendizado que inicie um valor inicial e então decresça gradualmente com o tempo, mas nunca caia a zero.