# Fliperama em C (MeuApp v3.0)

## O que e
Programa de terminal com menu que cadastra, lista e exclui jogadores em vetores, roda o jogo Adivinhe o Numero (de 1 a 100) e conta quantas partidas cada jogador terminou, salvando em arquivo ao sair e relendo ao abrir.
Veio do cadastro e do Adivinhe do meu Fliperama em Python (jogadores.py e advinhe.py, v2.0), reescritos em C com vetores de tamanho fixo e strings de caracteres.

## Como compilar e rodar
gcc -Wall fliperama.c -o fliperama
./fliperama

## Arquivos
- fliperama.c: o programa inteiro (menu, cadastro, exclusao, listagem, jogo, salvar e carregar)
- jogadores.csv: uma linha por jogador, no formato apelido,partidas (no Python havia uma coluna a mais, o nome)

## Python x C: o que mudou
| O que | No jogadores.py (linha) | No fliperama.c (linha) |
|---|---|---|
| guardar um jogador | jogadores.append(novo) (l. 50) | strcpy(apelidos[qtd], novo) (l. 87) |
| comparar apelidos | == (l. 82) | strcmp(...) == 0 (l. 53) |
| abrir sem arquivo | exists(ARQUIVO) (l. 141) | fopen == NULL (l. 163) |
| cadastro cheio | nao existe: a lista cresce sozinha (l. 50) | if (qtd >= CAPACIDADE) (l. 75) |
| tirar um jogador | jogadores.pop(i) (l. 122) | deslocar os dois vetores e qtd = qtd - 1 (l. 118-122) |
| quantos jogadores existem | len(jogadores) (l. 59) | int qtd, passado de funcao em funcao (l. 188) |

## O que o C me obrigou a decidir
O vetor chega as funcoes sem copia: o nome do vetor e o endereco do primeiro elemento, entao cadastrar e excluir mexem direto nos vetores da main (l. 70 e 106).
O qtd chega com copia: o int e copiado a cada chamada, por isso cadastrar e excluir devolvem o novo qtd (l. 91 e 125) e a main o guarda (l. 199 e 203).

## Autoavaliacao
| Criterio | Conceito que espero | Onde se prova (arquivo e linha) |
|---|---|---|
| 1. Estrutura, compilacao e Git | B | fliperama.c l. 1-8 (cabecalho LIAC), l. 185 (main); gcc -Wall sem avisos; .gitignore; commits: [seu historico, sete ou mais]; CAPACIDADE e TAM_APELIDO l. 15-16, o 19 do %19s nas l. 46 e 166 |
| 2. Cadastro: menu, funcoes e vetores | B | fliperama.c l. 29-42 (ler_numero recusa fora da faixa e letra), l. 49-58 (buscar), l. 70-92 (cadastrar: cheio l. 75, repetido l. 82), l. 94-104 (listar), l. 106-126 (excluir: -1 na l. 113, desloca os vetores nas l. 118-121 e diminui qtd na l. 122) |
| 3. Jogo e partidas | B | fliperama.c l. 128-157 (jogar_advinhe), l. 135 (confere o -1), l. 154 (tentativas mostradas), l. 155 (soma depois do laco, so quando acerta) |
| 4. Persistencia | B | fliperama.c l. 60-68 (salvar), l. 159-171 (carregar; sem arquivo abre vazio na l. 163), l. 90 (salvar apos cadastrar), l. 123 (apos excluir), l. 156 (apos cada partida), l. 191 e 209 (carregar ao abrir e salvar ao sair), jogadores.csv |
| 5. Documentacao e comparacao | B | README.md (tabela Python x C com seis linhas; vetor sem copia e qtd com copia explicados em "O que o C me obrigou a decidir") |