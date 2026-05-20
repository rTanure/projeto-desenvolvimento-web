# **CSI606-2026-01 - Remoto - Proposta de Trabalho Final**

## *Discente: Richardy Rodrigues Tanure

<!-- Descrever um resumo sobre o trabalho. -->

### Resumo
  O trabalho consiste no desenvolvimento de um Sistema de Partidas de Blackjack Multiplayer em Tempo Real. A plataforma online permitirá que usuários participem de partidas de Blackjack (21) em salas separadas, com comunicação em tempo real por WebSockets, autenticação de usuários, gerenciamento de perfil, ranking, histórico de pontuação e recursos sociais.

  A lógica principal do jogo será centralizada no servidor, que será responsável por controlar o baralho, validar jogadas, distribuir cartas, aplicar as regras da banca e sincronizar o estado global da partida. O cliente atuará como uma interface reativa, exibindo ao usuário o estado atualizado da sala e permitindo a realização das ações disponíveis em cada turno.

<!-- Apresentar o tema. -->
### 1. Tema

  O trabalho final tem como tema o desenvolvimento de uma plataforma online para partidas multiplayer de Blackjack (21), com foco em comunicação em tempo real, autenticação, salas de jogo e sincronização de estado entre servidor e clientes.

<!-- Descrever e limitar o escopo da aplicação. -->
### 2. Escopo

  Este projeto terá as seguintes funcionalidades:

  - Gestão de acesso e perfil:
    - Sistema de cadastro e login de usuários para preservação dos dados.
    - Perfil individual contendo estatísticas de vitórias e derrotas.

  - Sistema de salas e partidas:
    - Lobby para visualização e escolha de salas de jogo disponíveis.
    - Separação dos contextos da aplicação por meio de rooms utilizando WebSockets.
    - Mecânica de jogo automatizada, incluindo distribuição de cartas e lógica da banca.
    - Controle de turnos e tempo limite para as jogadas de cada usuário.

  - Persistência e ranking:
    - Placar global (leaderboard) com os melhores jogadores da plataforma.
    - Registro histórico da pontuação acumulada por partida.

  - Camada social:
    - Sistema de amizades para visualizar usuários online.
    - Chat em tempo real dentro das salas para interação entre os competidores.

  - Cliente web:
    - Aplicação web reativa para participação nas partidas, visualização das salas, interação com o chat e consulta ao perfil do usuário.

<!-- Apresentar restrições de funcionalidades e de escopo. -->
### 3. Restrições

  Neste trabalho não serão considerados, inicialmente, apostas com dinheiro real, integração com meios de pagamento ou qualquer funcionalidade relacionada a jogos de azar monetizados. O sistema será desenvolvido apenas como uma plataforma recreativa e acadêmica.

  O plano inicial contempla o desenvolvimento da aplicação web. A possibilidade de uma aplicação mobile ou cross-platform será considerada apenas caso haja tempo disponível após a conclusão das funcionalidades principais.

  Também não faz parte do escopo inicial a implementação de torneios complexos, personalização avançada de mesas ou bots com inteligência artificial para substituir jogadores humanos.

  A funcionalidade de gestão das partidas será implementada caso haja tempo. A principal funcionalidade alvo é a lista de amizades e o chat em tempo real com os amigos.

<!-- Construir alguns protótipos para a aplicação, disponibilizá-los no Github e descrever o que foi considerado. //-->
### 4. Protótipo

  ![alt text](image.png)

  ![alt text](image-1.png)

  ![alt text](image-3.png)
### 5. Referências