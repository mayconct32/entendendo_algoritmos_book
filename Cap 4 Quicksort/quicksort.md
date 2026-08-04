# Dividir para conquistar

A ideia básica é dividir o problema original em partes menores e mais gerenciáveis, até que sejam fáceis de resolver ou tenham uma solução conhecida. Você pode usar as soluções dos subproblemas para construir a solução do problema original. 

<br>

# Quicksort

O quicksort é um algoritmo de ordenação que utiliza a estratégia dividir para conquistar, e é muito utilizado na prática. Sua velocidade depende do pivô(elemento de referência) escolhido. No caso médio, o quicksort tem tempo de execução O(n log n), mas no pior caso, o seu tempo de execução será O(n^2).

1. Escolha um pivô(elemento de referência) no array.

2. particione o array em dois subarrays, separando-os entre elementos menores do que o pivô e elementos maiores do que o pivô.

3. execute o quicksort recursivamente em ambos os subarrays.

<img src="imagens/qsort.png">

<img src="imagens/qsort_funcionamento.png">

**pior caso O(n^2):**

<img src="imagens/qsort_pior_caso.png">

**caso médio O(n log n):**

<img src="imagens/qsort_caso_medio.png">


**Implementação em python:**
<a href="./quicksort.py">quicksort.py</a>

<br>

# Notação Big O revisada

O algoritmo quicksort é mais rápido que o merge sort, mesmo os dois tendo tempo de execução O(n log n) (o quicksort raramente funcionará no pior caso). Isso acontece porque a notação Big O não leva em consideração o tempo de cada operação; ela considera somente o número de operações. De modo geral, quando se está comparando o tempo de execuções diferentes, não há necessidade de medir o tempo de cada operação: O(log n) continuará sendo mais rápido que O(n), independentemente do tempo de cada operação, na maioria dos casos. Porém, essa comparação é feita entre dois algoritmos com o mesmo tempo Big O; por isso, faz todo sentido se atentar a esse detalhe.

<img src="imagens/big_o.png">

**Medindo o tempo de execução dos algoritmos pesquisa linear e pesquisa binária, considerando o tempo de cada operação:**

<img src="imagens/big_o_pesquisa.png">