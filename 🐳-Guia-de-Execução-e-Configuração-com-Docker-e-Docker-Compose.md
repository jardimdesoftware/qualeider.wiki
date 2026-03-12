Este documento descreve o processo completo para configurar e executar o ambiente do projeto QuaLeiDer utilizando Docker e Docker Compose. Ele inclui a construção de containers para o frontend (Next.js), backend (NestJS), banco de dados (PostgreSQL), cache (Redis) e um proxy reverso (Nginx).

## 📦 Pré-requisitos
Antes de iniciar, verifique se os seguintes requisitos estão instalados em sua máquina:

- [Docker](https://www.docker.com/products/docker-desktop)
- [Docker Compose](https://docs.docker.com/compose/)

📁 Estrutura de Pastas Esperada

```
/
├── backend/
│   ├── Dockerfile
│   ├── prisma/
│   └── src/
│
├── frontend/
│   ├── Dockerfile
│   └── src/
│
├── nginx/
│   └── nginx.conf
│
└── docker-compose.yml
```
## 🌐 Dockerfile Frontend

Configuração do dockerfile para imagem do frontend

```dockerfile
FROM node:20-alpine AS deps

WORKDIR /usr/appFrontend

COPY package*.json ./

RUN npm ci

FROM node:20-alpine AS builder

WORKDIR /usr/appFrontend

COPY --from=deps /usr/appFrontend/node_modules ./node_modules
COPY . .

ARG NEXT_PUBLIC_API_URL
ENV NEXT_PUBLIC_API_URL=${NEXT_PUBLIC_API_URL}

RUN npm run build

FROM node:20-alpine AS runner

WORKDIR /usr/appFrontend

ENV NODE_ENV=production

COPY package*.json ./

RUN npm ci --omit=dev --ignore-scripts

COPY --from=builder /usr/appFrontend/.next ./.next
COPY --from=builder /usr/appFrontend/public ./public
COPY --from=builder /usr/appFrontend/next.config.ts ./next.config.ts

EXPOSE 3000

CMD ["npm", "run", "start"]
```

## 🌐 Dockerfile Backend

Configuração do dockerfile para imagem do backend:

```dockerfile
FROM node:20-alpine AS builder

WORKDIR /usr/appBackend

COPY package*.json ./
COPY prisma ./prisma/
COPY tsconfig*.json ./

RUN npm ci

COPY . .

RUN npx prisma generate
RUN npm run build

FROM node:20-alpine AS production

WORKDIR /usr/appBackend

RUN apk add --no-cache wget

COPY package*.json ./
COPY prisma ./prisma/

RUN npm ci --omit=dev --ignore-scripts
RUN npx prisma generate

COPY --from=builder /usr/appBackend/dist ./dist

EXPOSE 3000

CMD ["sh", "-c", "npx prisma migrate deploy && npm run start:prod"]
```

## 🔑 Variáveis de Ambiente
Antes de configurar o docker compose, você precisa criar um arquivo .env na raiz do projeto. Utiçize o .env.example como modelo.

## ✅ Variáveis de Ambiente Necessárias

| Variável                            | Descrição                                                                 |
|-------------------------------------|---------------------------------------------------------------------------|
| `POSTGRES_USER`           | Nome de usuário do banco de dados PostgreSQL |
| `POSTGRES_PASSWORD`           | Senha do usuário do banco de dados |
| `POSTGRES_DB`           | Nome do banco de dados PostgreSQL |
| `DATABASE_URL`           | String de conexão completa com o banco PostgreSQL |
| `JWT_SECRET`           | Chave secreta usada para assinar o token JWT |
| `JWT_EXPIRATION`           | Tempo de expiração do token (ex: 24h) |
| `SMTP_HOST`           | Host do servidor SMTP |
| `SMTP_PORT`           | Porta do servidor SMTP |
| `SMTP_USER`           | Nome de usuário para autenticação SMTP |
| `SMTP_PASSWORD`           | Senha para autenticação SMTP |
| `SMTP_FROM`           | Endereço de e-mail remetente |
| `REDIS_HOST`           | Host do servidor Redis |
| `REDIS_PORT`           | Porta do servidor Redis |
| `REDIS_PASSWORD`           | Senha do Redis |
| `NEXT_PUBLIC_API_URL`           | URL da API para o frontend |

## ⚙️ Configuração do Docker Compose Para Ambiente de Testes

No arquivo `docker-compose-development.yml`, os quatros serviços principais são definidos:

```yaml
services:
  postgres:
    image: postgres:14-alpine
    container_name: postgres
    ports:
      - "5432:5432"
    restart: unless-stopped
    environment:
      POSTGRES_USER: ${POSTGRES_USER:-postgres}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-postgres}
      POSTGRES_DB: ${POSTGRES_DB:-qualeider}
    volumes:
      - pgdata:/var/lib/postgresql/data
    networks:
      - qualeider-network
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER:-postgres}"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    container_name: qualeider-redis
    ports:
      - "6379:6379"
    restart: unless-stopped
    volumes:
      - redis_data:/data
    command: redis-server --appendonly yes --requirepass ${REDIS_PASSWORD:-qualeider_redis}
    networks:
      - qualeider-network
    healthcheck:
      test: ["CMD", "redis-cli", "-a", "${REDIS_PASSWORD:-qualeider_redis}", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    container_name: qualeider-backend
    restart: on-failure
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    environment:
      DATABASE_URL: "postgresql://${POSTGRES_USER:-postgres}:${POSTGRES_PASSWORD:-postgres}@postgres:5432/${POSTGRES_DB:-qualeider}?schema=public"
      JWT_SECRET: ${JWT_SECRET:-secret}
      JWT_EXPIRATION: ${JWT_EXPIRATION:-24h}
      PORT: 3000
      NODE_ENV: ${NODE_ENV:-production}
      REDIS_HOST: redis
      REDIS_PORT: 6379
      REDIS_PASSWORD: ${REDIS_PASSWORD:-qualeider_redis}
    ports:
      - "3002:3000"
    networks:
      - qualeider-network
    healthcheck:
      test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "http://localhost:3000/api/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
      args:
        NEXT_PUBLIC_API_URL: /api
    container_name: qualeider-frontend
    restart: on-failure
    ports:
      - "3001:3000"
    networks:
      - qualeider-network
    healthcheck:
      test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "http://localhost:3000"]
      interval: 30s
      timeout: 10s
      retries: 3

  nginx:
    image: nginx:alpine
    container_name: qualeider-nginx
    ports:
      - "8080:80"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      frontend:
        condition: service_healthy
      backend:
        condition: service_healthy
    networks:
      - qualeider-network

volumes:
  pgdata:
    driver: local
  redis_data:
    driver: local

networks:
  qualeider-network:
    driver: bridge
```

## ⚙️ Configuração do Docker Compose Para Ambiente de Produção

No arquivo `docker-compose-prod.yml`, os quatros serviços principais são definidos:

```yaml
```

## 🚀 Executando o Projeto

Com todos os arquivos configurados corretamente, para executar a aplicação com docker:

```bash
docker compose up --build
```
Para rodar em background:
```bash
docker compose up --build -d
```
Para parar a aplicação:
```bash
docker compose down
```
Para parar e apagar os dados do banco (recomeçar do zero):
```bash
docker compose down -v
```
Para ver logs em tempo real:
```bash
docker compose logs -f
```
Para ver logs apenas do backend:
```bash
docker compose logs -f backend
```

## ☑ Conclusão
Após a conclusão, os serviços estarão disponíveis em:

- 🌐 Aplicação (via Nginx): http://localhost:8080
- 🧠 API: http://localhost:8080/api
- 📄 Swagger: http://localhost:8080/api
- 🖥️ Frontend direto: http://localhost:3001
- 🔧 Backend direto: http://localhost:3002/api

