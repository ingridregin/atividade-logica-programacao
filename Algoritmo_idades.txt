algoritmo_idades.txt
ALGORITMO: CONTAGEM DE MAIORES E MENORES DE IDADE

INÍCIO

    idades ← [15, 18, 21, 16, 25, 17]

    maiores ← 0
    menores ← 0

    PARA cada idade em idades FAÇA

        SE idade >= 18 ENTÃO
            maiores ← maiores + 1
        SENÃO
            menores ← menores + 1
        FIMSE

    FIMPARA

    ESCREVA "Quantidade de maiores de idade:", maiores
    ESCREVA "Quantidade de menores de idade:", menores

FIM
