# Projeto Pomodoro - Autenticação Completa

## Descrição

Este projeto consiste em uma aplicação Pomodoro desenvolvida com React no frontend e Node.js com MySQL no backend. Nesta versão foi implementado um sistema completo de autenticação de usuários, incluindo cadastro, login, recuperação de senha, proteção de rotas e controle de sessão.

O objetivo é garantir que apenas usuários autenticados possam acessar os recursos da aplicação, mantendo a segurança dos dados e a separação das informações de cada usuário.

---

# Tecnologias Utilizadas

## Frontend

* React
* React Router DOM
* Axios
* Context API

## Backend

* Node.js
* Express
* MySQL
* JWT (JSON Web Token)
* bcrypt

## Banco de Dados

* MySQL

---

# Funcionalidades Implementadas

## Cadastro de Usuário

* Registro de novos usuários.
* Validação de campos obrigatórios.
* Senhas armazenadas utilizando hash seguro com bcrypt.
* Impede cadastro de e-mails já existentes.

## Login

* Autenticação integrada ao backend.
* Validação de credenciais.
* Geração de token JWT após login.
* Armazenamento da sessão do usuário.

## Recuperação de Senha

* Solicitação de redefinição de senha.
* Geração de token temporário.
* Redefinição da senha através do token.
* Fluxo funcional para ambiente de desenvolvimento.

## Proteção de Rotas

* Usuários não autenticados não podem acessar o sistema.
* Tentativas de acesso direto por URL são bloqueadas.
* Redirecionamento automático para a tela de login.

## Controle de Sessão

* Sessão mantida através do token JWT.
* Logout remove o token armazenado.
* Necessário realizar novo login para acessar novamente o sistema.

## Personalização

* Exibição de mensagem de boas-vindas ao usuário após login.

Exemplo:

Bem-vindo, João!

## Proteção de Recursos

As rotas abaixo exigem autenticação:

* Configurações (Settings)
* Tarefas (Tasks)
* Dashboard Pomodoro

Cada usuário possui acesso apenas aos seus próprios dados.

---

# Como Executar o Projeto

## 1. Clonar o Repositório

```bash
git clone URL_DO_REPOSITORIO
```

---

## 2. Configurar o Backend

Entrar na pasta da API:

```bash
cd backend
```

Instalar dependências:

```bash
npm install
```

Criar arquivo .env:

```env
PORT=3000

DB_HOST=localhost
DB_USER=root
DB_PASSWORD=sua_senha
DB_NAME=pomodoro_db

JWT_SECRET=segredo_jwt
```

Executar o servidor:

```bash
npm run dev
```

Servidor disponível em:

```text
http://localhost:3000
```

---

## 3. Configurar o Frontend

Entrar na pasta do frontend:

```bash
cd frontend
```

Instalar dependências:

```bash
npm install
```

Executar aplicação:

```bash
npm run dev
```

Aplicação disponível em:

```text
http://localhost:5173
```

---

# Estrutura do Banco de Dados

Tabela users:

```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(150) UNIQUE,
    password VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

Tabela password_reset_tokens:

```sql
CREATE TABLE password_reset_tokens (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT,
    token VARCHAR(255),
    expires_at DATETIME
);
```

---

# Como Testar

## 1. Cadastro

1. Acesse a tela de cadastro.
2. Informe nome, e-mail e senha.
3. Clique em "Cadastrar".
4. Verifique a mensagem de sucesso.

Resultado esperado:

* Usuário salvo no banco de dados.

---

## 2. Login

1. Acesse a tela de login.
2. Informe e-mail e senha cadastrados.
3. Clique em "Entrar".

Resultado esperado:

* Login realizado.
* Token gerado.
* Redirecionamento para o Pomodoro.

---

## 3. Uso da Aplicação

Após o login:

* Acessar Dashboard.
* Criar tarefas.
* Editar configurações.
* Utilizar o temporizador Pomodoro.

Resultado esperado:

* Todas as funcionalidades disponíveis normalmente.

---

## 4. Recuperação de Senha

1. Clique em "Esqueci minha senha".
2. Informe o e-mail cadastrado.
3. Receba o token gerado pelo sistema.
4. Utilize o token para criar uma nova senha.

Resultado esperado:

* Nova senha salva com sucesso.
* Login possível utilizando a nova senha.

---

## 5. Logout

1. Clique em "Sair" no menu.

Resultado esperado:

* Token removido.
* Usuário redirecionado para login.

---

## 6. Tentativa de Acesso sem Login

1. Copie uma URL protegida.

Exemplo:

```text
http://localhost:5173/tasks
```

2. Abra em uma aba sem autenticação.

Resultado esperado:

* Acesso negado.
* Redirecionamento para a tela de login.

---

# Considerações Finais

O projeto implementa autenticação segura utilizando hash de senha com bcrypt e controle de sessão via JWT. Todas as funcionalidades principais do Pomodoro estão protegidas e acessíveis apenas para usuários autenticados, garantindo maior segurança e organização dos dados.
