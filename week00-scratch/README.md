# Semana 0 — Scratch & Pensamento Computacional

## 1. O que é Ciência da Computação

Resolver problemas usando entradas (inputs), um processamento lógico (algoritmo) e gerando saídas (outputs).

## 2. Sistema Binário (0s e 1s)

- Computadores só entendem dois estados elétricos: desligado (0) e ligado (1).
- Cada dígito binário é um bit. 8 bits = 1 byte.
- Pesos das colunas (da direita para a esquerda): cada casa dobra de valor (1, 2, 4, 8, 16, 32, 64, 128...).

| 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 | Conta | Decimal |
|---|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 4 + 1 | 5 |
| 0 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 8 + 2 | 10 |
| 0 | 0 | 0 | 1 | 0 | 0 | 1 | 1 | 16 + 2 + 1 | 19 |

Como converter decimal para binário (ex.: 13):

- Pegue o maior peso menor ou igual a 13 → 8 (coloque 1; sobra 5).
- Cabe 4 em 5 → coloque 1 (sobra 1).
- Não cabe 2 em 1 → coloque 0.
- Cabe 1 em 1 → coloque 1 (sobra 0).
- Resultado: 1101 (8 + 4 + 1 = 13).

Fórmula rápida: com n bits, dá para contar de 0 até 2^n - 1 (com 8 bits, de 0 a 255).

## 3. Como os dados são representados

Tudo no computador vira número:

- **Números:** base 2 (binário).
- **Textos:** tabelas de código como ASCII (letras e símbolos básicos) e Unicode (outros alfabetos e emojis).
- **Cores e Imagens:** sistema RGB (mistura de vermelho, verde e azul).
- **Som e Vídeo:** sequências de números representando frequências e quadros por segundo.

## 4. Algoritmos e Lógica

- **Algoritmo:** um passo a passo lógico e finito para resolver um problema.
- **Eficiência:** quanto menos passos um algoritmo precisa para chegar à resposta, melhor (ex.: busca linear vs. busca binária).

## 5. Conceitos de Programação (vistos no Scratch)

- **Eventos:** gatilho que inicia uma ação (ex.: quando a bandeira verde for clicada).
- **Loops (Repetições):** repetem comandos (ex.: sempre, repita X vezes).
- **Condicionais:** tomada de decisão (ex.: se... então).
- **Variáveis:** "caixinhas" na memória para guardar valores que mudam (ex.: Pontos).
- **Funções / Blocos Personalizados:** agrupam comandos para reaproveitar e organizar o código (ex.: meu bloco Comemorar).

## 6. Meu Projeto da Semana 0

- **Nome:** Catch the Star (Scratch)
- **Status:** check50 8/8 ✅ — Aprovado no cs50.me/cs50x.

**Catch the Star** é um jogo em que o jogador se move pelas teclas para alcançar uma estrela e somar pontos. Nele usei os conceitos da Week 0: evento, loop, condicional e variável.
