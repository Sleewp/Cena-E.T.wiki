# Colisões e Transição de Cena

## Visão Geral

O projeto utiliza diferentes sistemas de colisão para controlar a interação do jogador com os elementos do cenário.

Esses sistemas permitem identificar contatos com agentes, obstáculos, paredes e objetos responsáveis pelo encerramento da experiência.

A implementação está distribuída entre os arquivos `player.cs`, `agent.cs`, `wall.cs` e `endScene.cs`.

## 1. Colisão com Agentes

A detecção de colisão com os agentes é realizada no script `player.cs`, utilizando o método `OnCollisionEnter()`.

Quando o objeto atingido possui a tag `Agent`, o jogador retorna à posição inicial.

O sistema também restaura sua rotação e redefine sua velocidade para 25.

## 2. Colisão com Obstáculos

A detecção de obstáculos utiliza o método `OnTriggerEnter()`.

Quando o jogador entra em contato com um objeto identificado pela tag `Obstacle`, o método `reduceSpeed()` é executado.

A velocidade é reduzida por meio de um fator de multiplicação configurado na variável `speedReduction`.

## 3. Colisão com Paredes

O arquivo `wall.cs` contém a classe `Walls`, responsável por tratar colisões do jogador com as paredes do cenário.

O script possui referências aos objetos do jogador e do agente.

No método `Start()`, são armazenadas as posições iniciais desses objetos.

Quando uma colisão com um objeto identificado pela tag `Player` é detectada, o script acessa os componentes `player` e `agent` por meio de `GetComponent()`.

Em seguida, executa os métodos `resetPosition()` de cada componente, quando disponíveis.

Esse procedimento permite reiniciar a posição do jogador e do agente após o contato com as paredes.

## 4. Transição para a Cena Final

O arquivo `endScene.cs` contém a classe `ChangeSceneOnCollision`.

Sua responsabilidade é identificar a colisão do jogador com o objeto associado ao encerramento da fase.

O método `OnCollisionEnter()` verifica se o objeto atingido possui a tag `Player`.

Quando a condição é verdadeira, o sistema executa:

`SceneManager.LoadScene("Scenes/Fim");`

Esse comando carrega a cena final configurada no projeto.

## 5. Recursos Utilizados

- `OnCollisionEnter()`
- `OnTriggerEnter()`
- `CompareTag()`
- `GetComponent()`
- `SceneManager.LoadScene()`
- `Transform`
- `Vector3`
- Tags de identificação de objetos.
- Métodos de reinicialização.

## Arquivos de Implementação

- [player.cs](https://github.com/Sleewp/Cena-E.T/blob/main/player.cs)
- [agent.cs](https://github.com/Sleewp/Cena-E.T/blob/main/agent.cs)
- [wall.cs](https://github.com/Sleewp/Cena-E.T/blob/main/wall.cs)
- [endScene.cs](https://github.com/Sleewp/Cena-E.T/blob/main/endScene.cs)