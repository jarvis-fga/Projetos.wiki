<p align="justify">&emsp;&emsp;O aprendizado de máquina é o processo que faz com que as máquinas possam aprender com os próprios algoritmos com a única condição de ter dados para passar uma porcentagem pelo treino e outra pelos testes. A aprendizagem de máquina não-supervisionada, por sua vez, é responsável por identificar grupos semelhantes sem ter classes associadas a cada exemplo. Suponha que a Netflix submete os filmes assistidos completos para um algoritmo, ele provavelmente vai sugerir filmes de acordo com o gênero aprendido pelo algoritmo. Portanto, a ideia da aprendizagem não-supervisionada é agrupar termos semelhantes, uma técnica muito conhecida nesse processo é a clustering.
Para entender melhor sobre esse processo, suponha um conjunto de objetos descritos por atributos. Deve-se  atribuir grupos (clusters) aos objetos particionando-os objetivamente em grupos homogêneos para:
1) maximizar a similaridade de objetos dentro de um mesmo cluster
2) Minimizar a similaridade de objetos entre clusters distintos 
O próximo passo é atribuir uma descrição para cada cluster formado conforme ilustrado na Figura 1.</p>

![Imgur](https://i.imgur.com/IFraRbU.png)

<p align="center">&emsp;&emsp;Figura 1 - Visualização clustering.</p>


![Imgur](https://i.imgur.com/kAWJTG8.png)
<p align="center">&emsp;&emsp;Figura 2 - Ilustração do processo de clustering.</p>


Por fim, existem diversas técnicas de agrupamentos, os mais conhecidos são: K-means clustering e clustering hierárquico. O primeiro procura particionar as observações em um número de clusters pré especificados. Por outro lado, no agrupamento hierárquico, não se conhece antecipadamente quantos clusters se quer, além disso a representação visual é semelhante a árvore de observação ou dendrograma que nos permite visualizar de uma só vez os agrupamentos obtidos para cada possível número de clusters, de 1 a n.