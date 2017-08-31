De uma forma geral, em Machine Learning, são utilizados dados e alguma técnica a fim de gerar um modelo que pode ser utilizado para prever novos dados, como é demonstrado na figura abaixo.

![img.png](url)

O objetivo é obter um modelo que seja bom para classificar dados diferentes dos utilizados para treina-lo. É simples obter um classificados que funciona bem para os dados de treino, mas não é útil. Deseja-se que o modelo generalize bem para novos conjuntos de dados, ou seja, o ideal é que não haja "overfitting". O ideal é um modelo simples que funcione bem para dados não conhecidos.

Na foto abaixo, percebe-se que existe um modelo que tem 100% de precisão para os dados de treino (linha vermelha). Porém, ele classificaria muito mal novos dados. Já o modelo mais simples (verde), tem uma precisão menor para os dados de treino, porém funcionaria muito melhor para realizar predições sobre novos dados.

![img.png](url)

A fim de avaliarmos o quão bem os modelos utilizados generalizam para novos dados, será utilizado Cross-Validation.

Alguns métodos utilizados para Cross-Validation são:

### 1) Train-Test-Split cross validation  /  cross validation

![img.png](url)

Conforme pode ser visto pela imagem, Cross validation é utilizado da seguinte forma:

1) Divide-se os dados randomicamente em 2 grupos (treino e teste)

2) Utiliza os dados de treino para obter um classificador.

3) Computa-se o resíduo da "classificação" utilizando os dados de teste. Dessa forma, é possível avaliar o modelo utilizado de forma mais precisa.

### 2) K-Fold cross validation

É parecido com Train-Test-Split cross validation, porém ao invés de separar os dados em apenas 2 grupos, separa-se em K grupos e repete o processo do Train-Test-Split para cada grupo.

É realizado da seguinte forma:

1) Divide os Dados em K grupos.

2) Use um grupo para testar e os outros (k-1) para treinar.

3) Repete o passo 2 K vezes alterando o conjunto de dados usados para teste (cada grupo deve ser utilizado como teste uma vez).

4) Calcule a média dos erros.


Comparando K-Fold com o método comum de Cross-Validation, pode-se citar:
* Demora mais tempo para ser calculado.
* É mais robusto, tem uma precisão melhor.

### 3) Leave-one-out cross validation

É uma versão extrema do K-Fold. Consiste basicamente de um (N-1)-Fold cross validation, onde N é o número de amostras de dados. 