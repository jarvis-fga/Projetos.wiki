A análise dos componentes principais – ACP ou PCA (do inglês Principal Component Analysis) é um método que tem por finalidade básica, a análise dos dados usados visando sua redução, eliminação de sobreposições e a escolha das formas mais representativas de dados a partir de combinações lineares das variáveis originais.
•	Método para transformar variáveis correlacionadas em um conjunto de variáveis não-correlacionadas que melhor explica os relacionamentos entre os dados originais.
•	Método para identificar as dimensões que exibem as maiores variações em um conjunto de dados.
•	Método que possibilita encontrar a melhor aproximação dos dados originais usando um conjunto menor de atributos.
A análise de componentes principais (PCA) é uma maneira de identificar a relação entre características extraídas de dados. É bastante útil quando os vetores de características têm muitas dimensões, quando uma representação gráfica não é possível, mas também pode ser útil em dimensões menores.
A componente principal é o arranjo que melhor representa a distribuição dos dados e a componente secundária é perpendicular a componente principal.
Os passos para calcular as componentes principais são:
•	obter os dados ou as M amostras de vetores de dimensão n;
•	calcular a média ou o vetor unitário destes dados;
•	subtrair a média de todos os itens de dados;
•	calcular a matriz de covariância usando todas as subtrações. Ela é o resultado da média do produto de cada subtração por ela mesma e terá dimensão n x n;
•	calcular os auto valores e auto vetores da matriz de covariância.
•	arranjar os a matriz da Transformada de Hotelling (cujas linhas são formadas a partir dos auto vetores da matriz de covariância arranjados de modo que a primeira linha, o elemento (0,0), seja o auto vetor correspondente ao maior autovalor, e assim sucessivamente até que a última linha corresponda ao menor autovalor.  
O auto vetor com o maior autovalor associado, corresponde à componente principal do conjunto de dados usado. Isso significa que essa é o relacionamento mais significativo entre as dimensões dos dados.

**PCA: Descarte de Atributos**
•	Dados N vetores no espaço n-dimensional, encontrar k ≤ n vetores ortogonais (componentes principais) que podem ser melhor usados para representar os dados.
Passos:
•	Normalizar dados originais: todos atributos ficam na mesma faixa (intervalo).
•	Calcular k vetores ortogonais, i.e., componentes principais.
•	Cada vetor (original) é uma combinação linear dos k vetores (componentes principais).
•	As componentes principais são ordenadas (ordem decrescente) representando a “significância” ou “força”.
•	Como as componentes são ordenadas, o tamanho dos dados pode ser reduzido eliminando-se as componentes fracas, i.e., aquelas com baixa variância.
**	IDÉIA GERAL:**
•	Executar PCA sobre uma matriz de correlação com p variáveis.
•	Inicialmente, k variáveis são selecionadas (retidas).
•	No final, (p – k) variáveis serão descartadas.

**Referências**
http://www2.ic.uff.br/~aconci/PCA-ACP.pdf
http://www.ime.unicamp.br/~wanderson/Aulas/MT803_Aula3_Reducao_Sintetizacao_Dados.pdf