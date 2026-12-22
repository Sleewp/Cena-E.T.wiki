# Sistema do Jogador

## Visão Geral

O sistema do jogador é responsável por controlar o deslocamento do personagem durante a experiência.

A implementação está localizada no arquivo `player.cs`, desenvolvido em C# utilizando componentes e recursos da Unity Engine.

O sistema permite movimentação contínua para frente, deslocamento lateral, aceleração progressiva e interação com obstáculos e agentes.

## 1. Variáveis e Configurações

O script utiliza variáveis públicas para permitir a configuração dos parâmetros de movimentação diretamente pelo Inspector da Unity.

| Variável | Função |
|---|---|
| speed | Velocidade atual do jogador. |
| lateralSpeed | Velocidade do deslocamento lateral. |
| maxSpeed | Limite máximo de velocidade. |
| acceleration | Intensidade da aceleração. |
| speedReduction | Fator utilizado para reduzir a velocidade após atingir um obstáculo. |
| defaultRotation | Armazena a rotação inicial do jogador. |
| defaultPosition | Armazena a posição inicial do jogador. |

## 2. Inicialização

No método `Start()`, o script armazena a posição e a rotação iniciais do personagem.

Essas informações são utilizadas posteriormente para restaurar o estado inicial do jogador quando ocorre uma colisão com um agente.

## 3. Movimentação

O método `movePlayer()` controla o deslocamento do personagem.

A movimentação é dividida em dois componentes:

### Movimento para Frente

O personagem avança continuamente utilizando a variável `speed`.

### Movimento Lateral

O deslocamento lateral é controlado pela entrada horizontal do jogador, obtida por meio de `Input.GetAxis("Horizontal")`.

A velocidade lateral é ajustada de acordo com a velocidade atual do personagem.

O deslocamento final é aplicado utilizando `transform.Translate()`.

## 4. Sistema de Aceleração

O método `increaseSpeed()` controla o aumento progressivo da velocidade.

Enquanto a velocidade atual estiver abaixo do limite máximo, o script adiciona aceleração ao valor de velocidade.

Quando o limite é alcançado, a velocidade é ajustada para o valor máximo configurado.

Essa lógica utiliza estruturas condicionais `if` e `else`.

## 5. Detecção de Colisão com Agentes

O método `OnCollisionEnter()` identifica colisões físicas com objetos que possuem a tag `Agent`.

Quando essa condição é atendida, o método `resetPosition()` é executado.

O procedimento restaura a posição e a rotação iniciais do jogador e define sua velocidade novamente para 25.

## 6. Detecção de Obstáculos

O método `OnTriggerEnter()` identifica quando o jogador entra em contato com objetos que possuem a tag `Obstacle`.

Quando isso acontece, o método `reduceSpeed()` é chamado.

A redução ocorre por meio da multiplicação da velocidade atual pelo fator `speedReduction`.

## 7. Reinicialização do Jogador

O método `resetPosition()` é responsável por restaurar os valores iniciais do personagem.

Ele executa três operações:

- Restaura a posição inicial.
- Restaura a rotação inicial.
- Define a velocidade para 25.

## 8. Principais Recursos Utilizados

- `transform.Translate()`
- `Input.GetAxis()`
- `Time.deltaTime`
- `OnCollisionEnter()`
- `OnTriggerEnter()`
- `CompareTag()`
- Estruturas condicionais.
- Métodos e variáveis em C#.

## Arquivo de Implementação

O código-fonte completo pode ser consultado no arquivo:

[player.cs](https://github.com/Sleewp/Cena-E.T/blob/main/player.cs)