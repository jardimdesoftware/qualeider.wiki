# ✅ Evidências da Unidade 2 — QuaLact

Onde encontrar a prova de cada item do marco de entrega da Unidade 2 (09/12/2026).

## Engenharia de Software

| Item | Evidência |
| --- | --- |
| Estratégia de testes | [Plano de Testes](Plano-de-Testes): tipos de teste, testes obrigatórios por PR, metas de 90%, como executar e como ler os resultados |
| Manual de uso | [Manual de Uso](Manual-de-Uso): perfis, fluxos e problemas comuns |
| Protótipo | [docs/prototipo](https://github.com/jardimdesoftware/qualeider/tree/main/docs/prototipo/README.md): 6 telas em desktop e mobile, com o fluxo de navegação e as user stories de cada tela |
| Story → issue → PR → testes → pipeline → demo | [User Stories](User-Stories) com o status em produção e uma issue por história (#479 a #494); cada tarefa vira uma [issue](https://github.com/jardimdesoftware/qualeider/issues); o template de PR pede `Closes #N` e o workflow **Rastreabilidade** confere; os checks do PR rodam os testes; o merge gera a release e o deploy em https://alexandrejota.me |
| GitHub Code Quality | **Maintainability Excellent e Reliability Excellent, 0 findings** ([print de 14/12/2026](https://github.com/jardimdesoftware/qualeider/blob/main/evidencias/code-quality-2026-12-14.jpg)); o workflow `github-code-quality` roda em todo merge |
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
| Plataforma de gerenciamento | Portainer (`docker-compose.management.yml`) ligado em produção pelo workflow **Observabilidade e Portainer em produção** ([print](https://github.com/jardimdesoftware/qualeider/blob/main/evidencias/observabilidade/04-portainer-ambientes.png)) |
| Observabilidade | Prometheus, Loki, Tempo e Grafana ligados em produção, com o painel **QuaLact — API** ([print](https://github.com/jardimdesoftware/qualeider/blob/main/evidencias/observabilidade/01-grafana-dashboard-qualact-api.png)), datasources OK e targets UP: ver [Observabilidade](Observabilidade-e-Tratamento-de-Erros) |
| Teste de carga com k6 | `k6/`, o [relatório de 11/11/2026](https://github.com/jardimdesoftware/qualeider/blob/main/evidencias/RELATORIO-K6-CAPACIDADE-2026-11-11.md) com análise do gargalo e sugestões, e o [relatório de 14/12/2026](https://github.com/jardimdesoftware/qualeider/blob/main/evidencias/RELATORIO-K6-2026-12-14.md) depois do gzip e do cache no nginx |
| Infraestrutura como código | [`infra/terraform`](https://github.com/jardimdesoftware/qualeider/tree/main/infra/terraform): VCN, sub-rede, regras de firewall, VM Ampere A1 e IP público reservado na OCI, validado pelo workflow **Terraform** |
| Software no ar | https://alexandrejota.me |
