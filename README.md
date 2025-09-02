# Algoritmo MaxMin Select

Este projeto implementa a seleção simultânea do menor e do maior elemento de uma sequência usando a técnica **divisão e conquista**.
A função é recursiva: divide o intervalo em duas metades, obtém (`min`, `max`) de cada metade e combina os resultados com duas comparações por combinação.

## Lógica da implementação 

```python
def max_min_select(arr, left, right):        # A função recebe a lista e os índices de início (left) e fim (right)
    
    if left == right:                        # Caso 1: só tem 1 elemento no intervalo
        return arr[left], arr[left]          # Esse elemento é ao mesmo tempo o menor e o maior
    
    if right == left + 1:                    # Caso 2: só tem 2 elementos no intervalo
        if arr[left] < arr[right]:           # Faz uma comparação entre eles
            return arr[left], arr[right]     # Retorna o menor primeiro e o maior depois
        else:
            return arr[right], arr[left]     # Se não, inverte a ordem
    
    mid = (left + right) // 2                # Divide o intervalo no meio
    
    min_left, max_left = max_min_select(arr, left, mid)
                                             # Chama recursivamente para a metade esquerda e pega min e max dela
    min_right, max_right = max_min_select(arr, mid + 1, right)
                                             # Chama recursivamente para a metade direita e pega min e max dela
    
    return min(min_left, min_right), max(max_left, max_right)
                                             # Junta os resultados:
                                             # - compara os dois mínimos para achar o menor da lista
                                             # - compara os dois máximos para achar o maior da lista

```

## Como executar o projeto
1. Clone o repositório
```bash
    git clone https://github.com/Frederico-dos-Santos/maxMinSelect.git
```

2. Execute o código
```bash
    python3 main.py
```

### Análise de Complexidade Assintótica 
* 1: 
`a=2`: porque a cada chamada dividimos o problema em 2 subproblemas
`b=2`: porque cada subproblema tem tamanho 𝑛/2.
`f(n)=O(1)`: porque a etapa de combinação usa um número constante de comparações.

* 2:
`log_b a = log_2 2 = 1`
`p = 1`

* 3: Como `𝑓(𝑛) = 𝑂(𝑛1 − 𝜖) = 𝑂 (𝑛0)`, estamos no `Caso 1`.

* 4: `𝑇(𝑛) = Θ(𝑛)`, complexidade linear.
