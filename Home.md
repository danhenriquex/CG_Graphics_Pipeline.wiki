
### Projeto de Introdução à Computação Gráfica

## Desenvolvido por Gustavo Menezes (Matrícula: 20180136414) e Danilo Henrique (Matrícula: 20170140478)

# Introdução

O pipeline gráfico compreende a sequência de passos precisos para transformar a matemática/geométrica descrição de uma cena 3D em uma imagem 2D discreta na tela.

O processo do Pipeline gráfico envolve várias matrizes, por isso faremos uma breve explicação das principais matrizes que iremos utilizar. Traremos também o conceito das coordenadas homogêneas, ou seja, como um ponto no espaço euclidiano corresponde no espaço homogêneo.

Neste projeto, iremos implementar o pipeline gráfico usando a linguagem de programação C/C++ e utilizaremos o OpenGL. Com o OpenGL utilizaremos uma biblioteca matemática chamada GLM que facilitará o uso das matrizes e tornará mais fácil as operações entre elas.

# Coordenadas Homogêneas 

Primeiramente, introduziremos o conceito das coordenadas homogêneas, a translação no espaço 3D (x, y, z) por ser uma transformação afim ela não pode ser representada por uma matriz por isso precisaremos do espaço homogêneo. O espaço homogêneo nos permite fazer um cisalhamento no 4D (x, y, z, w) interseccionando a quarta coordenada  (w = 1) e obter nosso objeto 3D transladado. Todas as matrizes que utilizaremos podem ser escritas no espaço homogêneo permitindo a combinação de todas elas. 
