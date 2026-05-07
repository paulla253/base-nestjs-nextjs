# Controle Financeiro v1

Este é o repositório do projeto Controle Financeiro v1.

## Estrutura do Projeto

- `backend/`: API desenvolvida com NestJS.

## Como Executar

### Pré-requisitos

- Docker
- Docker Compose

### Passos para rodar o projeto

Para subir todos os serviços, execute o comando abaixo na raiz do projeto:

```bash
docker-compose up --build
```

- A API (Backend) estará disponível em `http://localhost:3000`.
- O Frontend estará disponível em `http://localhost:3001`.

## Desenvolvimento

### Backend

Para rodar o backend localmente sem Docker:

1. Entre na pasta `backend`: `cd backend`
2. Instale as dependências: `npm install`
3. Inicie em modo de desenvolvimento: `npm run start:dev`

### Frontend

Para rodar o frontend localmente sem Docker:

1. Entre na pasta `frontend`: `cd frontend`
2. Instale as dependências: `npm install`
3. Inicie em modo de desenvolvimento: `npm run dev`
