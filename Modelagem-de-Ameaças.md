> Documento elaborado com base na arquitetura e nos controles existentes no repositório do QuaLeiDer em setembro de 2026. A análise utiliza o modelo STRIDE e deve ser revisada sempre que houver mudança relevante na autenticação, infraestrutura, integrações ou tratamento de dados.
>
> **Revisão em 29/09/2026:** atualizada a seção de Repúdio (4.6), a priorização (4.10), o plano de tratamento (4.11) e os riscos residuais (4.12) para refletir a entrega do módulo `activity-logs`, que passou a registrar login, criação/edição de animal e criação/edição de coleta diária.

## 1. Introdução

O QuaLeiDer é uma plataforma web destinada à gestão da produção leiteira. O sistema processa dados cadastrais de usuários e associações, informações sobre animais, registros de produção, convites, notificações e credenciais de acesso. Parte dessas informações possui caráter pessoal, operacional ou estratégico e, portanto, exige proteção contra acesso, alteração, divulgação ou indisponibilidade indevidos.

Esta modelagem tem como objetivos:

- identificar os ativos e componentes que precisam ser protegidos;
- registrar as fronteiras de confiança e os principais fluxos de dados;
- analisar ameaças segundo as categorias STRIDE;
- relacionar controles já implementados e melhorias recomendadas;
- apoiar decisões de arquitetura, desenvolvimento, testes e implantação.

Os ativos prioritários são:

- credenciais, senhas e tokens de autenticação;
- dados pessoais de produtores, funcionários e representantes de associações;
- dados produtivos, históricos de coletas e informações do rebanho;
- vínculos entre administradores, funcionários, produtores e associações;
- convites, notificações e tokens de recuperação de senha;
- banco de dados, imagens de container, segredos de implantação e logs;
- disponibilidade e integridade da aplicação.

As mitigações apresentadas nas tabelas são classificadas como **implementadas**, quando identificadas no código ou na infraestrutura versionada, e **recomendadas**, quando representam trabalho adicional.

## 2. Diagrama de Modelagem de Ameaças

```mermaid
flowchart LR
    subgraph Z1[Dispositivos e redes não confiáveis]
        U1[Produtor ou administrador]
        U2[Funcionário ou vaqueiro]
        U3[Gestor da associação]
        A1[Agente malicioso]
    end

    subgraph Z2[Fronteira pública da aplicação]
        RP[Proxy reverso / endpoint HTTPS]
        FE[Frontend Next.js]
        LS[(Token JWT no armazenamento do navegador)]
    end

    subgraph Z3[Serviços da aplicação]
        API[API NestJS]
        AUTH[Autenticação e autorização]
        MAIL[Serviço de e-mail]
        LOG[Logs e monitoramento]
    end

    subgraph Z4[Dados privados]
        DB[(PostgreSQL)]
        CACHE[(Cache da aplicação)]
    end

    subgraph Z5[Serviços externos]
        SMTP[Provedor SMTP]
        EXT[APIs de CEP / IBGE]
    end

    subgraph Z6[Cadeia de entrega]
        GH[GitHub e GitHub Actions]
        REG[GHCR]
        AZ[Ambiente de hospedagem]
    end

    U1 -->|HTTPS| RP
    U2 -->|HTTPS| RP
    U3 -->|HTTPS| RP
    A1 -.->|tentativas de ataque| RP
    RP --> FE
    FE <-->|leitura e gravação| LS
    FE -->|API REST + Bearer JWT| API
    FE -->|consultas públicas| EXT
    API --> AUTH
    AUTH --> DB
    API -->|consultas e transações| DB
    API --> CACHE
    API --> LOG
    API --> MAIL
    MAIL -->|TLS conforme configuração| SMTP
    GH -->|build, testes e scans| REG
    REG -->|imagem assinada e versionada| AZ
    AZ --> RP
```

### Fronteiras de confiança

1. **Navegador para endpoint público:** toda entrada proveniente do cliente deve ser considerada não confiável.
2. **Frontend para API:** a interface auxilia a navegação, mas a autorização efetiva deve ocorrer no backend.
3. **API para banco de dados e cache:** somente a aplicação deve possuir credenciais de acesso, com privilégios mínimos.
4. **API para serviços externos:** dados enviados a provedores de e-mail e APIs externas deixam o domínio direto da aplicação.
5. **Repositório para infraestrutura:** alterações em workflows, imagens e segredos podem afetar toda a cadeia de entrega.

## 3. Identificação dos componentes do sistema

| **Componente** | **Responsabilidade** | **Dados ou ativos envolvidos** | **Controles identificados** |
| --- | --- | --- | --- |
| **Frontend Next.js** | Interface responsiva, formulários, dashboards e consumo da API. | Dados exibidos ao usuário e token JWT armazenado no navegador. | Validação de formulários, guards de navegação e uso de cabeçalho Bearer. |
| **API NestJS** | Regras de negócio, autenticação, autorização e acesso aos dados. | Usuários, associações, animais, coletas, convites e notificações. | Guard JWT global, validação de DTOs, Helmet, CORS, rate limiting e filtros de exceção. |
| **Módulo de autenticação** | Login, emissão e validação de JWT e recuperação de senha. | Senhas, JWT e tokens de recuperação. | Bcrypt, expiração de JWT, limitação de tentativas e invalidação do token após o reset. |
| **Serviços de domínio** | Aplicação das regras de propriedade, vínculo e perfil. | Escopo do rebanho, papéis ADMIN e VAQUEIRO e vínculos com associações. | Verificação no backend, respostas 403 e testes de casos negativos. |
| **Prisma ORM** | Persistência e consultas ao banco de dados. | Todos os dados relacionais do sistema. | Consultas parametrizadas, constraints, índices e filtros de exceções. |
| **PostgreSQL** | Armazenamento persistente. | Dados pessoais, produtivos, históricos e credenciais protegidas por hash. | Autenticação por credencial e isolamento de rede conforme implantação. |
| **Cache da aplicação** | Armazenamento temporário para desempenho. | Resultados temporários de operações e consultas. | Acesso interno à aplicação; requer expiração e isolamento adequados. |
| **Serviço de e-mail/SMTP** | Recuperação de senha, convites e notificações. | Endereços de e-mail, códigos de recuperação e conteúdo de mensagens. | Configuração por variáveis de ambiente e fila de falhas para tratamento de erros. |
| **Logs e monitoramento** | Diagnóstico e acompanhamento operacional. | Eventos, erros e metadados de execução. | Sanitização de chaves como senha, token, autorização e CPF. |
| **Proxy e hospedagem** | Publicação do frontend e da API e encaminhamento de requisições. | Tráfego público e configuração de rotas. | Containers, healthchecks e configuração centralizada por ambiente. |
| **GitHub Actions e GHCR** | Build, testes, scans, versionamento e armazenamento de imagens. | Código-fonte, artefatos, imagens e segredos de CI/CD. | Permissões por job, Dependabot, CodeQL, Trivy e imagens executadas sem root. |
| **APIs externas** | Consulta de dados auxiliares, como CEP e municípios. | Parâmetros de pesquisa e respostas públicas. | Uso limitado pelo frontend; disponibilidade e privacidade dependem do fornecedor. |

## 4. Análise de Ameaças (STRIDE)

### 4.1. Metodologia de Avaliação

As ameaças foram identificadas a partir dos componentes, ativos, fluxos de dados, fronteiras de confiança, perfis de acesso e integrações externas do QuaLeiDer. A avaliação considera tanto ataques deliberados quanto falhas de configuração, erros operacionais e indisponibilidade de serviços dos quais a plataforma depende.

Cada ameaça é analisada segundo os seguintes elementos:

- **probabilidade:** possibilidade de a ameaça ocorrer nas condições atuais;
- **impacto:** consequência para confidencialidade, integridade, disponibilidade, privacidade ou continuidade do serviço;
- **nível de risco:** combinação qualitativa entre probabilidade e impacto;
- **controles existentes:** medidas já identificadas no código ou na infraestrutura versionada;
- **tratamento recomendado:** ação adicional necessária para reduzir o risco residual.

A classificação representa o cenário atual do projeto e deve ser reavaliada após mudanças nos controles, na arquitetura ou na exposição do sistema.

### 4.2. Critérios de Classificação de Risco

#### Probabilidade

| **Nível** | **Descrição** |
| --- | --- |
| **Baixa** | Exige condições incomuns, acesso privilegiado, conhecimento específico ou uma combinação pouco provável de falhas. |
| **Média** | Pode ocorrer por exploração conhecida, configuração inadequada, credencial comprometida ou abuso de uma função acessível. |
| **Alta** | Pode ser explorada remotamente, de forma automatizada ou com poucos requisitos e baixo grau de conhecimento do sistema. |

#### Impacto

| **Nível** | **Descrição** |
| --- | --- |
| **Baixo** | Efeito limitado, reversível e sem exposição relevante de dados ou interrupção significativa. |
| **Médio** | Interrupção parcial, alteração recuperável ou exposição limitada de informações. |
| **Alto** | Comprometimento de contas, dados pessoais, informações produtivas ou funções críticas. |
| **Crítico** | Comprometimento amplo de usuários ou dados, controle do sistema, fraude relevante ou indisponibilidade grave. |

### 4.3. Matriz de Risco

| **Probabilidade / Impacto** | **Baixo** | **Médio** | **Alto** | **Crítico** |
| --- | :---: | :---: | :---: | :---: |
| **Baixa** | Baixo | Baixo | Médio | Alto |
| **Média** | Baixo | Médio | Alto | Crítico |
| **Alta** | Médio | Alto | Crítico | Crítico |

Os riscos classificados como **Crítico** ou **Alto** devem ser tratados antes de uma release de produção ou possuir aceitação formal, justificativa, responsável e prazo de reavaliação. Riscos **Médios** devem integrar o backlog priorizado. Riscos **Baixos** devem ser monitorados e revistos quando o contexto mudar.

### 4.4. S – Spoofing (Falsificação de Identidade)

Ocorre quando um agente malicioso se passa por outro usuário ou sistema para obter acesso não autorizado.

| **Ameaça** | **Componente impactado** | **Mitigação** |
| --- | --- | --- |
| Uso de credenciais obtidas por phishing, vazamento ou senha fraca. | Login, usuários e associações. | **Implementado:** senhas armazenadas com bcrypt e limitação de tentativas. **Recomendado:** política de senhas fortes, MFA e alerta de login suspeito. |
| Roubo do JWT por script malicioso, extensão de navegador ou acesso ao dispositivo. | Frontend e autenticação. | **Implementado:** JWT assinado e com expiração. **Recomendado:** migrar o token do `localStorage` para cookie `HttpOnly`, `Secure` e `SameSite`, reduzir sua duração e avaliar rotação de sessão. |
| Falsificação de perfil ou identificador no corpo da requisição. | API e serviços de usuários. | **Implementado:** identidade e papel são obtidos do JWT; o cadastro público força o papel ADMIN e permissões são verificadas no backend. |
| Reutilização de código de recuperação de senha. | Recuperação de senha. | **Implementado:** token possui expiração e é removido após a troca. **Recomendado:** armazenar somente o hash do token, limitar tentativas por conta e invalidar sessões existentes após o reset. |
| Falsificação de um serviço externo ou endpoint de implantação. | SMTP, APIs externas e CI/CD. | **Implementado:** configuração centralizada de endpoints. **Recomendado:** exigir TLS, validar certificados e fixar ações e imagens por digest ou SHA imutável. |

---

### 4.5. T – Tampering (Manipulação de Dados)

Envolve a modificação não autorizada de dados em trânsito ou em repouso.

| **Ameaça** | **Componente impactado** | **Mitigação** |
| --- | --- | --- |
| Alteração de `userId`, `animalId` ou `associationId` para modificar dados de terceiros. | API, animais, coletas e usuários. | **Implementado:** validação de escopo do rebanho, vínculo entre administrador e funcionário e verificações de autorização nos serviços. Manter testes negativos para IDOR. |
| Funcionário tentar inativar um animal ou cadastrar outro funcionário. | API e controle de acesso. | **Implementado:** ações administrativas exigem papel ADMIN e retornam 403 para VAQUEIRO. |
| Manipulação dos valores de produção ou datas enviados pelo frontend. | Coletas diárias e relatórios. | **Implementado:** DTOs, `ValidationPipe`, transformação e whitelist de propriedades. **Recomendado:** validar limites de negócio, períodos futuros e consistência entre total e itens individuais. |
| Alteração de requisições em trânsito. | Navegador, proxy e API. | **Recomendado:** HTTPS obrigatório em todos os ambientes públicos, HSTS no ponto de terminação TLS e proibição de conteúdo misto. |
| Alteração direta de registros no banco de dados. | PostgreSQL. | **Implementado parcialmente:** constraints relacionais e unicidade. **Recomendado:** privilégios mínimos, backups protegidos, TLS interno e auditoria de alterações administrativas. |
| Comprometimento de dependência, workflow ou imagem de container. | Cadeia de entrega. | **Implementado:** Dependabot, CodeQL, Trivy, testes e scans de imagens. **Recomendado:** fixar todas as ações por SHA, verificar assinatura/proveniência e proteger branches e ambientes. |

---

### 4.6. R – Repudiation (Repúdio)

Refere-se à capacidade de um usuário negar uma ação quando o sistema não mantém evidências suficientes, comprometendo rastreabilidade e responsabilização.

| **Ameaça** | **Componente impactado** | **Mitigação** |
| --- | --- | --- |
| Usuário negar login, cadastro ou edição de animal. | Animais, autenticação e usuários. | **Implementado:** módulo `activity-logs` registra `LOGIN`, `ANIMAL_CREATED` e `ANIMAL_UPDATED` por usuário, consultável pelo ADMIN do mesmo rebanho (`GET /activity-logs`). **Recomendado:** ampliar para cadastro/inativação de usuários, convites e mudanças de vínculo/papel, hoje não cobertos. |
| Funcionário negar o registro ou alteração de uma coleta. | Coletas diárias. | **Implementado:** `activity-logs` registra `DAILY_COLLECTION_CREATED` e `DAILY_COLLECTION_UPDATED` com o id da coleta em metadata, além do vínculo direto ao usuário e timestamps já existentes. **Recomendado:** registrar identidade efetiva do ator quando a ação é feita por um ADMIN em nome de terceiro, e manter histórico das versões anteriores (hoje só o estado atual é auditável). |
| Associação negar envio de convite ou notificação. | Convites, notificações e e-mail. | **Implementado:** estados, datas e logs de eventos. **Recomendado:** registrar remetente, destinatários, correlação e resultado da entrega. |
| Administrador ou operador apagar evidências. | Logs e banco de dados, incluindo a tabela `ActivityLog`. | **Recomendado:** logs centralizados, acesso restrito, retenção definida e armazenamento resistente a alteração. A tabela `ActivityLog` não tem hoje nenhuma restrição de banco contra `UPDATE`/`DELETE` — a imutabilidade depende apenas de nenhum código da aplicação escrever nesse sentido. |
| Ação não poder ser relacionada a uma requisição específica. | API e observabilidade. | **Recomendado:** identificador de correlação por requisição, propagado aos logs sem registrar dados sensíveis. |

---

### 4.7. I – Information Disclosure (Divulgação de Informações)

Envolve o vazamento ou a exposição de informações sensíveis para partes não autorizadas.

| **Ameaça** | **Componente impactado** | **Mitigação** |
| --- | --- | --- |
| IDOR permitir consulta de usuário, animal, coleta ou relatório de outra propriedade. | Endpoints de consulta e relatórios. | **Implementado:** autenticação global e filtros por solicitante/escopo em serviços críticos. **Recomendado:** manter testes E2E de isolamento para todos os endpoints por ID. |
| XSS permitir leitura do JWT armazenado no navegador. | Frontend. | **Implementado parcialmente:** React escapa conteúdo por padrão e Helmet define CSP. **Recomendado:** cookie HttpOnly, remoção de `unsafe-eval` fora do Swagger e revisão de qualquer HTML dinâmico. |
| Logs exporem senha, token, CPF ou cabeçalho de autorização. | Logs e monitoramento. | **Implementado:** sanitização recursiva de chaves sensíveis. **Recomendado:** ampliar a lista para documentos, e-mails, CNPJ, segredos e variações de nomes de campo; testar redaction. |
| Endpoint de verificação de e-mail facilitar enumeração de contas. | Cadastro público. | **Implementado parcialmente:** rate limiting global. **Recomendado:** resposta menos informativa, proteção adicional contra automação e monitoramento de abuso. |
| Swagger público revelar toda a superfície da API. | Documentação da API. | **Implementado parcialmente:** pode ser desabilitado por variável. **Recomendado:** desabilitá-lo por padrão em produção ou protegê-lo por autenticação/rede. |
| Token de recuperação armazenado em texto simples no banco ou fila de falhas. | Banco de dados e e-mail. | **Implementado:** expiração. **Recomendado:** armazenar hash do token e evitar seu conteúdo em logs, DLQ e metadados persistidos. |
| Backup, volume ou segredo de ambiente ser acessado indevidamente. | PostgreSQL e infraestrutura. | **Recomendado:** criptografia, rotação de segredos, acesso mínimo, política de retenção e testes periódicos de restauração. |

---

### 4.8. D – Denial of Service (Negação de Serviço)

São ações que impedem o uso legítimo do sistema por sobrecarga, abuso de recursos ou exploração de falhas.

| **Ameaça** | **Componente impactado** | **Mitigação** |
| --- | --- | --- |
| Grande volume de tentativas de login ou recuperação de senha. | Autenticação, banco e SMTP. | **Implementado:** rate limiting global e limites mais restritivos nas rotas de autenticação. **Recomendado:** proteção no proxy, bloqueio progressivo e métricas de abuso. |
| Consultas amplas ou repetidas sobre históricos e relatórios. | API e PostgreSQL. | **Implementado parcialmente:** índices e cache. **Recomendado:** paginação obrigatória, limites máximos de período, timeout e análise de consultas lentas. |
| Envio massivo de convites ou notificações. | API, SMTP e fila de falhas. | **Implementado:** limites específicos em rotas sensíveis. **Recomendado:** cotas por associação, processamento assíncrono e circuit breaker para SMTP. |
| Requisições com payload excessivo ou objetos profundamente aninhados. | Proxy e API. | **Implementado parcialmente:** validação de DTOs. **Recomendado:** limite explícito de corpo no proxy e na API, além de timeout de conexão. |
| Indisponibilidade do PostgreSQL, SMTP ou APIs externas. | Plataforma completa ou funções específicas. | **Implementado parcialmente:** healthchecks e tratamento de falha de e-mail. **Recomendado:** retry limitado, circuit breaker, monitoramento, backup e estratégia documentada de recuperação. |
| Esgotamento de recursos do container. | Hospedagem. | **Recomendado:** limites de CPU/memória, escalabilidade, réplicas, alertas e proteção contra reinícios contínuos. |

---

### 4.9. E – Elevation of Privilege (Elevação de Privilégio)

Acontece quando um usuário obtém permissões superiores às atribuídas ao seu perfil.

| **Ameaça** | **Componente impactado** | **Mitigação** |
| --- | --- | --- |
| Usuário informar `role=ADMIN` durante um cadastro público. | Cadastro de usuários. | **Implementado:** o backend ignora o papel recebido e força ADMIN apenas para a criação pública do proprietário; a criação interna exige autenticação. Manter teste negativo específico. |
| Funcionário criar outro usuário ou alterar privilégios. | Usuários e autorização. | **Implementado:** cadastro interno exige ADMIN e os serviços validam o solicitante. **Recomendado:** impedir alteração de papel por DTOs comuns e centralizar política de autorização. |
| Funcionário inativar animal ou modificar rebanho alheio. | Animais. | **Implementado:** inativação exige ADMIN e a gestão exige pertencer ao mesmo escopo de rebanho. |
| Produtor acessar funções exclusivas da associação. | Relatórios, associados, convites e notificações. | **Implementado parcialmente:** JWT diferencia usuário e associação e os serviços validam vínculos. **Recomendado:** testes de matriz de acesso para todas as combinações de perfil e recurso. |
| Alteração do JWT no cliente para trocar `sub`, papel ou tipo. | Autenticação. | **Implementado:** assinatura JWT é validada no backend e a entidade é novamente consultada no banco. |
| Exploração de container executado como root. | Backend, frontend e infraestrutura. | **Implementado:** imagens configuradas para usuário não-root e scans de segurança no CI. **Recomendado:** filesystem somente leitura, remoção de capabilities e política de execução restritiva. |
| Workflow malicioso obter permissões de escrita ou segredos excessivos. | GitHub Actions, GHCR e ambiente de produção. | **Implementado parcialmente:** permissões declaradas por workflow/job. **Recomendado:** ambientes protegidos, aprovação para produção, OIDC, revisão obrigatória de workflows e segredos de curta duração. |

### 4.10. Priorização das Ameaças

A priorização abaixo considera o risco residual, ou seja, o risco que permanece após os controles já implementados. Ela não substitui testes técnicos, análise de vulnerabilidades ou avaliação de impacto sobre dados pessoais.

| **Prioridade** | **Ameaça** | **Categoria** | **Probabilidade** | **Impacto** | **Risco residual** | **Tratamento principal** |
| :---: | --- | --- | :---: | :---: | :---: | --- |
| **1** | Roubo de JWT armazenado no navegador por XSS ou comprometimento do dispositivo. | Spoofing / Information Disclosure | Média | Alto | **Alto** | Migrar a sessão para cookie HttpOnly e reforçar a política de conteúdo. |
| **2** | Exposição ou reutilização de token de recuperação armazenado em formato comparável diretamente. | Spoofing / Information Disclosure | Média | Alto | **Alto** | Armazenar somente o hash, restringir tentativas e invalidar sessões após o reset. |
| **3** | IDOR ou falha de escopo permitir acesso entre propriedades ou associações. | Tampering / Information Disclosure / Elevation of Privilege | Baixa | Crítico | **Alto** | Centralizar autorização e ampliar a matriz de testes E2E por perfil e recurso. |
| **4** | Usuário executar ação administrativa além de sua função. | Elevation of Privilege | Baixa | Alto | **Médio** | Restringir DTOs, manter validação no serviço e cobrir todas as combinações com testes negativos. |
| **5** | Ausência de trilha de auditoria suficiente para atribuir ações críticas. | Repudiation | Média | Médio | **Médio → Baixo/Médio** (login, coletas e animais já cobertos pelo `activity-logs`; cadastro/inativação de usuário, convites e mudanças de papel ainda não) | Ampliar `activity-logs` para os eventos administrativos restantes e avaliar imutabilidade a nível de banco. |
| **6** | Enumeração de contas e abuso de login ou recuperação de senha. | Spoofing / Information Disclosure / Denial of Service | Média | Médio | **Médio** | Adotar respostas uniformes, bloqueio progressivo, proteção no proxy e monitoramento. |
| **7** | Exposição desnecessária da superfície da API pelo Swagger em produção. | Information Disclosure | Média | Médio | **Médio** | Desabilitar por padrão ou exigir autenticação e restrição de rede. |
| **8** | Interceptação de tráfego por configuração inadequada de TLS. | Tampering / Information Disclosure | Baixa | Crítico | **Alto** | Tornar HTTPS e validação de certificados requisitos obrigatórios de implantação. |
| **9** | Comprometimento da cadeia de dependências, build ou publicação de imagens. | Tampering / Elevation of Privilege | Baixa | Crítico | **Alto** | Fixar referências imutáveis, proteger ambientes e verificar assinatura e proveniência. |
| **10** | Sobrecarga de consultas, relatórios, e-mails ou recursos dos containers. | Denial of Service | Média | Médio | **Médio** | Aplicar paginação, cotas, timeouts, limites de recursos e observabilidade. |

### 4.11. Plano de Tratamento

| **Ameaça ou risco** | **Ação planejada** | **Responsável sugerido** | **Prazo recomendado** | **Estado inicial** | **Evidência esperada** |
| --- | --- | --- | --- | --- | --- |
| JWT acessível ao JavaScript | Definir arquitetura de sessão e migrar para cookie `HttpOnly`, `Secure` e `SameSite`, incluindo proteção contra CSRF. | Desenvolvimento backend e frontend | Próxima release de segurança | Planejado | Testes de autenticação, logout, expiração e CSRF aprovados. |
| Token de recuperação exposto | Armazenar hash do código, impedir persistência em logs/DLQ e invalidar sessões após troca da senha. | Desenvolvimento backend | Próxima release de segurança | Planejado | Testes unitários e E2E demonstrando uso único, expiração e ausência do token em texto simples. |
| IDOR entre escopos | Criar uma matriz automatizada cobrindo ADMIN, VAQUEIRO e associação sobre usuários, animais, coletas, convites, notificações e relatórios. | Desenvolvimento e QA | Antes da próxima release funcional | Em andamento | Casos E2E retornando 401/403 para todos os acessos indevidos. |
| Repúdio de operações | Ampliar a trilha de auditoria (`activity-logs`) para cadastros/inativações de usuário, convites, notificações e mudanças de vínculo ou papel — hoje cobre apenas login, criação/edição de animal e de coleta diária. | Desenvolvimento backend | Próxima release | Em andamento | Eventos consultáveis contendo ator, ação, recurso e data (já implementado para login/animais/coletas); falta correlação por requisição e os eventos administrativos restantes. |
| Enumeração e força bruta | Uniformizar respostas, avaliar limitação por conta e IP, bloqueio progressivo e alertas de abuso. | Backend e infraestrutura | Próxima release de segurança | Planejado | Testes de throttling e métricas de tentativas anormais. |
| Swagger público | Alterar a configuração para desabilitado por padrão em produção e documentar a exceção controlada. | Backend e infraestrutura | Próxima implantação | Planejado | Endpoint indisponível ou autenticado em produção. |
| TLS e segredos | Documentar baseline de HTTPS, TLS interno, rotação, armazenamento e acesso mínimo aos segredos. | Infraestrutura e segurança | Antes da próxima implantação pública | Planejado | Checklist de implantação e evidências de configuração. |
| Cadeia de entrega | Fixar ações por SHA, manter scans, proteger a `main` e exigir aprovação no ambiente de produção. | DevOps e mantenedores | Próximas duas releases | Em andamento | Regras de branch/environment e workflows revisados. |
| Abuso de recursos | Definir paginação, limites de payload, timeouts, cotas de e-mail e limites de CPU/memória. | Backend e infraestrutura | Backlog priorizado | Planejado | Testes de carga e alertas operacionais documentados. |

Os responsáveis e prazos devem ser confirmados pela equipe e convertidos em issues rastreáveis. Uma ação só deve ser marcada como concluída quando existir evidência técnica ou operacional verificável.

### 4.12. Riscos Residuais e Riscos Aceitos

Mesmo após a aplicação dos controles, pode permanecer algum risco residual. Isso ocorre, por exemplo, quando a mitigação reduz a probabilidade, mas não elimina completamente o impacto de uma credencial comprometida, falha de terceiro ou indisponibilidade da infraestrutura.

Um risco somente pode ser considerado aceito quando possuir:

- descrição da ameaça e dos ativos afetados;
- justificativa técnica e de negócio;
- controles compensatórios existentes;
- nível de risco residual;
- responsável pela aceitação;
- prazo ou data para nova avaliação;
- issue, decisão ou evidência vinculada.

| **Risco residual conhecido** | **Situação atual** | **Decisão necessária** |
| --- | --- | --- |
| JWT armazenado no `localStorage`. | Conhecido e ainda não formalmente aceito. | Tratar por migração de sessão ou registrar aceitação temporária com prazo. |
| Ausência de MFA. | Conhecido e ainda não formalmente aceito. | Avaliar obrigatoriedade conforme exposição e criticidade das contas. |
| Swagger habilitado por padrão. | Mitigável por configuração, mas sujeito a erro operacional. | Alterar o padrão de produção ou aceitar formalmente a exposição. |
| Dependência de serviços externos de SMTP, CEP e IBGE. | Parcialmente mitigado por tratamento de falhas. | Definir tolerância de indisponibilidade e comportamento degradado. |
| Ausência de auditoria imutável. | Trilha própria implementada (`activity-logs`) para login, criação/edição de animal e de coleta diária; sem garantia de imutabilidade a nível de banco e sem cobertura de cadastro/inativação de usuário, convites e mudanças de papel. | Ampliar o escopo dos eventos cobertos e decidir se vale a pena impor imutabilidade a nível de banco (trigger/permissão) ou aceitar o risco residual restante com prazo definido. |

No estado atual deste documento, nenhum desses riscos é considerado formalmente aceito. A ausência de registro de aceitação significa que o item permanece no backlog de tratamento.

### 4.13. Monitoramento e Revisão

A equipe deve acompanhar continuamente:

- tentativas de login e recuperação de senha acima do comportamento esperado;
- respostas 401, 403, 429 e erros 5xx;
- alterações administrativas e operações sobre recursos de terceiros;
- falhas de envio de e-mail e crescimento da fila de mensagens não entregues;
- desempenho de consultas, uso de CPU, memória, disco e conexões do banco;
- alertas do Dependabot, CodeQL, Trivy e demais ferramentas de segurança;
- mudanças em permissões de workflows, ambientes, segredos e imagens;
- disponibilidade do frontend, API, banco e serviços externos críticos.

A modelagem de ameaças deve ser revisada:

- antes de cada release relevante;
- após incidentes ou vulnerabilidades confirmadas;
- quando forem criados novos perfis ou permissões;
- após integrações com serviços externos ou equipamentos;
- quando houver mudança na autenticação, armazenamento de sessão ou recuperação de senha;
- quando a arquitetura de implantação ou as fronteiras de rede forem alteradas;
- pelo menos uma vez por semestre.

Cada revisão deve atualizar a matriz de risco, o plano de tratamento, as evidências e as decisões de aceitação. A data da revisão e os participantes devem ser registrados no histórico do documento.

## 5. Conclusão

O QuaLeiDer possui uma base relevante de segurança: autenticação JWT aplicada globalmente, senhas protegidas por bcrypt, validação dos dados de entrada, limitação de requisições, cabeçalhos de segurança, filtragem de origens, regras de autorização no backend, sanitização de logs e verificações automatizadas na cadeia de entrega.

Os riscos residuais de maior prioridade são o armazenamento do JWT no `localStorage`, a ausência de autenticação multifator, a inexistência de uma trilha de auditoria imutável, o armazenamento de tokens de recuperação em formato comparável diretamente, a exposição padrão do Swagger e a dependência da configuração de infraestrutura para garantir HTTPS, isolamento e proteção de segredos.

Recomenda-se priorizar as seguintes ações:

1. migrar a sessão para cookie seguro e HttpOnly, com estratégia adequada de proteção contra CSRF;
2. ampliar a trilha de auditoria (`activity-logs`, já implementada para login/animais/coletas) para as demais operações administrativas;
3. armazenar somente hashes dos tokens de recuperação e fortalecer o ciclo de sessão após a troca de senha;
4. desabilitar ou proteger o Swagger em produção;
5. ampliar os testes automatizados de autorização e isolamento entre propriedades e associações;
6. formalizar requisitos de TLS, backups, rotação de segredos, retenção de logs e resposta a incidentes;
7. revisar esta modelagem antes de cada release relevante e após qualquer incidente de segurança.

A modelagem de ameaças não encerra o trabalho de segurança. Ela deve permanecer vinculada ao backlog, aos testes e às decisões de arquitetura, sendo atualizada conforme o QuaLeiDer incorporar novos perfis, integrações, funcionalidades ou formas de implantação.
