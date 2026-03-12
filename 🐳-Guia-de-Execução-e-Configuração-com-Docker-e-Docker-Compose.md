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
| `POSTGRES_USER`           |  |
| `POSTGRES_PASSWORD`           |  |
| `POSTGRES_DB`           |  |
| `DATABASE_URL`           |  |
| `JWT_SECRET`           |  |
| `JWT_EXPIRATION`           |  |
| `SMTP_HOST`           |  |
| `SMTP_PORT`           |  |
| `SMTP_USER`           |  |
| `SMTP_PASSWORD`           |  |
| ``           |  |
| ``           |  |
