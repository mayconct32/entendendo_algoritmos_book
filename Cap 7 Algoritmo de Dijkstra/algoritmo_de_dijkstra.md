# Algoritmo de Dijkstra

>"Você usou a pesquisa em largura no capítulo anterior, então sabe que ela retornará **o caminho com o menor número de segmentos**. E se, em vez disso, quiser fazer **o caminho mais rápido?** O caminho mais rápido pode ser encontrado com um algoritmo diferente, chamado **algoritmo de Dijkstra**.
"

O algoritmo de Dijkstra é um algoritmo de busca em grafos ponderados com arestas com pesos positivos, usado para encontrar um elemento com o menor caminho possível.

<img src="imagens/grafo.png">

1. Encontre o vértice mais "barato". Este é o vértice em que você consegue chegar no menor tempo possível.

2. Atualize o custo dos vizinhos desse vértice.

3. Repita até que você tenha feito isso para cada vértice do grafo.

4. Calcule o caminho final.

<img src="imagens/dijkstra.png">

**Implementação em python:**
<a href="./algoritmo_de_dijkstra.py">algoritmo_de_dijkstra.py</a>