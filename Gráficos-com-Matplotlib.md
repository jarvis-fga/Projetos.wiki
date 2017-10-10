# Gráficos com o matplotlib

A biblioteca do python matplotlib.pyplot é muito popular entre os desenvolvedores. Abaixo estão listados alguns exemplos usando a biblioteca.

## Exemplo 1 - Gráfico básico
O exemplo abaixo é um gráfico bem básico, uma simples linha reta.

```python
import matplotlib.pyplot as plt

x = [1, 3, 4, 4.5, 5, 9]
y = [10, 30, 40, 45, 50, 90]

plt.plot(x, y, color="red")
plt.xlabel("Eixo X")
plt.ylabel("Eixo Y")
plt.title("Grafico simples")
plt.show()
```
**1º Passo:** O primeiro passo no exemplo é importar a biblioteca:
```python
import matplotlib.pyplot as plt
```

**2º Passo:** Em seguida são definidos os arrays
```python
x = [1, 3, 4, 4.5, 5, 9]
y = [10, 30, 40, 45, 50, 90]
```

**3º Passo:** Agora sim vamos montar nosso gráfico. Para plotar(montar, criar etc) o gráfico usamos a função plot passando o valor do eixo x e do eito y:
```python
plt.plot(x, y, color="red")
```
Ah também é possível escolher a cor do gráfico, passando o parâmetro:
```python
color="color_name"
```
A função plot entende algumas cores por extenso, como: 

red, blue, black entre outras.

Abreviadas como r(red), b(blue), k(black) entre outras. 

E também entende cores em hexadecimal.

**4º Passo:** Para melhorar a leitura do gráfico é possível criar uma legenda para os eixos X e Y e também atribuir um título para o gráfico:
```python
plt.xlabel("Eixo X")
plt.ylabel("Eixo Y")
plt.title("Grafico simples")
```

**5º Passo:** Por última para visualizar o gráfico basta chamar função show() do pyplot:
```python
plt.show()
```