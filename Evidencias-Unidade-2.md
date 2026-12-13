# ✅ Evidências da Unidade 2 — QuaLact

Onde encontrar a prova de cada item do marco de entrega da Unidade 2 (09/12/2026).

## Engenharia de Software

| Item | Evidência |
| --- | --- |
| Estratégia de testes | [Plano de Testes](Plano-de-Testes): tipos de teste, testes obrigatórios por PR, metas de 90%, como executar e como ler os resultados |
| Manual de uso | [Manual de Uso](Manual-de-Uso): perfis, fluxos e problemas comuns |
| Story → issue → PR → testes → pipeline → demo | [User Stories](User-Stories) com o status em produção; cada tarefa vira uma [issue](https://github.com/jardimdesoftware/qualeider/issues); o template de PR pede `Closes #N` e o workflow **Rastreabilidade** confere; os checks do PR rodam os testes; o merge gera a release e o deploy em https://alexandrejota.me |
| GitHub Code Quality | aba *Code Quality* do repositório (Maintainability e Reliability); o workflow `github-code-quality` roda em todo merge |
| Tags, releases e CHANGELOG | [Releases](https://github.com/jardimdesoftware/qualeider/releases) (uma por versão, com as duas imagens) e [CHANGELOG.md](https://github.com/jardimdesoftware/qualeider/blob/main/CHANGELOG.md) com uma seção por versão |
| Backlog | [GitHub Projects](https://github.com/orgs/jardimdesoftware/projects/1) |

## Segurança

| Item | Evidência |
| --- | --- |
| Cobertura de testes | badges do README: backend 99,5% das linhas e 94,2% dos branches; frontend 98,8% e 91,8%; gates de 90% no Jest |
| Integração real na CI | job **E2E Tests** do Backend CI/CD com PostgreSQL 15 de verdade |
| 0 vulnerabilidades altas e críticas | gate **Zero high/critical production vulnerabilities** verde, badge de vulnerabilidades do README e aba *Security* sem alertas abertos |
| SSL, domínio e proxy reverso | https://alexandrejota.me com certificado Let's Encrypt, HSTS e redirecionamento de HTTP para HTTPS |
| Guia de Segurança e Privacidade | [Guia de Segurança e Privacidade](Guia-de-Seguranca-e-Privacidade), com LGPD |

## Infraestrutura

| Item | Evidência |
| --- | --- |
| VM IaaS em nuvem pública | [Infraestrutura e Implantação](Infraestrutura-e-Implantacao): VM da Oracle Cloud |
| Aplicação em containers na VM | workflow `deploy-oci.yml` (deploy com verificação de saúde e rollback) |
| Plataforma de gerenciamento | Portainer (`docker-compose.management.yml`), acessado por túnel SSH |
| Observabilidade | Prometheus, Loki, Tempo e Grafana com o painel **QuaLact — API**: ver [Observabilidade](Observabilidade-e-Tratamento-de-Erros) |
| Teste de carga com k6 | `k6/` e o relatório `evidencias/RELATORIO-K6-CAPACIDADE-2026-11-11.md`, com análise do gargalo e sugestões |
| Software no ar | https://alexandrejota.me |
