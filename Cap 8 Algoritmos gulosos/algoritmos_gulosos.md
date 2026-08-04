# Algoritmos gulosos

Um algoritmo guloso é aquele que toma a decisão baseada no que é melhor para aquele momento, o que não garantirá a melhor resposta sempre, mas na maioria dos casos irá executar de forma muito mais rápida. Ele é muito utilizado para encontrar uma resposta aproximada em problemas que não possuem uma solução ideal rápida, mas em alguns casos, podem fornecer a soluçao perfeita. 

**O problema da mochila**

>"Suponha que você seja um ladrão ganancioso e esteja em uma loja com sua mochila. Na loja existem diversos itens que você pode roubar. Porém você só pode levar aquilo que caiba na sua mochila, que só suporta 16 quilos. Você está tentando maximizar o valor dos itens que colocará na sua mochila."

O ideal seria testar para todos os conjuntos de itens possíveis e descobrir qual conjunto maximizará o valor roubado. Isso funciona, mas é uma solução muito lenta **O(2^n)**.

forma gulosa de solucioná-lo:

1. Pegue o item mais caro que caiba na sua mochila

2. Pegue o próximo item mais caro que caiba na sua mochila, e assim por diante.

Esta solução é próxima o suficiente da solução ideal e é muito mais rápida **O(n^2)**



<br>

# Conjuntos

Na matemática, os conjuntos representam a reunião de diversos objetos únicos, dentro da programação, ela também é uma estrutura de dados. Com os conjuntos, é possível realizar diversas operações, sendo elas: União, Intersecção e diferença.

<img src="imagens/conjuntos.jpg">

**Em python:**

<img src="imagens/conjuntos_set.png">

<img src="imagens/conjuntos_python.png">