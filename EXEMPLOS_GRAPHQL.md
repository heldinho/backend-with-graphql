# 📚 Guia de Uso do GraphQL - Criar Usuário

## 🚀 Passo a Passo

### 1. Iniciar a Aplicação

```bash
npm run start:dev
```

### 2. Acessar o GraphQL Playground

Abra seu navegador em: **http://localhost:3000/graphql**

### 3. Criar um Novo Usuário

No painel esquerdo do GraphQL Playground, digite a seguinte mutation:

```graphql
mutation {
  createUser(createUserInput: {
    email: "joao@example.com"
    name: "João Silva"
    password: "senha123"
  }) {
    id
    email
    name
    createdAt
    updatedAt
  }
}
```

### 4. Executar a Mutation

Clique no botão **▶ Play** (ou pressione `Ctrl + Enter` / `Cmd + Enter`)

### 5. Resultado Esperado

Você receberá uma resposta como esta:

```json
{
  "data": {
    "createUser": {
      "id": 1,
      "email": "joao@example.com",
      "name": "João Silva",
      "createdAt": "2024-01-15T10:30:00.000Z",
      "updatedAt": "2024-01-15T10:30:00.000Z"
    }
  }
}
```

## 📝 Campos Obrigatórios

Para criar um usuário, você precisa fornecer:

- **email**: String (deve ser um email válido)
- **name**: String (nome do usuário)
- **password**: String (mínimo de 6 caracteres)

## 🔍 Verificar Usuários Criados

### Listar Todos os Usuários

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

### Buscar um Usuário Específico

```graphql
query {
  user(id: 1) {
    id
    email
    name
    createdAt
  }
}
```

## ⚠️ Validações

O sistema valida automaticamente:

- ✅ Email deve ter formato válido
- ✅ Todos os campos são obrigatórios
- ✅ Senha deve ter no mínimo 6 caracteres
- ✅ Email deve ser único (não pode repetir)

## 🎯 Exemplos Adicionais

### Exemplo 1: Criar Usuário Mínimo

```graphql
mutation {
  createUser(createUserInput: {
    email: "maria@example.com"
    name: "Maria Santos"
    password: "123456"
  }) {
    id
    email
    name
  }
}
```

### Exemplo 2: Criar e Retornar Apenas ID e Email

```graphql
mutation {
  createUser(createUserInput: {
    email: "pedro@example.com"
    name: "Pedro Oliveira"
    password: "senhaSegura123"
  }) {
    id
    email
  }
}
```

## 🛠️ Usando cURL (Linha de Comando)

Se preferir usar cURL ao invés do Playground:

```bash
curl -X POST http://localhost:3000/graphql \
  -H "Content-Type: application/json" \
  -d '{
    "query": "mutation { createUser(createUserInput: { email: \"teste@example.com\", name: \"Teste User\", password: \"senha123\" }) { id email name createdAt } }"
  }'
```

## 📌 Dicas

1. **GraphQL Playground**: Use o painel direito para ver a documentação completa do schema
2. **Autocomplete**: O Playground oferece autocomplete enquanto você digita
3. **Variáveis**: Você pode usar variáveis para tornar as queries mais limpas (veja exemplo abaixo)

### Usando Variáveis no Playground

**Query Variables** (painel inferior esquerdo):
```json
{
  "input": {
    "email": "ana@example.com",
    "name": "Ana Costa",
    "password": "senha123"
  }
}
```

**Query** (painel principal):
```graphql
mutation CreateUser($input: CreateUserInput!) {
  createUser(createUserInput: $input) {
    id
    email
    name
    createdAt
  }
}
```

