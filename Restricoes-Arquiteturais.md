# Restrições Arquiteturais

[⬅ Voltar para Documentação de Arquitetura](Documentação-de-Arquitetura)

---

# Restrições Arquiteturais

Este capítulo documenta as **limitações técnicas, organizacionais e convencionais** que restringem as escolhas arquiteturais do QuaLeiDer. Compreender essas restrições é fundamental para entender por que certas decisões foram tomadas e quais alternativas foram descartadas.

## Restrições Técnicas

Estas são as limitações impostas pela escolha de tecnologias, frameworks, plataformas e ferramentas utilizadas no projeto.

| Restrição                              | Descrição                                                 | Justificativa                                                                                  | Impacto Arquitetural                                                                                                                                                                                            |
| -------------------------------------- | --------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Backend: NestJS + TypeScript**       | Framework obrigatório para desenvolvimento do backend     | Escolha do cliente (IFPE) baseada em maturidade, suporte empresarial e padrões consolidados    | Framework opinativo (Angular-like) com curva de aprendizado alta para quem vem do Express puro; obriga uso de Dependency Injection e arquitetura modular; limita escolhas de bibliotecas ao ecossistema Node.js |
| **Node.js >= 18.x LTS**                | Versão mínima do runtime JavaScript                       | Suporte a features modernas (fetch nativo, async/await, ES2021+) e LTS garantindo estabilidade | Não permite uso de features experimentais de versões 19+; compatibilidade com Prisma 6.x                                                                                                                        |
| **Banco de Dados: PostgreSQL 14+**     | SGBD relacional obrigatório                               | Exigência do IFPE para garantir integridade referencial e ACID compliance em dados de produção | Exclui NoSQL; limita escalabilidade horizontal; exige modelagem relacional rigorosa                                                                                                                             |
| **ORM: Prisma 6.x**                    | Abstração obrigatória para acesso a dados                 | Prisma oferece type-safety, migrations automáticas e prevenção de SQL injection                | Queries complexas podem exigir SQL raw; schema declarativo pode limitar otimizações específicas de PostgreSQL                                                                                                   |
| **Autenticação: JWT (Stateless)**      | Tokens JWT assinados com HS256                            | Arquitetura stateless mandatória para permitir escalabilidade horizontal futura                | Não permite revogação instantânea de tokens; sessões server-side não são opção; tamanho de token aumenta payload HTTP                                                                                           |
| **Hash de Senhas: bcrypt (12 ou 10 rounds)** | Algoritmo de hashing com custo computacional configurável | Padrão da indústria para proteção contra rainbow tables e brute-force                          | Tempo de resposta de login aumenta (200ms); não permite argon2 (mais seguro mas menos maduro)                                                                                                                   |
| **Docker Compose Unificado**        | Containers para Frontend, Backend, Nginx e PostgreSQL | Facilita configuração de ambiente e paridade dev/prod                                          | Exige Docker Desktop; simula ambiente de produção com Proxy Reverso                                                                                                                             |
| **TypeScript >= 5.1.x**                | Superset de JavaScript com tipagem estática               | Type-safety obrigatório para reduzir bugs em tempo de compilação                               | Tempo de build aumenta; configuração de tipos pode ser complexa para bibliotecas sem @types                                                                                                                     |
| **REST API (Padrão HTTP)**             | Protocolo de comunicação entre frontend e backend         | Simplicidade, cacheable, stateless, amplo suporte em bibliotecas                               | Não permite GraphQL (flexibilidade de queries); overfetching/underfetching podem ocorrer                                                                                                                        |
| **Versionamento de API: /api/v1/**     | Prefixo obrigatório em todas as rotas                     | Permite evolução da API sem quebrar clientes existentes                                        | Aumenta tamanho de URLs; força planejamento de breaking changes                                                                                                                                                 |
| **Helmet Middleware**                  | Middleware obrigatório para headers HTTP seguros          | Requisito de segurança para evitar vulnerabilidades conhecidas                                 | Headers configurados automaticamente em todas respostas HTTP                                                                                                                                                    |
| **Rate Limiting (Throttler)**          | Middleware obrigatório para limitar requisições por IP/usuário | Requisito de segurança para prevenir ataques de força bruta e DoS                               | Limites configurados por rota; rotas críticas (login, reset de senha) têm limites mais restritos; retorna HTTP 429 quando excedido                                                                             |

## Restrições Organizacionais

Estas são as limitações impostas pelo contexto do projeto (Fábrica de Software, orçamento, equipe, prazo).

| Restrição                                 | Descrição                                             | Justificativa                                                                                         | Impacto Arquitetural                                                                                                                                    |
| ----------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Fábrica de Software (IFPE)**            | Sistema desenvolvido pela Fábrica de Software do IFPE | Projeto educacional para aplicação prática de engenharia de software; será mantido por futuros alunos | Prioriza clareza de código e boas práticas sobre otimizações prematuras; exige documentação arc42 completa para facilitar transferência de conhecimento |
| **Equipe Reduzida (1-2 desenvolvedores)** | Time pequeno com experiência variada                  | Recursos humanos limitados                                                                            | Arquitetura deve ser simples e autoexplicativa                                                                                                          |
| **Orçamento Zero**                        | Projeto sem financiamento externo                     | Natureza acadêmica sem patrocínio                                                                     | Apenas ferramentas open-source ou com free tier generoso; exclui serviços pagos (AWS RDS, serviços SMTP premium)                                        |
| **Versionamento: GitHub (privado)**       | Repositório open-source                               | Requisito de transparência acadêmica                                                                  | Código deve seguir boas práticas; CI/CD via GitHub Actions                                                                                              |

---

## Restrições Legais

Estas são as limitações impostas pela legislação brasileira que impactam decisões de arquitetura e tratamento de dados.

| Restrição                  | Descrição                               | Justificativa                                                                           | Impacto Arquitetural                                                                                                                                                                                                                                      |
| -------------------------- | --------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **LGPD (Lei 13.709/2018)** | Lei Geral de Proteção de Dados pessoais | Obrigatoriedade legal para sistemas que coletam/processam dados de usuários brasileiros | Logs não podem conter senhas, tokens ou dados sensíveis; banco de dados deve suportar "soft delete" ou anonimização de usuários inativos; necessário implementar mecanismo de "direito ao esquecimento"; dados pessoais devem ter criptografia em repouso |

---

## Convenções de Desenvolvimento

Estas são as regras e padrões adotados pela equipe para garantir consistência e qualidade do código.

| Convenção                                     | Descrição                                                                                                                                                 | Exemplo                                                                                                        | Justificativa                                                                                                                                               |
| --------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Código em Inglês**                          | Variáveis, funções, classes, comentários de código                                                                                                        | `createDailyCollection()`, `UserEntity`, `findByEmail()`                                                       | Padrão da indústria; facilita leitura por desenvolvedores internacionais; bibliotecas de terceiros são em inglês                                            |
| **Documentação em Português**                 | README, arc42, comentários de negócio                                                                                                                     | `# Restrições Arquiteturais`, `// Validação: produtor deve ter associação`                                     | Contexto brasileiro e educacional; stakeholders (IFPE, produtores) falam português; facilita transferência de conhecimento para futuros alunos-mantenedores |
| **Testes em Português**                       | Descrições de testes (describe, it)                                                                                                                       | `describe('Criar convite', () => { it('deve falhar se usuário não existir') })`                                | Facilita compreensão do comportamento esperado por não-desenvolvedores; alinhamento com regras de negócio em português                                      |
| **Path Aliases (@/)**                         | Imports via aliases ao invés de caminhos relativos                                                                                                        | `import { UsersService } from '@/application/users'` ao invés de `'../../application/users'`                   | Reduz complexidade de imports; facilita refatoração; melhora legibilidade                                                                                   |
| **Clean Architecture (4 camadas)**            | Separação obrigatória em Domain, Application, Infrastructure, Presentation                                                                                | `src/domain/entities`, `src/application/services`, `src/infrastructure/prisma`, `src/presentation/controllers` | Testabilidade, baixo acoplamento, independência de frameworks                                                                                               |
| **Naming Conventions**                        | - Controllers terminam em `.controller.ts`<br>- Services terminam em `.service.ts`<br>- DTOs terminam em `.dto.ts`<br>- Entities terminam em `.entity.ts` | `users.controller.ts`, `auth.service.ts`, `create-user.dto.ts`, `user.entity.ts`                               | Facilita navegação no projeto; padrão NestJS; autoexplicativo                                                                                               |
| **Branch Strategy: Git Flow Simplificado**    | - `main`: produção<br>- `develop`: desenvolvimento<br>- `feature/*`: novas funcionalidades<br>- `hotfix/*`: correções urgentes                            | `feature/add-invite-system`, `hotfix/fix-login-bug`                                                            | Organização clara; facilita code review; permite deploys controlados                                                                                        |
| **Commits Semânticos (Conventional Commits)** | Prefixos obrigatórios: `feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `chore:`                                                                           | `feat: adicionar endpoint de criação de convite`, `fix: corrigir validação de email`                           | Changelog automático; facilita rastreamento de mudanças; integração com versionamento semântico                                                             |
| **ESLint + Prettier**                         | Linting e formatação automática obrigatórios                                                                                                              | Configuração: `.eslintrc.js` + `.prettierrc`                                                                   | Consistência de código; reduz debates sobre estilo; CI falha se código não estiver formatado                                                                |
| **Husky + Lint-Staged**                       | Git hooks para validação pré-commit                                                                                                                       | Pre-commit: `eslint --fix`, `prettier --write`, `jest --findRelatedTests`                                      | Garante que código commitado está formatado e testado; reduz builds quebrados                                                                               |
| **100% Type-Safety**                          | TypeScript strict mode desabilitado por pragmatismo, mas types explícitos obrigatórios                                                                    | `const user: User = await findById(id)` ao invés de `const user = await findById(id)`                          | Previne bugs em tempo de compilação; melhora autocomplete; facilita refatoração                                                                             |
| **DTOs para Validação**                       | Toda entrada HTTP deve passar por DTO com class-validator                                                                                                 | `class CreateInviteDto { @IsNotEmpty() userId: number; }`                                                      | Valida dados na borda do sistema; previne injection; documentação automática via Swagger                                                                    |
| **Swagger/OpenAPI Obrigatório**               | Todos os endpoints devem ter decorators Swagger                                                                                                           | `@ApiOperation({ summary: 'Criar convite' })`, `@ApiResponse({ status: 201, type: InviteEntity })`             | Documentação automática da API; facilita integração frontend; serve como contrato                                                                           |

---

## Restrições de Segurança

| Restrição                            | Descrição                                                    | Impacto                                                                                                             |
| ------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------- |
| **Secrets em Variáveis de Ambiente** | Nenhum secret (JWT_SECRET, DB_PASSWORD) pode estar hardcoded | Exige configuração de `.env` local; CI/CD deve usar GitHub Secrets                                                  |
| **CORS Restrito**                    | Apenas origens whitelistadas podem acessar API               | Frontend deve estar em domínio conhecido; localhost permitido apenas em dev                                         |
| **Input Validation Rigorosa**        | Todos os DTOs usam `class-validator` com regras explícitas   | Previne SQL injection, XSS, buffer overflow                                                                         |
| **Logs Sem Dados Sensíveis (LGPD)**  | Logs estruturados não podem expor senhas, tokens ou CPF      | Sistema de logging deve sanitizar dados antes de persistir; implementar mascaramento automático de campos sensíveis |

---

## Restrições de Qualidade

| Restrição                    | Meta                                                 | Validação                                         |
| ---------------------------- | ---------------------------------------------------- | ------------------------------------------------- |
| **Cobertura de Testes**      | Mínimo 80% em camadas críticas (Application, Domain) | CI/CD falha se cobertura < 80%                    |
| **Performance de API**       | Tempo de resposta < 500ms para 95% das requisições   | Monitoramento via logs; otimização de queries N+1 |
| **Tempo de Build**           | < 3 minutos (CI/CD)                                  | Otimização de Dockerfile; cache de dependências   |
| **Tamanho de Imagem Docker** | < 500MB                                              | Uso de `node:18-alpine`; multi-stage build        |

---

## Decisões Derivadas das Restrições

As restrições acima **forçaram** as seguintes decisões arquiteturais (detalhadas na Seção 4 - Estratégia de Solução):

1. **Monólito Modular** ao invés de Microserviços → Equipe pequena + prazo curto + deploy gratuito
2. **JWT Stateless** ao invés de Sessions → Escalabilidade horizontal + limitações de memória no free tier
3. **Prisma ORM** ao invés de SQL raw → Segurança (SQL injection) + time-to-market reduzido
4. **EventEmitter Local** ao invés de Message Queue (RabbitMQ/Kafka) → Custo zero + simplicidade
5. **Docker Compose Unificado** para dev (com Nginx) ao invés de Kubernetes → Simplicidade + simulação de prod
6. **GitHub Actions** para CI/CD ao invés de Jenkins → Gratuito para repos públicos + zero setup

---

