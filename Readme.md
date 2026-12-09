# Demolidor (minisumo) — Reinforcement Learning with Q-Learning

Projeto de um agente de controle para um robô minisumo em ambiente simulado no Webots. O objetivo é aprender, por meio de aprendizado por reforço, a executar ações que permitam empurrar uma caixa para fora de uma arena circular, mantendo o próprio robô dentro dos limites.

O projeto explora a aplicação de aprendizado por reforço em robótica, considerando as limitações de percepção, representação de estados e controle de um robô com sensores embarcados. O robô é cego de propósito: o estado não inclui a posição da caixa, pensando em um robô físico sem sensor para vê-la.

## Objetivo

Desenvolver um agente baseado em Q-Learning capaz de aprender uma estratégia de movimentação e interação com um objeto em um ambiente físico simulado.

O aprendizado ocorre por tentativa e erro: o agente seleciona ações, observa as consequências e atualiza seus valores de estado-ação com base nas recompensas recebidas.

## Demonstração

![Demo](demo.gif)

O vídeo apresenta o comportamento do agente durante a simulação, incluindo a seleção de ações e a interação com o ambiente.

## Como executar

### Pré-requisitos

- Webots instalado.
- Compilador C compatível com o projeto.
- Make, caso seja utilizado o Makefile disponibilizado.

### Compilação

Clone o repositório:

```bash
git clone https://github.com/Ema028/demolidor-qlearning
cd demolidor-qlearning
```

Compile o controlador:

```bash
make
```

### Execução

1. Abra o ambiente do projeto no Webots.
2. Verifique se o controlador está associado ao robô.
3. Execute a simulação.
4. Acompanhe as ações do agente e os resultados dos episódios pelo console do Webots.

### Observações

Os parâmetros de aprendizado e as condições iniciais estão definidos no código do controlador e podem ser ajustados para novos experimentos.

A tabela Q é salva em `qtable.bin` a cada 50 episódios e carregada ao iniciar, então uma nova execução continua do que foi aprendido antes (com epsilon reiniciado em 1,0).

## Tecnologias

- C
- Webots
- Q-Learning
- Encoders
- GPS e Supervisor do Webots para avaliação da simulação

## Arquitetura do agente

O agente utiliza Q-Learning tabular, com uma representação discreta do estado do ambiente.

### Espaço de estados

O estado é composto pela combinação de duas classificações:

- **Região do robô:** centro, meio, borda ou fora da arena. Vem da distância ao centro, obtida pelo GPS do simulador.
- **Condição de movimento:** normal, lento ou bloqueado. Vem dos encoders das rodas.

A combinação resulta em 12 estados possíveis:

`4 regiões × 3 condições de movimento = 12 estados`

A representação reduz a complexidade do espaço de estados, permitindo armazenar os valores de aprendizado em uma tabela Q.

### Espaço de ações

O agente pode selecionar entre cinco ações:

- Frente
- Direita
- Esquerda
- Rotacionar
- Trás

Cada ação é executada durante cinco iterações do controlador antes de uma nova decisão, correspondendo a 320 ms com um `TIME_STEP` de 64 ms.

Essa abordagem permite que o robô execute movimentos durante um intervalo de tempo antes de avaliar novamente o estado.

### Aprendizado

O agente utiliza uma tabela Q para armazenar os valores estimados de cada par estado-ação.

Parâmetros utilizados:

| Parâmetro | Valor |
|---|---:|
| Número de estados | 12 |
| Número de ações | 5 |
| Learning rate (α) | 0.1 |
| Discount factor (γ) | 0.95 |
| Duração da ação | 5 passos |
| Epsilon inicial | 1.0 |
| Decaimento de epsilon | × 0.995 por episódio |
| Epsilon mínimo | 0.05 |

A atualização considera a recompensa acumulada durante a execução da ação e o desconto temporal correspondente à sua duração.

A exploração é controlada por uma política epsilon-greedy, com redução gradual de epsilon entre episódios.

## Recompensas e término dos episódios

O agente recebe recompensas conforme os eventos observados durante a simulação.

Há condições terminais específicas:

- **Sucesso:** a caixa ultrapassa o limite da arena, gerando recompensa positiva de +100.
- **Falha:** o robô ultrapassa o limite da arena, gerando recompensa negativa de -100.

Nos demais passos, a recompensa é pequena: +5 ao avançar com movimento bloqueado (contato com a caixa), +2 ao avançar com movimento lento, -3 na região de borda e -1 nos demais casos.

O GPS do robô e a posição da caixa obtida pelo Supervisor são utilizados para identificar as condições terminais. A posição da caixa não é fornecida à política.

## Resultados e estado atual

O agente já conseguiu empurrar a caixa para fora da arena durante o treino, mas o comportamento ainda não é consistente e a política permanece em desenvolvimento.

Resultados de duas execuções de treino, a segunda continuando a tabela Q (`qtable.bin`) da primeira:

| Execução | Vitórias | Episódios | Taxa |
|---|---:|---:|---:|
| 1 | 3 | 135 | 2,2% |
| 2 | 9 | 85 | 10,6% |

Taxas cumulativas por execução, com epsilon ainda alto (cerca de 0,65 no episódio 85 da segunda execução), ou seja, a maior parte das decisões ainda era aleatória. Ainda não é possível separar quanto da melhora vem de aprendizado. A avaliação com política congelada e comparação com uma política aleatória está entre os próximos passos.

Os experimentos também permitiram identificar limitações na representação de estados e na capacidade de percepção do ambiente, especialmente em relação à posição relativa entre o robô e a caixa. Essas observações orientam as possíveis evoluções da arquitetura.

## Limitações identificadas

A principal limitação da arquitetura atual é a ausência de percepção direta da posição relativa da caixa.

O agente utiliza informações relacionadas à própria movimentação e à sua região na arena, mas não consegue determinar diretamente a direção em que deve se movimentar para encontrar ou se aproximar do objeto.

Consequentemente, situações fisicamente diferentes podem ser representadas pelo mesmo estado, mesmo quando exigiriam ações distintas.

Essa limitação reduz a capacidade de aprender uma estratégia direcionada de aproximação e empurrão.

## Implementado

- Odometria baseada nos encoders.
- Camada determinística de recuperação de borda: entra em modo de recuperação a 0,185 m do centro e sai a 0,154 m, girando em direção ao centro e avançando.

## Próximos passos

- Avaliar com política congelada, sementes fixas e comparação com uma política aleatória.
- Ablações, uma mudança por vez (por exemplo, desligar a camada de recuperação de borda).
- Substituir o GPS pela odometria na região do estado, para aproximar do robô físico.
- Testar uma memória simples no estado (por exemplo, a última ação), mantendo o robô cego.
- Investigar a interação entre a política de exploração e os mecanismos de segurança.
- Avaliar a generalização da política em diferentes condições iniciais.

## Considerações

O projeto é um experimento de aplicação de aprendizado por reforço em robótica.

Além da implementação do Q-Learning, permite investigar os efeitos da representação de estados, da observabilidade parcial e da integração entre aprendizado e controle determinístico.
