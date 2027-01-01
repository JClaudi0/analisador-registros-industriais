# Lista 4 - Analisador de Registros de Máquina Industrial

Projeto escrito em **linguagem C**.

## O que o programa faz
Lê 10 valores inteiros (registros de uma máquina industrial) e oferece análises em cima
dles: listar, separar pares e ímpares, somar tudo, achar maior e menor e listar os que
ficaram acima da média.

## Menu principal
1. Cadastrar 10 valores inteiros
2. Listar registros
3. Mostrar números pares e ímpares
4. Calcular a soma total
5. Identificar o maior e o menor valor
6. Registros acima da média (desafio extra)
0. Sair

## Funções do programa
`cadastrar_valores`, `listar_valores`, `mostrar_pares_impares`, `calcular_soma`,
`calcular_maior_menor`, `contar_acima_media`

## Como compilar e rodar
```bash
gcc -o analisador lista4_analisador_registros_maquina_industrial.c
./analisador
```
