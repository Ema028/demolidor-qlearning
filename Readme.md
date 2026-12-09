# Minisumo — Reinforcement Learning with Q-Learning

Projeto de um agente de controle para um robô minisumo em ambiente simulado no Webots. O objetivo é aprender, por meio de aprendizado por reforço, a executar ações que permitam empurrar uma caixa para fora de uma arena circular, mantendo o próprio robô dentro dos limites.

O projeto explora a aplicação de aprendizado por reforço em robótica, considerando as limitações de percepção, representação de estados e controle de um robô com sensores embarcados.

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
git clone <URL_DO_REPOSITORIO>
cd <NOME_DO_REPOSITORIO>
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

- **Região do robô:** centro, meio, borda ou fora da arena.
- **Condição de movimento:** normal, lento ou bloqueado.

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
| Epsilon mínimo | 0.05 |

A atualização considera a recompensa acumulada durante a execução da ação e o desconto temporal correspondente à sua duração.

A exploração é controlada por uma política epsilon-greedy, com redução gradual de epsilon entre episódios.

## Recompensas e término dos episódios

O agente recebe recompensas conforme os eventos observados durante a simulação.

Há condições terminais específicas:

- **Sucesso:** a caixa ultrapassa o limite da arena, gerando recompensa positiva de +100.
- **Falha:** o robô ultrapassa o limite da arena, gerando recompensa negativa de -100.

O GPS do robô e a posição da caixa obtida pelo Supervisor são utilizados para identificar essas condições durante a simulação. Essas informações não são fornecidas diretamente à política como informações sobre a posição relativa do objeto.

## Resultados e estado atual

O agente já demonstrou capacidade de concluir a tarefa em episódios de teste, conseguindo empurrar a caixa para fora da arena.

Entretanto, o comportamento ainda não é consistente, e a política permanece em desenvolvimento.

Os experimentos também permitiram identificar limitações na representação de estados e na capacidade de percepção do ambiente, especialmente em relação à posição relativa entre o robô e a caixa.

Essas observações orientam as possíveis evoluções da arquitetura.

## Limitações identificadas

A principal limitação da arquitetura atual é a ausência de percepção direta da posição relativa da caixa.

O agente utiliza informações relacionadas à própria movimentação e à sua região na arena, mas não consegue determinar diretamente a direção em que deve se movimentar para encontrar ou se aproximar do objeto.

Consequentemente, situações fisicamente diferentes podem ser representadas pelo mesmo estado, mesmo quando exigiriam ações distintas.

Essa limitação reduz a capacidade de aprender uma estratégia direcionada de aproximação e empurrão.

## Possíveis evoluções

- Incorporar odometria baseada nos encoders e orientação medida pela IMU.
- Implementar uma camada determinística de navegação e recuperação de borda.
- Ampliar a representação de estado com informações de percepção do objeto, caso novos sensores estejam disponíveis.
- Avaliar a generalização da política em diferentes condições iniciais.
- Investigar a interação entre a política de exploração e os mecanismos de segurança.

## Considerações

O projeto é um experimento de aplicação de aprendizado por reforço em robótica.

Além da implementação do Q-Learning, permite investigar os efeitos da representação de estados, da observabilidade parcial e da integração entre aprendizado e controle determinístico.
