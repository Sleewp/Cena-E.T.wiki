# Arquitetura e Tecnologias

## Visão Técnica

O projeto foi desenvolvido utilizando a Unity Engine, com implementação das mecânicas e sistemas de interação por meio da linguagem C#.

A organização do código utiliza scripts independentes para controlar diferentes responsabilidades do jogo, como movimentação do jogador, movimentação dos agentes, tratamento de colisões e transição entre cenas.

## Tecnologias Utilizadas

### Unity Engine

A Unity foi utilizada como ambiente principal de desenvolvimento, permitindo a construção do cenário tridimensional, configuração dos personagens, aplicação de materiais e integração dos scripts.

### C#

A linguagem C# foi utilizada para implementar a lógica de funcionamento do jogo, incluindo:

- Movimentação dos personagens.
- Controle de velocidade.
- Aceleração.
- Detecção de colisões.
- Movimentação automatizada por waypoints.
- Reinicialização de posições.
- Gerenciamento de cenas.

### Componentes da Unity

O projeto utiliza recursos nativos da Unity, como:

- `MonoBehaviour`: classe-base dos scripts associados aos objetos da cena.
- `Transform`: controle de posição, rotação e escala.
- `Vector3`: representação de posições e direções tridimensionais.
- `Time.deltaTime`: controle de movimentação independente da taxa de quadros.
- `OnCollisionEnter`: identificação de colisões físicas.
- `OnTriggerEnter`: identificação de entrada em áreas de gatilho.
- `SceneManager`: gerenciamento de cenas.

## Organização dos Scripts

| Arquivo | Classe | Responsabilidade |
|---|---|---|
| player.cs | player | Movimentação, aceleração e interação do jogador com obstáculos e agentes. |
| agent.cs | agent | Movimentação automatizada por waypoints e reinicialização do agente. |
| wall.cs | Walls | Tratamento da colisão do jogador com paredes e reinicialização dos objetos. |
| endScene.cs | ChangeSceneOnCollision | Identificação da colisão com o jogador e carregamento da cena final. |

## Fluxo Geral de Funcionamento

1. A Unity inicializa os objetos e seus respectivos componentes.
2. O script `player.cs` controla a movimentação e a velocidade do jogador.
3. O script `agent.cs` executa o deslocamento dos agentes pelos waypoints configurados.
4. Os sistemas de colisão identificam interações entre o jogador e os elementos do cenário.
5. Dependendo do objeto atingido, o jogador pode perder velocidade, retornar à posição inicial ou avançar para a cena final.

## Estrutura de Desenvolvimento

O projeto separa as responsabilidades de programação em scripts específicos, facilitando a identificação e manutenção das funcionalidades.

Essa organização permite compreender individualmente os sistemas de movimentação, colisão e gerenciamento de cenas, sem concentrar toda a lógica em um único arquivo.