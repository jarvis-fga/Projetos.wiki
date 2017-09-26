# Classificando Textos


| Data       | Autor(es)   |Versão| Mudança realizada              |  
|------------|---------------|------|--------------------------------|
|**14/09/2017**| Lucas Andrade    | 1.0  | Versão inical do documento |

### Como classificar um conjunto de textos?

Quanto temos os dados em números com classes definidas é mais simple pensar em uma solução de classificação, por exemplo:

```python
dados = [ [1, 30, 30], [34, 3, 4], [1, 31, 28], [54, 10, 2] ]
marcacoes = [1, 0, 1, 0]
```
Entretando com os textos não temos o array de dados do mesmo tamanho, esse é o primeiro impecilho para a classificação de textos. Por exemplo:

```python
dados_texto = [
  "Eu gostei muito desse lugar.",
  "A comida estava muito ruim.",
  "Pior atendimento da minha vida.",
  "Gostei bastante das promoções."
]
```
Cada um dos comentários acima possui um tamanho diferente, ou seja o primeiro passo seria encontrar uma maneira de representar meus dados em um único tamanho.

### Dicionário

Uma possível solução é montar um dicionário com todas as palavras, ou seja, basicamente um array com todas as strings do meu dado.

```python
dicionario = ["Eu", "gostei", "muito", "desse", "lugar.", 
  "A", "comida", "estava", "muito", "ruim.", 
  "Pior", "atendimento", "da", "minha", "vida", 
  "Gostei", "bastante",  "das", "promoções."
]
```

### Tradutor

Ok, agora temos um array "grandão", o que fazer com ele? 

Bom agora vamos realmente transformar nosso texto em um array de tamanho único. 

O objetivo do dicionário é atribuir um valor numérico para cada uma das palavras do meu dado, por exemplo a palavra "Eu" na primeira posição do meu array tem um valor 0, a palavra "gostei" tem valor 1 e assim em diante.

Com isso vamos criar um tradutor, que traduz o nosso texto em números de acordo com as informações do nosso dicionário, ou seja, nosso dicionário vai informar qual número corresponde aquela string. 

O tradutor fica assim:
```python
tradutor = {'Eu': 0, 'gostei,': 1, 'muito': 2, 'desse': 3, "lugar.": 4, ... }
```

Agora basta criar novos arrays do tamanho do nosso dicionário e associar cada posição do array com o número do tradutor. Por exemplo o array da primeira frase ficaria assim:

```python
primeira_frase = [1, 1, 1, 1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
```

### Usando o novo array

Agora temos um array com o mesmo tamanho para cada comentário, assim é possível treinar algum dos modelos do sklearn com o nosso novo dado formado por arrays que representam o nosso texto numericamente.
