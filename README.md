# Crivo de Eratóstenes - Encontrando Números Primos

Este projeto implementa o algoritmo **Crivo de Eratóstenes** para encontrar todos os números primos até um número \( N \) fornecido pelo usuário. O Crivo de Eratóstenes é um algoritmo eficiente para calcular todos os números primos menores ou iguais a um número \( N \).

## Como Funciona?

O algoritmo começa marcando todos os números de 0 a \( N \) como potenciais primos. Em seguida, começa a partir do número 2 e elimina os múltiplos de cada número primo encontrado. O processo é repetido até que todos os múltiplos dos números primos sejam eliminados. No final, os números que permanecem como "não eliminados" são os números primos.

## Como Usar

1. Clone ou faça o download deste repositório.
2. Compile o código C.
3. Execute o programa e insira o número até o qual deseja encontrar os números primos.
4. O programa exibirá todos os números primos até o valor fornecido.

### Exemplo de Execução

```bash
Digite o número até o qual você quer encontrar os números primos: 30
Numeros primos até 30:
2 3 5 7 11 13 17 19 23 29
