# Sistema de Perseguição

## Visão Geral

O sistema de movimentação dos agentes é responsável por controlar o deslocamento automatizado das viaturas pelo cenário.

A implementação está localizada no arquivo `agent.cs`, desenvolvido em C# utilizando recursos da Unity Engine.

O movimento é realizado por meio de waypoints, que representam pontos definidos previamente no ambiente tridimensional.

## 1. Sistema de Waypoints

O script utiliza um array de objetos `Transform` chamado `waypoints`.

Cada elemento representa uma posição que o agente deve alcançar durante seu percurso.

A variável `currentWaypointIndex` identifica qual waypoint está sendo utilizado como destino atual.

O deslocamento começa pelo primeiro ponto definido no array.

## 2. Movimentação do Agente

O método `FollowPath()` controla o deslocamento automatizado.

Primeiramente, o script verifica se existem waypoints configurados.

Em seguida, identifica o waypoint atual e calcula a direção entre sua posição e a posição do agente.

A direção é normalizada utilizando `Vector3.normalized`, permitindo que o agente se desloque com uma direção consistente.

O movimento é aplicado por meio de:

`transform.position += direction * speed * Time.deltaTime;`

## 3. Orientação do Agente

Durante o deslocamento, o método `transform.LookAt()` é utilizado para orientar o agente em direção ao waypoint atual.

Isso permite que a viatura acompanhe a direção do percurso enquanto se movimenta.

## 4. Identificação dos Waypoints

O script utiliza `Vector3.Distance()` para verificar a distância entre o agente e o waypoint atual.

Quando essa distância é menor ou igual ao valor definido em `reachDistance`, o índice do waypoint é incrementado.

Dessa forma, o agente passa a utilizar o próximo ponto configurado no percurso.

## 5. Detecção de Colisão com o Jogador

O método `OnCollisionEnter()` identifica colisões com objetos que possuem a tag `Player`.

Quando uma colisão é detectada, o método `resetPosition()` é executado.

## 6. Reinicialização do Agente

O método `resetPosition()` restaura as condições iniciais do agente.

As operações realizadas são:

- Restauração da posição inicial.
- Restauração da rotação inicial.
- Reinicialização do índice do waypoint para zero.

Isso permite que o agente reinicie seu percurso após a colisão com o jogador.

## 7. Principais Recursos Utilizados

- Arrays de objetos `Transform`.
- `Vector3`.
- `Vector3.normalized`.
- `Vector3.Distance()`.
- `transform.position`.
- `transform.LookAt()`.
- `Time.deltaTime`.
- `OnCollisionEnter()`.
- Estruturas condicionais.
- Métodos e variáveis em C#.

## Arquivo de Implementação

O código-fonte completo pode ser consultado no arquivo:

[agent.cs](https://github.com/Sleewp/Cena-E.T/blob/main/agent.cs)