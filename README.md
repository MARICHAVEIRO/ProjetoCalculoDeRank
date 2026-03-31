Calculadora de Partidas Rankeadas
📌 Descrição
Este projeto implementa uma função que calcula o saldo de vitórias de um jogador em partidas ranqueadas e determina o nível correspondente com base na quantidade de vitórias.

O objetivo é praticar conceitos fundamentais de programação como:

Variáveis

Operadores

Estruturas de decisão

Laços de repetição

Funções

⚙️ Funcionamento
A função calcularRank(vitorias, derrotas) recebe como parâmetros:

Vitórias: número de partidas vencidas.

Derrotas: número de partidas perdidas.
O saldo é calculado como:

Código
saldoVitorias = vitórias - derrotas
Com base na quantidade de vitórias, o jogador é classificado em um nível:

Vitórias	Nível
Ferro
11–20	Bronze
21–50	Prata
51–80	Ouro
81–90	Diamante
91–100	Lendário
≥ 101	Imortal
