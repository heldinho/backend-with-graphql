# NestJS GraphQL PostgreSQL Backend

Projeto backend desenvolvido com NestJS, GraphQL e PostgreSQL.

## 🚀 Tecnologias

- **NestJS** - Framework Node.js progressivo
- **GraphQL** - Query language para APIs
- **PostgreSQL** - Banco de dados relacional
- **TypeORM** - ORM para TypeScript/JavaScript
- **Apollo Server** - Servidor GraphQL

## 📋 Pré-requisitos

- Node.js (v18 ou superior)
- PostgreSQL (v12 ou superior)
- npm ou yarn

## 🔧 Instalação

1. Clone o repositório e instale as dependências:

```bash
npm install
```

2. Configure as variáveis de ambiente:

```bash
cp .env.example .env
```

Edite o arquivo `.env` com suas credenciais do PostgreSQL:

```env
DB_HOST=localhost
DB_PORT=5432
DB_USERNAME=postgres
DB_PASSWORD=sua_senha
DB_DATABASE=nestjs_graphql_db
```

3. Crie o banco de dados no PostgreSQL:

```sql
CREATE DATABASE nestjs_graphql_db;
```

## 🏃 Executando a aplicação

```bash
# Desenvolvimento
npm run start:dev

# Produção
npm run build
npm run start:prod
```

A aplicação estará disponível em:

- **API REST**: http://localhost:3000
- **GraphQL Playground**: http://localhost:3000/graphql

## 📚 Estrutura do Projeto

```
src/
├── main.ts                 # Ponto de entrada da aplicação
├── app.module.ts          # Módulo principal
├── app.controller.ts      # Controller REST básico
├── app.service.ts         # Service básico
└── users/                 # Módulo de usuários (exemplo)
    ├── entities/          # Entidades TypeORM
    ├── dto/               # Data Transfer Objects
    ├── users.resolver.ts  # Resolver GraphQL
    ├── users.service.ts   # Service de negócio
    └── users.module.ts    # Módulo de usuários
```

## 🎯 Exemplo de Uso GraphQL

### Criar um usuário

```graphql
mutation {
  createUser(createUserInput: { email: "user@example.com", name: "John Doe", password: "password123" }) {
    id
    email
    name
    createdAt
  }
}
```

### Listar todos os usuários

```graphql
query {
  users {
    id
    email
    name
    createdAt
    updatedAt
  }
}
```

### Buscar um usuário por ID

```graphql
query {
  user(id: 1) {
    id
    email
    name
  }
}
```

### Atualizar um usuário

```graphql
mutation {
  updateUser(updateUserInput: { id: 1, name: "Jane Doe" }) {
    id
    name
    updatedAt
  }
}
```

### Deletar um usuário

```graphql
mutation {
  removeUser(id: 1) {
    id
    email
  }
}
```

## 🧪 Testes

```bash
# Testes unitários
npm run test

# Testes e2e
npm run test:e2e

# Cobertura de testes
npm run test:cov
```

## 📝 Scripts Disponíveis

- `npm run build` - Compila o projeto
- `npm run start` - Inicia a aplicação
- `npm run start:dev` - Inicia em modo desenvolvimento (watch)
- `npm run start:debug` - Inicia em modo debug
- `npm run start:prod` - Inicia em modo produção
- `npm run lint` - Executa o linter
- `npm run format` - Formata o código

## 🔒 Segurança

⚠️ **Importante**: Este é um projeto de exemplo. Para produção, considere:

- Implementar autenticação e autorização (JWT, Passport)
- Hash de senhas (bcrypt)
- Validação de dados mais robusta
- Rate limiting
- CORS configurado adequadamente
- Variáveis de ambiente seguras

## 📄 Licença

Este projeto é privado e não licenciado.
