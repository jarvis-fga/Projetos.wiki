## Definição
<p align="justify">&emsp;&emsp;K-means ou k-médias é um dos principais algoritmos de clustering. Sendo assim k-means é um algoritmo não-supervisionado o que significa que não usa dados pre classificados para poder classificar novos dados, então o objetivo dele é classificar seus dados em um determinado número de grupos, esse processo é feito através da minimização da soma dos quadrados das distâncias entre cada objeto do conjunto de dados e os grupos que são formados.</p>

## Funcionamento
**Passo 1:** Define-se k centroides de forma aleatória, isso significa dizer para o algoritmo quantos grupos se pretende separar o grupo de dados sendo que cada grupo deve ter um centroide.

**Passo 2:** Associamos cada ponto do conjunto a um centroide através de uma métrica de distância(euclidiana).

**Passo 3**: recalcular os centroides na prática significa calcular novamente a media de cada grupo.

Como muda-se o centroide devemos repetir os passos 2 e 3 até que não haja nenhuma troca de grupos pelos conjuntos de dados.

### Exemplo
No exemplo a seguir cada objeto tem o atributo 1 que vai no eixo x e o atributo 2 que vai no eixo y.

|Objeto |Atributo 1 (eixo x) |Atributo 2 (eixo y)|
|-------|--------------------|-------------------|
| A     | 1                  | 1                 |
| B     | 2                  | 1                 |
| C     | 4                  | 3                 |
| D     | 5                  | 4                 |

Usando A e B como centroides iniciais, temos que centroide1 = (1,1) e centróide2 = (2,1).

![Imgur](https://i.imgur.com/tyP0ego.png)

Nessa perspectiva escreve-se na tabela qual o centroide mais próximo e traça uma linha separando os dois grupos e recalcula o novo centroide de cada grupo, no grupo 2 calculamos a média dos elementos B, C e D.

![Imgur](https://i.imgur.com/KvR5qjP.png) 

Os passos são repetidos no entanto o elemento B está agora no grupo 1 como ilustra a imagem a seguir:

![Imgur](https://i.imgur.com/nVaGBpT.png)

Como os elementos permaneceram nos mesmo grupos, o algoritmo chega ao fim, e temos o resultado de A e B no grupo 1 enquanto C e D no grupo 2.
