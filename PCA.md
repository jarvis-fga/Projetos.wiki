# Principal Component Analisys

## Resumo
O PCA é um método que consiste na redução do número de dimensões de um espaço amostral para análise visual do mesmo. Consiste em criar um espaço menor dentro to total e projetar os pontos do data set no espaço criado.

## Exemplo 3D para 2D
Suponha duas labels (as classes dos problemas de classificação), cada uma com 20 dados.

O primeiro passo é calcular a média geral, para tal, basta somar os 40 dados e dividir por 40.

Depois, calcula-se a dispersão através da fórmula:

![](https://latex.codecogs.com/gif.latex?S%20%3D%20%5Csum%5Climits_%7Bk%3D1%7D%5En%20%28%5Cpmb%20x_k%20-%20%5Cpmb%20m%29%5C%3B%28%5Cpmb%20x_k%20-%20%5Cpmb%20m%29%5ET)

onde **m** é a média e **x** é o vetor com as 3 informações de cada dado

O próximo passo é calcular os autovetores e seus autovalores, isso pode ser feito em Python com o seguinte comando:

`import numpy as np`

`auto_valor, auto_vetor = np.linalg.eig(matriz_dispersao)`

Como estamos lidando com 3D para 2D, escolheremos os dois autovetores que correspondem aos dois maiores autovalores:

`auto_pares = [(np.abs(auto_valor[i]), auto_vetor[:,i]) for i in range(len(auto_valor))]`

Criamos a matriz reduzida 3x2

`matriz_reduzida = np.hstack((auto_pares[0][1].reshape(3,1), pares[1][1].reshape(3,1)))`

e passamos o espaço amostral para o novo subespaço:

`transformada = matriz_reduzida.T.dot(all_samples)`

Se plotarmos os gráficos com dados aleatórios que passaram pelo processo, teríamos algo assim:

![Antes](http://sebastianraschka.com/images/blog/2014/principal_component_analysis_old/principal_component_analysis_old_14_1.png)

![Depois](http://sebastianraschka.com/images/blog/2014/principal_component_analysis_old/principal_component_analysis_old_49_0.png)


Fonte: http://sebastianraschka.com/Articles/2014_pca_step_by_step.html