
### Projeto de Introdução à Computação Gráfica

## Desenvolvido por Gustavo Menezes (Matrícula: 20180136414) e Danilo Henrique (Matrícula: 20170140478)

# Introdução

O pipeline gráfico compreende a sequência de passos precisos para transformar a matemática/geométrica descrição de uma cena 3D em uma imagem 2D discreta na tela.

O processo do Pipeline gráfico envolve várias matrizes, por isso faremos uma breve explicação das principais matrizes que iremos utilizar. Traremos também o conceito do Espaço Homogêneo, ou seja, como um ponto no espaço euclidiano corresponde no espaço homogêneo.

Neste projeto, iremos implementar o pipeline gráfico usando a linguagem de programação C/C++ e utilizaremos o OpenGL. Com o OpenGL utilizaremos uma biblioteca matemática chamada GLM que facilitará o uso das matrizes e tornará mais fácil as operações entre elas.

# Espaço Homogêneo

Primeiramente, introduziremos o conceito das coordenadas homogêneas, a translação no espaço 3D (x, y, z) por ser uma transformação afim ela não pode ser representada por uma matriz por isso precisaremos do espaço homogêneo. O espaço homogêneo nos permite fazer um cisalhamento no 4D (x, y, z, w) interseccionando a quarta coordenada  (w = 1) e obter nosso objeto 3D transladado. Todas as matrizes que utilizaremos podem ser escritas no espaço homogêneo permitindo a combinação de todas elas. 

# Tipos de Matrizes 3D

# Translação

A translação consiste em pegar um objeto e translada-lo em qualquer um dos três eixos (x, y, z).

![](https://i.imgur.com/uwdJu8z.png)

      Figura 1 - Matriz de translação no espaço homogêneo.

# Rotação

A matriz de rotação nos permite rotacionar nos três eixos (x, y, z). É importante salientar que a rotação deve ser feita na origem, caso contrário a rotação sofrerá também uma translação.

![](https://i.imgur.com/DeRyj7Q.png)

                  Figura 2 - Rotação no eixo X.

![](https://i.imgur.com/0l8XLy9.png)

                  Figura 3 - Rotação no eixo Y.

![](https://i.imgur.com/0lf3yav.png)

                  Figura 4 - Rotação no eixo Z.

# Escala

A matriz de escala pode mudar o tamanho do objeto e possivelmente sua direção e também a escala pode ser feita nos três eixos (x, y, z).

![](https://i.imgur.com/iR8TU1Q.png)

       Figura 5 - Matriz de escala no espaço homogêneo.

# Processo do Pipeline Gráfico

Agora que temos todas as informações necessárias iremos descrever o que acontece com o objeto em cada parte do processo do Pipeline Gráfico.

![](https://i.imgur.com/8JNoE3l.png)

                Figura 6 - Processo do Pipeline Gráfico.

**Espaço do Objeto -> Espaço do Universo**

No espaço do objeto transformaremos os vértices do objeto através da matriz Model. A matriz model nos permitirá a passagem do espaço do objeto para o espaço do universo, nela conterá translações, rotações e escalas. 

![](https://i.imgur.com/O2LbwrO.png)

    Figura 7 - Espaço do objeto para o Espaço do Universo.

**Matriz Model**

A matriz model conterá a matriz identidade, sua implementação ficará da seguinte forma.

`mat4 Model = mat4(1.0f); `

**Espaço do Universo -> Espaço da Câmera**

Neste processo teremos dois sistemas de coordenadas o do universo e o da câmera. Teremos que definir as informações da câmera sendo elas o UP (coordenada Y), a direção (coordenada z negativa) e para onde a câmera está olhando que seria a origem. E temos que definir uma base ortonormal. Com isso definido utilizaremos a Matriz View para levarmos o objeto para o espaço da câmera.

![](https://i.imgur.com/2o7ydwO.png)

    Figura 8 - Espaço do Universo para o Espaço da Câmera.

![](https://i.imgur.com/GNr45To.png)
    
    Figura 9 - Definindo as informações sobre a câmera.

![](https://i.imgur.com/Gj0hfOy.png)

    Figura 10 - Definindo a base da Câmera.

**Matriz View**

A matriz view conterá a transposta dos vetores da base do espaço da câmera e uma translação caso a origem das coordenadas não sejam compatíveis.

![](https://i.imgur.com/YZoF0FG.png)

        Figura 11 - Definindo a matriz transposta dos vetores da base.

![](https://i.imgur.com/Sr0Hgvn.png)

        Figura 12 - Definindo a matriz de translação.

A implementação da matriz será da seguinte forma.

`mat4 M_view = T * Bt ;`

`mat4 M_model_view = M_view * Model; `

**Espaço da Câmera -> Espaço de Recorte -> Espaço Canônico**

Nesta etapa, utilizaremos a matriz de projeção para passagem do espaço da câmera para o espaço de recorte. No entanto, existe dois tipos de projeções, sendo elas: a projeção perspectiva e a projeção ortogonal. Neste trabalho utilizaremos a projeção perspectiva.

![](https://i.imgur.com/VrxlDfd.png)

    Figura 12 - Projeção paralela e perspectiva, respectivamente.

**Matriz de Projeção**

Definindo a matriz de projeção para causar a distorção perspectiva nos vértices.

![](https://i.imgur.com/lhrhFvs.png)

     Figura 13 - Implementação da matriz de projeção.

Obtendo a matriz model view projection.

`mat4 M_model_view_proj =  M_model_view * M_projection;`

Agora que obtemos a matriz basta aplicar a transformação nos vértices do objeto para irmos para o espaço do recorte. Para ir do espaço do recorte para o espaço canônico, basta dividir todas as coordenadas do vértice por suas respectivas coordenadas w.

![](https://i.imgur.com/IGuOCO8.png)

       Figura 14 - Transformando os vértices do objeto.

![](https://i.imgur.com/IpiNFi4.png)

       Figura 15 - Dividindo as coordenadas dos vértices.

**Espaço Canônico -> Espaço de Tela**

Uma vez no espaço canônico transformaremos os pontos do espaço canônico para o espaço de tela, utilizaremos a matriz View Port para ir para o espaço de tela.

![](https://i.imgur.com/OdjkRQZ.png)

       Figura 16 - Processo do espaço canônico para ir ao espaço de tela.

**Matriz ViewPort**

Construindo a matriz ViewPort

![](https://i.imgur.com/mE4KOjF.png)

        Figura 17 - Matriz ViewPort.

Com a matriz definida podemos aplicar a matriz sobre os vértices e rasterizar as arestas na tela.

![](https://i.imgur.com/G4SF4WE.png)

        Figura 18 - Aplicando a matriz ViewPort nos vértices, 
definindo os pontos a serem ligados e rasterizando as arestas.

![](https://i.imgur.com/DkpOMzO.png)
  
        Figura 19 - Resultado obtido.

**Conclusão**

Consideremos positivo o trabalho pois o algoritmo implementado correspondeu a proposta do trabalho. O projeto também possibilitou um melhor entendimento do processo de transformações do vértice do espaço do objeto até chegar na tela. As dificuldades encontradas foram as multiplicações das matrizes, pois utilizamos a pós-multiplicação e com a utilização da GLM as coordenadas chegavam negativa na tela.




