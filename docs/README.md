# Documentação da Solução — Cara ou Coroa Firebase

## 1. Visão Geral da Solução
A aplicação consiste em um jogo mobile no modo *single-player* de **Cara ou Coroa**, desenvolvido em React Native / Expo e integrado ao **Firebase** para autenticação de usuários e persistência remota de dados. O fluxo permite que o jogador crie uma conta, autentique-se, jogue contra a máquina acumulando pontos a cada vitória e acompanhe sua posição no ranking em relação a outros jogadores.

---

## 2. Arquitetura e Organização do Código-Fonte
O projeto segue uma separação por telas e configuração centralizada do Firebase dentro da pasta `testefirebase`:

* **Ponto de entrada e navegação (`App.js`, `index.js`):** Inicializa a aplicação e gerencia o fluxo de navegação entre as telas autenticado/não autenticado (`Login`, `Cadastro`, `Jogo` e `Ranking`).
* **Configuração do Firebase (`firebaseConfig.js`):** Centraliza a inicialização do SDK do Firebase e exporta as instâncias de autenticação e banco de dados utilizadas pelas telas.
* **Telas da aplicação (`components/pages/`):**
  * `LoginScreen.js`: Tela de autenticação de usuário via e-mail e senha, com acesso ao cadastro e recuperação de senha.
  * `CadastroScreen.js`: Tela de cadastro de novos usuários com os dados necessários para o funcionamento da aplicação e criação do registro inicial do jogador no banco.
  * `JogoScreen.js`: Tela principal do jogo *Cara ou Coroa* contra a máquina, atualizando estatísticas e pontuação do jogador autenticado ao vencer.
  * `RankingScreen.js`: Tela de ranking que exibe a classificação dos jogadores com base na pontuação, destacando o jogador autenticado e os usuários ao redor de sua colocação.

---

## 3. Fluxo de Funcionamento e Persistência no Firebase
A integração remota ocorre em três momentos principais:

1. **Cadastro e autenticação:** O usuário cria sua conta no Firebase Authentication e passa a ter seu perfil de jogador persistido no banco remoto, permitindo o login com sessão/identificação do usuário autenticado.
2. **Partida e atualização de pontuação:** Na tela do jogo, o usuário escolhe entre *Cara* e *Coroa* contra a máquina. Quando vence, sua pontuação (e métricas associadas, como vitórias) é atualizada remotamente no banco de dados.
3. **Consulta do ranking:** A tela de ranking lê as pontuações persistidas no banco e ordena os jogadores para apresentar a colocação do usuário atual junto aos jogadores com pontuações próximas superiores e inferiores.

---

## 4. Tecnologias Utilizadas
* **Frontend / Mobile:** React Native, Expo (`App.js`, `app.json`, `package.json`).
* **Backend / BaaS:** Firebase (Authentication e banco de dados remoto via `firebaseConfig.js`).
* **Controle de Versão:** Git e GitHub.
