# Infraestrutura e Implantação

[⬅ Voltar para Documentação de Arquitetura](Documentação-de-Arquitetura)

---

# Visão de Implantação {#section-deployment-view}

## 7.1 Nível de Infraestrutura 1 (Visão Geral)

A infraestrutura do QuaLeiDer foi projetada seguindo o princípio de **containerização**, garantindo paridade entre os ambientes de desenvolvimento e produção.

**Diagrama de Visão Geral**

![Visão de implantação](https://raw.githubusercontent.com/jardimdesoftware/qualeider/main/images/deployment-view.png)

**Motivação**

A escolha por uma arquitetura baseada em containers (Docker) visa:
1.  **Portabilidade:** O sistema pode ser movido entre diferentes provedores de nuvem com mínimo esforço.
2.  **Reprodutibilidade:** O ambiente de produção é virtualmente idêntico ao local, reduzindo bugs do tipo "funciona na minha máquina".

**Características de Qualidade e Desempenho**

*   **Disponibilidade:** O banco de dados utiliza volumes persistentes para garantir durabilidade dos dados. O container da aplicação é configurado para reinício automático em caso de falhas (`restart: always`).
*   **Segurança:** O banco de dados reside em uma rede privada interna, não acessível diretamente pela internet pública. A comunicação externa é criptografada via HTTPS.
*   **Escalabilidade:** A arquitetura stateless da aplicação permite escalar horizontalmente adicionando mais réplicas do container backend.

**Mapeamento de Blocos de Construção**

| Elemento de Software | Elemento de Infraestrutura | Configuração |
| :--- | :--- | :--- |
| **Backend (NestJS)** | Container Docker (Node.js 18-alpine) | 512MB RAM, 1 vCPU |
| **Banco de Dados** | Container/Serviço PostgreSQL 14 | Volume persistente SSD |
| **Frontend** | Dispositivo do Usuário (Browser/App) | Acesso via HTTPS |

## 7.2 Nível de Infraestrutura 2 (Detalhes dos Ambientes)

### Requisitos de Infraestrutura para Produção

### Ambiente de Produção (atual)

O QuaLact roda em produção em **https://alexandrejota.me**, numa **VM da Oracle Cloud Infrastructure (OCI)**, modelo IaaS:

| Item | Como está |
| --- | --- |
| Provedor | Oracle Cloud Infrastructure (VM Ubuntu LTS com IP público reservado) |
| Portas abertas | 22 (SSH), 80 (redireciona para HTTPS) e 443 |
| Proxy reverso | nginx no host com TLS Let's Encrypt, HSTS e redirecionamento de HTTP para HTTPS; aliases `www.` e `qualact.` |
| Aplicação | containers Docker: frontend (Next.js), backend (NestJS) e PostgreSQL, sem portas públicas |
| Imagens | GHCR (`qualeider-backend` e `qualeider-frontend`), multi-arquitetura amd64/arm64, com a mesma versão nas duas |
| Deploy | workflow `deploy-oci.yml`: copia compose e nginx por SCP, faz pull da versão nova, sobe os containers, confere a saúde e volta à versão anterior se falhar |
| Gerenciamento | Portainer CE (`docker-compose.management.yml`) em `127.0.0.1:9443`, ligado e verificado pelo workflow `ops-observabilidade.yml` |
| Observabilidade | Prometheus, Loki, Promtail, Tempo, OpenTelemetry Collector, cAdvisor e Grafana (`docker-compose.observability.yml`), todos em `127.0.0.1` |
| Carga | k6 contra produção (workflows `k6-production` e `k6-capacity-production`) |
| Infraestrutura como código | Terraform em [`infra/terraform`](https://github.com/jardimdesoftware/qualeider/tree/main/infra/terraform) (provider `oracle/oci`): VCN, internet gateway, sub-rede pública, security list (SSH só do CIDR do admin, 80 e 443), VM `VM.Standard.A1.Flex` com cloud-init e IP público reservado com `prevent_destroy`. O README do módulo explica como importar a VM atual |
| Compressão e cache | nginx do stack com gzip (HTML, CSS, JS, JSON e SVG) e `proxy_cache` de 30 dias para `/_next/static` |

A VM é compartilhada com outro sistema (EduTrace, na porta interna 8080); o QuaLact usa a porta interna 8081. O passo a passo de provisionamento está em `docs/operations/PRODUCTION.md`.

Os requisitos abaixo continuam valendo como base para qualquer provedor:

**Requisitos Mínimos:**

*   **Runtime:** Container Docker compatível com Node.js 18+ (Alpine Linux).
*   **Banco de Dados:** PostgreSQL 14+ gerenciado (ou em container com volume persistente).
*   **Recursos de Computação:** Mínimo de 1 vCPU e 512MB RAM para a API.
*   **Segurança de Rede:**
    *   Banco de dados em rede privada (VPC), sem acesso público direto.
    *   API exposta apenas via HTTPS (Porta 443) através de Load Balancer ou Proxy Reverso.
*   **Variáveis de Ambiente:** Mecanismo seguro para injeção de secrets (`JWT_SECRET`, credenciais de banco e email).

### Ambiente de Desenvolvimento (Local)

O ambiente local utiliza **Docker Compose** para orquestrar as dependências, permitindo que novos desenvolvedores iniciem o projeto com um único comando.

**Diagrama de Implantação - Local**

![Desenvolvimento local](https://raw.githubusercontent.com/jardimdesoftware/qualeider/main/images/local-development-view.png)

**Detalhes da Configuração:**

*   **Orquestração:** Arquivo `docker-compose.yml` na raiz do projeto.
*   **Banco de Dados:** Imagem oficial `postgres:14-alpine`.
    *   Dados persistidos em volume local (`./.docker/postgres-data`).
*   **Hot Reload:** O código fonte é montado como volume no container da API, permitindo atualização em tempo real sem rebuild.

