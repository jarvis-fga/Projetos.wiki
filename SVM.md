| Data       | Autor(es)   |Versão| Mudança realizada              |  
|------------|---------------|------|--------------------------------|
|**21/08/2017**| Daniel Moura    | 1.0  | Versão inical do documento |
|**23/08/2017**| Julliana Almeida    | 1.1  | Função SVM |

## Conceito

No aprendizagem de máquina, as máquinas de vetores de suporte (SVM, do inglês: Support Vector Machine) são modelos de aprendizagem supervisionados com algoritmos de aprendizado associados que analisam dados usados ​​para análise de classificação e regressão. O SVM padrão toma como entrada um conjunto de dados e prediz, para cada entrada dada, qual de duas possíveis classes a entrada faz parte, o que faz do SVM um classificador linear binário não probabilístico. Dados um conjunto de exemplos de treinamento, cada um marcado como pertencente a uma de duas categorias, um algoritmo de treinamento do SVM constrói um modelo que atribui novos exemplos a uma categoria ou outra. Novos exemplos são então mapeados para o mesmo espaço e prevêem pertencer a uma categoria com base em qual lado do espaço eles caem.

[![image.jpg](https://s28.postimg.org/jmxcpdnfx/image.jpg)](https://postimg.org/image/660e6id49/)

## Características
* Em caso de outlier (ponto que está muito distante das demais observações em uma série estatística, e que chamamos comumente de "ponto fora da curva") a SVM busca a melhor forma possível de classificação e, se necessário, desconsidera o outlier
* É um classificador criado para fornecer separação linear;
* Se as classes estiverem muito sobrepostas deve-se utilizar apenas evidências independentes (devido ao fato de não ser muito bom com dados com muitos ruídos);
### Prós
* Funciona muito bem em domínios complicados, em que existe uma clara margem de separação;

### Contras
* Não funciona bem em conjuntos de dados muito grandes, pois o tempo de treinamento é muito custoso; (parece ser cúbico ao tamanho do conjunto de dados);
* Não funciona bem em conjunto de dados com grande quantidade de ruídos;

##  Função do SVM
   Ao utilizar Support Vector Machine(SVM) se está buscando a maior distâncias entre os elementos estudados, por isso, também é conhecida como classificador de margem máxima, no entanto, ele trabalha apenas com valores linearmente separáveis o que o impede de ser aplicado a qualquer situação.
   Um hiperplano é considerado de margem máxima(ou de separação ótima) se separa um conjunto de distancia sem erro, e a distância entre os vetores das classes opostas mais próximas ao hiperplano é máxima.[7]

[![img.png](https://github.com/jarvis-fga/agua-oceanos/blob/master/Captura%20de%20tela%20de%202017-08-23%2014-58-15.png)]

## Aplicações
SVMs podem ser usados ​​para resolver vários problemas do mundo real:

* Os SVMs são úteis em **categorização de texto e hipertexto**, pois sua aplicação pode reduzir significativamente a necessidade de instâncias de treinamento rotuladas nas configurações indutivas e transdutivas padrão.
* A **classificação de imagens** também pode ser realizada usando SVMs. Os resultados experimentais mostram que os SVMs alcançam uma precisão de pesquisa significativamente maior que os esquemas tradicionais de refinamento de consultas após apenas três a quatro rodadas de feedback de relevância. 
* Os **caracteres manuscritos** podem ser reconhecidos usando o SVM.
* O algoritmo SVM tem sido amplamente aplicado nas **ciências biológicas** e outras. Eles foram usados ​​para classificar proteínas com até 90% dos compostos classificados corretamente. Foram sugeridos testes de permutação com base em pesos de SVM como mecanismo de interpretação de modelos SVM. Os pesos das máquinas de vetor de suporte também foram usados ​​para interpretar modelos SVM no passado. A pós-interpretação dos modelos de máquinas de vetores de suporte para identificar os recursos utilizados pelo modelo para fazer previsões é uma área relativamente nova de pesquisa com especial relevância nas ciências biológicas.