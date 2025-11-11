# Docker Setup

Este projeto inclui configuração Docker para facilitar o desenvolvimento e deploy.

## Pré-requisitos

- Docker
- Docker Compose

## Configuração

1. Copie o arquivo `env.example` para `.env`:
   ```bash
   cp env.example .env
   ```

2. Edite o arquivo `.env` e configure todas as variáveis de ambiente necessárias:
   - Credenciais do banco de dados PostgreSQL
   - Chaves do Google OAuth
   - Chaves do Stripe
   - Chave da API OpenAI

## Uso

### Desenvolvimento

Para subir o projeto em modo desenvolvimento:

```bash
docker-compose up -d
```

Isso irá:
- Iniciar o banco de dados PostgreSQL
- Construir e iniciar a aplicação Next.js
- Executar as migrations do Prisma automaticamente

### Parar os containers

```bash
docker-compose down
```

### Ver logs

```bash
docker-compose logs -f app
```

### Reconstruir a aplicação

```bash
docker-compose build --no-cache app
docker-compose up -d
```

### Executar migrations manualmente

```bash
docker-compose exec app prisma migrate deploy
```

### Acessar o banco de dados

```bash
docker-compose exec postgres psql -U postgres -d fsw_aparatus
```

## Variáveis de Ambiente

Todas as variáveis necessárias estão documentadas no arquivo `env.example`. Certifique-se de configurar:

- `DATABASE_URL`: URL de conexão com o PostgreSQL
- `GOOGLE_CLIENT_ID` e `GOOGLE_CLIENT_SECRET`: Para autenticação OAuth
- `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET` e `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY`: Para pagamentos
- `OPENAI_API_KEY`: Para o chat com IA
- `NEXT_PUBLIC_APP_URL`: URL pública da aplicação

## Notas

- O banco de dados PostgreSQL usa um volume persistente, então os dados são mantidos mesmo após parar os containers
- Para limpar completamente os dados do banco, use: `docker-compose down -v`
- A aplicação está configurada para executar migrations automaticamente na inicialização

