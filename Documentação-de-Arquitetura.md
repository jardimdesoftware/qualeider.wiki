# Documentação de Arquitetura

Documentação de arquitetura do QuaLeiDer, migrada do documento arc42 que antes vivia solto na raiz do repositório de código. Estrutura baseada no [arc42](https://arc42.org/), adaptada em páginas menores para facilitar a navegação.

## Diagrama de Contexto

![Contexto do Sistema](https://raw.githubusercontent.com/jardimdesoftware/qualeider/main/images/system-context.png)

Mostra como o QuaLeiDer se relaciona com produtores, associações e sistemas externos. Detalhes em [Contexto e Escopo](Contexto-e-Escopo).

## Legenda Diagrama de Contexto

- **Produtor de Leite**: usuário final que registra coletas e gerencia seu rebanho.
- **Associação**: gestora que convida produtores e consulta relatórios agregados.
- Comunicação via REST API (JSON/HTTPS), autenticação JWT Bearer Token.

## Diagrama de Container

![Decomposição em Módulos](https://raw.githubusercontent.com/jardimdesoftware/qualeider/main/images/module-decomposition.png)

Decomposição do backend em módulos (Clean Architecture: domain/application/infrastructure/presentation). Detalhes em [Blocos de Construção e Visão de Execução](Blocos-de-Construcao-e-Execucao).

## Legenda Diagrama de Container

- **Frontend**: Next.js, App Router.
- **Backend**: NestJS, 4 camadas (domain, application, infrastructure, presentation).
- **PostgreSQL**: banco de dados principal via Prisma ORM.
- **Nginx**: proxy reverso (produção/simulação local).

## Índice completo

| Página | Conteúdo |
|---|---|
| [Restrições Arquiteturais](Restricoes-Arquiteturais) | Restrições técnicas, organizacionais, legais e de segurança |
| [Contexto e Escopo](Contexto-e-Escopo) | Atores externos, interfaces de domínio e contexto técnico |
| [Estratégia de Solução](Estrategia-de-Solucao) | Decisões arquiteturais fundamentais (Clean Architecture, JWT, Prisma, EventEmitter, Docker) |
| [Blocos de Construção e Visão de Execução](Blocos-de-Construcao-e-Execucao) | Decomposição em módulos e fluxos de sequência (login, coleta diária) |
| [Infraestrutura e Implantação](Infraestrutura-e-Implantacao) | Ambientes de produção e desenvolvimento local |
| [Arquitetura de Segurança](Arquitetura-de-Seguranca) | JWT, hashing, headers de segurança, rate limiting, LGPD |
| [Observabilidade e Tratamento de Erros](Observabilidade-e-Tratamento-de-Erros) | Logging estruturado, filtros de exceção, estratégia de consultas |
| [Plano de Testes](Plano-de-Testes) | Estratégia de testabilidade, factories, mocks, cobertura |
| [Documento de Modelagem de Dados](Documento-de-Modelagem-de-Dados) | Entidades principais, diagrama ER, regras de negócio |
| [Decisões Arquiteturais (ADRs)](Decisoes-Arquiteturais) | Registro das decisões e seus motivos |
| [Requisitos de Qualidade](Requisitos-de-Qualidade) | Árvore de qualidade e cenários |
| [Riscos e Débitos Técnicos](Riscos-e-Debitos-Tecnicos) | Riscos e débitos conhecidos, com plano de mitigação |
| [Glossário](Glossario) | Termos técnicos usados na documentação |
