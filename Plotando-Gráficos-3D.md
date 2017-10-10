# Plotanto Gráficos em 3D com Matplotlib e mpl_toolkits
## Introdução

Matplot Lib é uma biblioteca de Python utilizada para exibir informações em forma de gráficos<br>
Nativamente só oferece suporte a gráficos de duas dimensões, mas existem extensões para gráficos mais completos.

## Exemplo
Para demonstração, importaremos o seguinte:

```Python
from matplotlib.pyplot as plt
from mpl_toolkits.mplot3d import Axes3D
```

Para customização da aparência do gráfico, convém importar também:<br>
```Python
from matplotlib import cm
from matplotlib.ticker import LinearLocator, FormatStrFormatter
```

Vamos plotar como exemplo um gráfico "coolwarm" que demonstra a taxa de erro de um mesmo algorítmo de regressão linear com diferentes colunas aceitas para aprendizado. As escolhas das colunas variam com a quantidade de informação completa e com o coefiiente de Pearson de cada coluna com a de saída de treino.

Temos o seguinte pedaço de código:
``` Python

#Criando os eixos X e Y que variam de 0 a 1 divididos em intervalos de 0.05
plotx = np.arange(0, 1, 0.05)
ploty = np.arange(0, 1, 0.05)

minerror = 1 #Vamos setar uma variável para armazenar o menor erro ilustrado no gráfico
maxerror = 0 #E uma para armazenar o maior erro
#Como o maior erro admitido é 1 e o menor é 0, posso dar esses valores iniciais

#Como são 20 X's e 20 Y's, é necessária uma matriz 20x20 ára armazenar os valores de Z
z = np.zeros((20, 20))
for i in range(20):
    for j in range(20):
        z[i][j] = linear_regression_error(plotx[i], ploty[j], data, pearson)
        #A função linear_regression_error retorna o erro e as entradas são (
        #      Porcentagem Mínima de Conhecimento de cada coluna,
        #      Coeficiente de Pearson mínimo com a saída,
        #      Dataframa,
        #      Lista do coeficiente de Pearson de cada coluna
        #)
        #O código da função pode ser encontrada na íntegra no link abaixo
        #
        #Note que haverá variação apenas nos dois primeiros parametros, e
        #a matriz Z irá armazenar os diferentes resultados

        if z[i][j] < minerror and z[i][j] > 0:
            minerror = z[i][j]
        if z[i][j] > maxerror and z[i][j] < 1:
            maxerror = z[i][j]

#Precisamos transformar X e Y em matrizes também
plotx, ploty = np.meshgrid(plotx, ploty)

# Para o nosso exemplo, convém plotar uma superfície, então usaremos:
surf = ax.plot_surface(plotx, ploty, z, cmap=cm.coolwarm, vmin=minerror, vmax=maxerror,
                       linewidth=0, antialiased=False)

# Customizando o eixo Z:
ax.set_zlim(minerror, maxerror)
ax.set_zlabel("error (negative means impossibility)")
ax.set_xlabel("minimum pearson coefficient acceptable")
ax.set_ylabel("minimum knowledge percentual acceptable")
ax.zaxis.set_major_locator(LinearLocator(10))
ax.zaxis.set_major_formatter(FormatStrFormatter('%.03f'))

# Adicionando uma barra colorida que dá a cada valor uma cor
fig.colorbar(surf, shrink=0.5, aspect=5)

# e finalmente plotando o gráfico
plt.show()
```

Resultado:

![](https://github.com/jarvis-fga/Projetos/blob/master/Problema%203/Filipe/graficoProblema3.png?raw=true)

Obs: A faixa vermelha significa que nessas áreas o erro foi tão grande que está fora da escala do gráfico, a faixa azul significa erro negativo, pois a função no código retorna `-1` quando não colunas disponíveis para treinar o algorítimo.

## Bibliografia
* O código que gerou esse gráfico pode ser lido na íntegra [nesse repositório](https://github.com/jarvis-fga/Projetos/blob/master/Problema%203/Filipe/main.py)
* [Documentação](https://matplotlib.org/mpl_toolkits/mplot3d/tutorial.html) do Matplotlib para plotar gráficos em 3D de mais maneiras