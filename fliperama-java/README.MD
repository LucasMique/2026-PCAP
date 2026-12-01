# Fliperama em Java (MeuApp v5.0)

## O que e
Programa de terminal com menu que cadastra, lista e exclui jogadores (fichas da classe Jogador numa ArrayList), roda dois jogos, Adivinhe o Numero e Pedra, Papel e Tesoura, e conta quantas partidas cada jogador jogou.
Veio do meu fliperama.cpp (v4.0), reescrito em Java com classe, ArrayList, Scanner e PrintWriter.

## Como compilar e rodar
javac Fliperama.java
java Fliperama

## Arquivos
- Fliperama.java: o fliperama inteiro (classe Jogador, menu, cadastro, exclusao, um jogo, salvar e carregar)
- jogadores.csv: uma linha por jogador, no formato apelido,partidas (nome e numero de partidas jogadas)

## C++ x Java: o que mudou
| O que | No fliperama.cpp (linha) | No Fliperama.java (linha) |
|---|---|---|
| guardar um jogador | apelidos.push_back(novo) (l. 98) | jogadores.add(novo) (l. 124) |
| comparar apelidos | == (l. 58) | .equals(procurado) (l. 68) |
| a funcao que cadastra | void cadastrar(... &apelidos, ...) (l. 87) | static void cadastrar(ArrayList<Jogador> jogadores) (l. 107) |
| gravar no arquivo | ofstream arquivo(ARQUIVO) (l. 66) | PrintWriter arquivo = new PrintWriter(ARQUIVO) (l. 76) |
| o arquivo que nao existe | ifstream sem teste: o while nem entra (l. 75) | if (!arquivo.exists()) return; (l. 93) |
| a lista passada ao metodo | vector<string> &apelidos, com & (l. 87) | ArrayList<Jogador> jogadores, sem & (l. 107) |

## O que o Java decidiu por mim
Em C++ ofstream falhava calado, caso arquivo nao abria, o programa nao avisava. Em Java, salvar e carregar declaram throws IOException (l. 75 e 87). Avisa que mexer com arquivo pode dar erro, e quem chama trata ou repassa.
Por isso cadastrar, excluir e os dois jogos, que chamam salvar, tambem declaram throws IOException, ate a main (l. 262), que repassam o aviso.

## Autoavaliacao
| Criterio | Conceito que espero | Onde se prova (arquivo e linha) |
|---|---|---|
| 1. Estrutura, compilacao e Git | B | Fliperama.java l. 1-8 (cabecalho LIAC), l. 262 (main); .gitignore com *.class; commits: [seu historico, um por fase]; camelCase (ex.: lerNumero l. 47, jogarAdivinhe l. 160) |
| 2. Cadastro: fichas e lista | B | Fliperama.java l. 16-19 (classe Jogador), l. 47-57 (lerNumero recusa fora da faixa e letra), l. 64-73 (buscar com .equals na l. 68), l. 107-127 (cadastrar: vazio ou virgula l. 113-116, repetido l. 118-121), l. 143-158 (excluir, -1 conferido na l. 150) |
| 3. Jogos e partidas | B | Fliperama.java l. 160-192 (jogarAdivinhe, soma l. 190 e salvar l. 191), l. 220-247 (jogarPedraPapel, soma l. 245 e salvar l. 246), l. 211-218 (lerJogada aceita maiusculas, l. 212 e 215) |
| 4. Persistencia | B | Fliperama.java l. 75-85 (salvar), l. 87-105 (carregar), l. 125 (salvar apos cadastrar), l. 156 (apos excluir), l. 266 e 285 (carregar ao abrir e salvar ao sair), jogadores.csv |
| 5. Documentacao e comparacao | B | README.md (tabela C++ x Java com seis linhas; throws IOException explicado em "O que o Java decidiu por mim") |