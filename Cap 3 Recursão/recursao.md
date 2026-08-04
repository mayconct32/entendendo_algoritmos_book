# Funções recursivas

Em sua forma mais simples, uma função recursiva é uma função que invoca a si mesma.

**Caso-base e caso recursivo**

>“**O caso recursivo** é quando a função chama a si mesma. **O caso-base** é quando a função não chama a si mesma novamente, de forma que o programa não se torna um loop infinito”

A cada chamada, a função se aproxima do caso base.

**Implementação em python:**
<a href="./recursao.py">recursao.py</a>

<br>

# Pilha

Uma pilha é uma estrutura de dados que admite remoção e inserção de novos objetos. Seu funcionamento é simples, o primeiro a entrar é o ultimo a sair. 

<img src="imagens/pilha.png">

<br>

# Pilha de chamada 

Na execução do seu programa, seu computador irá criar uma pilha para armazenar/organizar as chamadas das funções. Quando você chama uma função, ela é adicionada à pilha de chamadas. Se essa função chama uma outra a partir de si, a nova é adicionada à pilha, enquanto a primeira fica pausada em um estado parcialmente concluído, aguardando o retorno da chamada seguinte. Após a execução da função ser finalizada, ela é removida da pilha de chamadas.

<img src="imagens/pilha_chamada.png">
