# Documentação da Solução - Cara ou Coroa Firebase

Esta documentação apresenta a estrutura de telas da aplicação móvel "Cara ou Coroa" e a persistência de dados integrada ao Firebase (Authentication e Cloud Firestore).

---

## 1. Interface da Aplicação (Telas)

### 1.1. Tela de Acesso (Login)
Permite que o usuário insira suas credenciais (e-mail e senha) para autenticação. Caso não possua conta, pode navegar para a tela de cadastro.

<img width="447" height="822" alt="telalogin" src="https://github.com/user-attachments/assets/f9cc96eb-27d6-4d10-b351-148470091661" />

### 1.2. Tela de Cadastro
Formulário para registrar novos jogadores no sistema com Nome Completo, URL da Foto de Perfil, E-mail e Senha.

<img width="447" height="823" alt="telacadastro" src="https://github.com/user-attachments/assets/584f1d1c-5219-4a44-9947-c647f3fb74f9" />

### 1.3. Tela do Jogo (Cara ou Coroa)
Tela principal de partida single-player contra o sistema. Apresenta o perfil do jogador atualmente autenticado, o histórico de vitórias/derrotas e a pontuação atual (1 ponto por vitória).

<img width="450" height="826" alt="telajogo" src="https://github.com/user-attachments/assets/0c5b4787-3a10-4dce-ae72-135e3e9b341e" />

### 1.4. Tela de Ranking
Apresenta a classificação dos jogadores ordenados por pontuação (número de vitórias). A visualização exibe o jogador atualmente autenticado em destaque juntamente com os usuários de pontuações mais próximas e superiores.

<img width="448" height="824" alt="telaranking" src="https://github.com/user-attachments/assets/2ba9c9c3-06a3-4e7b-9376-4688ce221db0" />

---

## 2. Estrutura e Persistência de Dados (Firebase)

### 2.1. Autenticação (Firebase Authentication)
Gerenciamento de acesso e controle dos usuários cadastrados com provedor de e-mail e senha, gerando um identificador único (`UID`).

<img width="842" height="700" alt="firebase2" src="https://github.com/user-attachments/assets/612a4220-12ad-4515-a76a-2ae5ad6e5428" />

### 2.2. Banco de Dados Remoto (Cloud Firestore)
Os dados dos jogadores estão estruturados na coleção `clientes`, utilizando o `UID` como chave do documento.

**Campos salvos por usuário:**
- `id` (string): Identificador único correspondente ao UID do Authentication.
- `nome` (string): Nome completo exibido no app e no ranking.
- `foto` (string): Link para a foto de perfil.
- `vitorias` (number): Quantidade total de vitórias do usuário.
- `derrotas` (number): Quantidade total de derrotas do usuário.
- `pontuacao` (number): Pontuação atual do usuário.

<img width="1532" height="666" alt="firebase1" src="https://github.com/user-attachments/assets/14b15960-12a0-4abb-beb8-492c67794d1d" />
