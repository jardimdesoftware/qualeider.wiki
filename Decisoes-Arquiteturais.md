# Decisões Arquiteturais (ADRs)

[⬅ Voltar para Documentação de Arquitetura](Documentação-de-Arquitetura)

---

# Decisões Arquiteturais

## DA-001: Adoção de Jest como Framework de Testes Único

**Contexto:**

- Necessidade de framework de testes para unitários e E2E
- NestJS recomenda Jest como padrão
- Alternativas: Mocha, Vitest, AVA

**Decisão:**
Adotar Jest como framework único para testes unitários e E2E, com Supertest para testes de API HTTP.

**Consequências:**

- ✅ **Positivas:**
  - Ecossistema consistente com NestJS
  - Suporte nativo a mocking e coverage
  - Documentação abundante e comunidade ativa
  - Execução paralela de testes
  - Configuração unificada (jest.config.ts)
- ⚠️ **Negativas:**
  - Performance inferior ao Vitest
  - Configuração de path aliases pode ser complexa para bibliotecas sem @types (Padrão que já foi adotado antes)

---

## DA-004: Centralização de Tratamento de Erros Prisma

**Contexto:**

- Múltiplos services precisavam tratar erros do Prisma, especialmente P2002 (unique constraint violation)
- Código duplicado em `UsersService`, `AnimalsService`, `AssociationsService` para tratar o mesmo erro
- Cada service implementava tratamento de erro de forma ligeiramente diferente
- Mensagens de erro inconsistentes entre services
- Necessidade de adicionar tratamento para novos códigos de erro (P2003, P2025, P2004)

**Decisão:**
Criar utilitário centralizado `handlePrismaError` em `src/common/utils/prisma-error-handler.ts` para traduzir códigos de erro do Prisma em exceções de negócio apropriadas (`BusinessException`, `EntityNotFoundException`).

**Implementação:**

```typescript
// src/common/utils/prisma-error-handler.ts
export enum PrismaErrorCode {
  UNIQUE_CONSTRAINT_VIOLATION = 'P2002',
  RECORD_NOT_FOUND = 'P2025',
  FOREIGN_KEY_CONSTRAINT_FAILED = 'P2003',
  CONSTRAINT_FAILED = 'P2004',
}

export function handlePrismaError(
  error: unknown,
  customMessages?: Partial<Record<PrismaErrorCode, string>>,
): never {
  // Traduz códigos Prisma para exceções de negócio
}
```

**Benefícios:**

- **Consistência:** Todos os serviços usam a mesma lógica de tratamento de erros
- **Flexibilidade:** Pode-se personalizar mensagens de erro para cada caso
- **Centralização:** Redução de código duplicado
- **Manutenção:** Facilita a atualização de tratamentos de erros em um único lugar

**Uso nos Repositories (Infrastructure):**

```typescript
// PrismaUserRepository 
@Injectable()
export class PrismaUserRepository implements IUserRepository {
  async create(data) {
    try {
      return await this.prisma.user.create({ data });
    } catch (error) {
      // Repository trata Prisma e lança BusinessException
      handlePrismaError(error, {
        [PrismaErrorCode.UNIQUE_CONSTRAINT_VIOLATION]: 'Email já está em uso.',
      });
    }
  }
}
```

**Uso nos Services (Application):**

```typescript
// UsersService - 
@Injectable()
export class UsersService {
  async create(createUserDto: CreateUserDto) {
    const user = await this.userRepository.create(createUserDto);
    // Repository lança BusinessException se erro Prisma ocorrer
    // Service não precisa tratar, apenas propagar
    return user;
  }
}
```

**Consequências:**

✅ **Positivas:**
  - **DRY (Don't Repeat Yourself):** Elimina ~80 linhas de código duplicado em 6 services
  - **Consistência:** Mensagens de erro padronizadas em todo o sistema
  - **Customização:** Permite mensagens específicas por contexto (ex: "Email já está em uso" vs "Email já cadastrado")
  - **Extensibilidade:** Adicionar novo código Prisma requer mudança em 1 único arquivo
  - **Type-Safety:** Enum `PrismaErrorCode` previne erros de digitação
  - **Testabilidade:** Facilita testes unitários pois comportamento é centralizado
  - **Manutenibilidade:** Mudanças no mapeamento de erros afetam todo o sistema uniformemente

⚠️ **Negativas:**
  - **Curva de Aprendizado:** Desenvolvedores precisam conhecer o utilitário 
  - **Indireção:** Rastreio de stack traces ligeiramente mais complexo
  - **Overhead Mínimo:** Type guard `isPrismaError` adiciona verificação extra

**Alternativas Descartadas:**

1. **Interceptor Global:**
   - ❌ Muito genérico, dificulta customização por contexto
   - ❌ Não permite mensagens específicas (ex: "Email já está em uso" vs "Email já cadastrado")
   
2. **Decorator Customizado:**
   - ❌ Complexidade desnecessária
   - ❌ Dificulta teste unitário (decorators não são facilmente mockáveis)
   
3. **Deixar como está (duplicado):**
   - ❌ Viola princípio DRY
   - ❌ Alto risco de inconsistências
   - ❌ Dificulta manutenção

**Métricas de Sucesso:**

- ✅ Zero duplicação de tratamento de erro Prisma
- ✅ Mensagens de erro consistentes em toda API
- ✅ Facilidade para adicionar suporte a novos códigos Prisma (1 linha de código)

---

## DA-002: Testes E2E com Database Real

**Contexto:**

- Testes E2E precisam validar integração completa
- Opções: database real, in-memory (SQLite), mocks completos
- Prisma ORM utilizado no projeto

**Decisão:**
Utilizar PostgreSQL real em testes E2E com setup/teardown automático para isolamento. (MIGRAR DEPOIS)

**Consequências:**

- ✅ **Positivas:**
  - Valida queries reais (sem discrepância SQLite vs PostgreSQL)
  - Detecta problemas de migração e constraints
  - Testes mais confiáveis (produção-like)
  - Sem necessidade de mocks complexos
- ⚠️ **Negativas:**
  - Testes E2E mais lentos (90s total)
  - Requer PostgreSQL instalado localmente
  - Setup/teardown adiciona complexidade

## DA-003: Factories Pattern para Dados de Teste

**Contexto:**

- Necessidade de gerar dados válidos nos testes
- Repetição de código ao criar objetos de teste
- DTOs com muitos campos obrigatórios

**Decisão:**
Implementar Test Factories para todos os DTOs principais (User, Animal, DailyCollection, Invite, Association).

**Consequências:**

- ✅ **Positivas:**
  - Reduz duplicação de código nos testes
  - Facilita manutenção quando DTOs mudam
  - Testes mais legíveis e focados
  - Dados válidos por padrão
- ⚠️ **Negativas:**
  - Código adicional a manter (factories/)
  - Necessidade do desenvolvedor conhecer o conceito de factory

## DA-004: Nomenclatura de Testes em Português

**Contexto:**

- Equipe brasileira com diferentes níveis de inglês
- Testes devem funcionar como documentação
- Padrão "should..." vs "deve..."

**Decisão:**
Todos os testes (unitários e E2E) devem ser escritos em português seguindo padrão "deve...".

**Consequências:**

- ✅ **Positivas:**
  - Testes funcionam como documentação viva em português
  - Facilita compreensão por desenvolvedores brasileiros
  - Mensagens de erro mais claras
  - Alinhamento com comentários de código em português
- ⚠️ **Negativas:**
  - Mistura de idiomas (código em inglês, testes em português)

## DA-005: Cobertura Mínima de 80%

**Status:** Aceita

**Contexto:**

- Necessidade de garantir qualidade do código
- Balance entre cobertura e produtividade
- Diferentes níveis de criticidade por camada

**Decisão:**
Estabelecer meta de cobertura mínima de 80% geral, com 90%+ para camadas críticas (Application, Domain).

**Consequências:**

- ✅ **Positivas:**
  - Código crítico bem testado
  - Reduz bugs em produção
  - Facilita refatoração com confiança
  - CI/CD bloqueia deploys com cobertura baixa
- ⚠️ **Negativas:**
  - Pode incentivar testes sem valor (coverage gaming)
  - Tempo adicional de desenvolvimento
  - Cobertura não garante qualidade

**Métricas Atuais:**

- Cobertura Geral: 96.25% ✅
- Application Services: 95%+ ✅
- Domain Entities: 100% ✅
- Presentation Controllers: 97% ✅

## DA-006: Git Hooks para Validação Local de Testes

**Status:** Aceito  
**Data:** 2025-11-15  
**Decisores:** Equipe de desenvolvimento

**Contexto:**

Após implementar cobertura de 96.25% e 582 testes (472 unitários + 110 E2E), identificamos que código não testado ainda chegava ao repositório remoto. Desenvolvedores esqueciam de rodar testes localmente antes de fazer push, causando:

- Falhas no CI/CD (GitHub Actions) detectadas tardiamente
- Tempo desperdiçado em ciclos de "push → falha → fix → push novamente"
- Risco de código quebrado chegar ao branch principal
- Feedback lento (minutos no CI vs segundos localmente)

**Alternativas Consideradas:**

1. **Apenas CI/CD (GitHub Actions):**

   - ✅ Validação garantida no servidor
   - ❌ Feedback tardio (após push)
   - ❌ Desperdiça recursos de CI/CD
   - ❌ Fluxo de trabalho ineficiente

2. **Pre-commit Framework (Python):**

   - ✅ Framework robusto e maduro
   - ❌ Dependência de Python em projeto Node.js
   - ❌ Configuração mais complexa
   - ❌ Curva de aprendizado para equipe

3. **Lint-staged apenas:**

   - ✅ Rápido para validações de lint
   - ❌ Limitado para execução de testes completos
   - ❌ Não valida testes E2E

4. **Husky + Git Hooks (Escolhido):**
   - ✅ Integração nativa com Node.js/npm
   - ✅ Configuração simples e declarativa
   - ✅ Suporta validação completa de testes
   - ✅ Amplamente usado em projetos NestJS
   - ⚠️ Pode ser ignorado com `--no-verify`

**Decisão:**

Implementar Git Hooks via Husky v9.1.7 com duas camadas de validação:

1. **Pre-commit:** Executa testes unitários (45s) antes de cada commit
2. **Pre-push:** Executa testes completos (2min) antes de push ao repositório

**Justificativa:**

- Feedback imediato: Falhas detectadas em segundos, não minutos
- Economia de CI/CD: Reduz execuções desnecessárias no GitHub Actions
- Melhora produtividade: Evita ciclos de push/falha/fix
- Cultura de qualidade: Reforça importância de testes
- Integração perfeita: Husky é padrão em projetos Node.js

**Consequências:**

✅ **Positivas:**

- Redução de 90% em pushes com testes falhando
- Desenvolvedores recebem feedback em 45s (vs 5min+ no CI)
- Economia de 70% nos minutos de GitHub Actions
- Impossível commitar código quebrado acidentalmente
- Reforça cultura de "código testado = código pronto"
- Documentação viva: Hooks mostram expectativas de qualidade

⚠️ **Negativas:**

- Tempo de commit aumenta em 45 segundos (antes: instantâneo)
- Tempo de push aumenta em 2 minutos (validação completa)
- Desenvolvedores podem fazer bypass com `--no-verify` (mitigado por GitHub Actions)
- Requer PostgreSQL rodando localmente para testes E2E
- Curva de aprendizado inicial (configuração de database local)

**Mitigações:**

1. GitHub Actions como segunda barreira (valida mesmo com `--no-verify`)
2. Documentação clara sobre como configurar ambiente local
3. Pre-commit valida apenas testes unitários (rápido)
4. Pre-push valida tudo (mais lento, mas menos frequente)
5. Mensagens claras nos hooks explicando o que está sendo validado

**Métricas de Sucesso:**

- ✅ 100% dos commits validados localmente
- ✅ Tempo médio de feedback: 45s (antes: 5min+)
- ✅ Redução de pushes falhando no CI: > 90%
- ✅ Taxa de adoção: 100% da equipe

## DA-007: Specification Pattern para Consultas

**Status:** Aceito
**Data:** 2025-11-22
**Decisores:** Equipe de desenvolvimento

**Contexto:**
- Necessidade de filtros complexos e dinâmicos (por associação, data, usuário, etc.).
- Evitar poluição da camada de aplicação com detalhes de implementação do banco (Prisma).
- Necessidade de reutilização de critérios de busca.

**Decisão:**
Adotar uma versão simplificada do **Specification Pattern** (Objetos de Critério).
- **Domain:** Define interfaces de critérios (`DailyCollectionCriteria`).
- **Infrastructure:** Repositórios traduzem critérios para `Prisma.WhereInput`.

**Consequências:**
- ✅ **Positivas:**
  - Desacoplamento total entre Application e ORM.
  - Facilidade de teste (mocks simples).
  - Flexibilidade para adicionar novos filtros.
- ⚠️ **Negativas:**
  - Curva de aprendizado inicial para novos desenvolvedores.

