# 🔐 Guia de Segurança e Privacidade — QuaLact

Este guia resume como o QuaLact protege os dados e cumpre a **LGPD (Lei nº 13.709/2018)**. A versão versionada junto do código fica em [`docs/SECURITY_AND_PRIVACY.md`](https://github.com/jardimdesoftware/qualeider/blob/main/docs/SECURITY_AND_PRIVACY.md); a política de divulgação de vulnerabilidades está no [`SECURITY.md`](https://github.com/jardimdesoftware/qualeider/blob/main/SECURITY.md). As decisões técnicas estão em [Arquitetura de Segurança](Arquitetura-de-Seguranca) e as ameaças em [Modelagem de Ameaças](Modelagem-de-Ameaças).

## 1. Quais dados o sistema trata

| Dado | Exemplo | Finalidade | Base legal (LGPD, art. 7º) |
| --- | --- | --- | --- |
| Identificação da conta | nome, e-mail institucional `@ifpe.edu.br` | login e controle de acesso | execução das atividades da instituição |
| Credencial do administrador | senha (só o hash bcrypt) | login por e-mail e senha | execução das atividades da instituição |
| Atividade | logins, coletas e animais criados ou editados | auditoria do rebanho | legítimo interesse / segurança |
| Dados do rebanho | animais, coletas, litros, destinos do leite | gestão da produção leiteira | execução das atividades da instituição |

O sistema **não** guarda CPF, endereço, dados de saúde nem dados de menores. Nada é usado para outra finalidade.

## 2. Princípios aplicados

- **Necessidade:** só os campos acima; o cadastro público e os dados de associação foram removidos.
- **Menor privilégio:** dois perfis. O **Administrador** gerencia tudo; o **Vaqueiro** só registra coletas e consulta animais. Toda regra é validada no servidor, não só na tela.
- **Acesso controlado:** o login com Google só funciona para e-mails `@ifpe.edu.br` liberados pelo administrador.
- **Transparência:** o titular pode pedir acesso, correção ou exclusão dos seus dados ao administrador do sistema.

## 3. Controles técnicos

| Área | Controle |
| --- | --- |
| Transporte | HTTPS obrigatório (TLS Let's Encrypt), HSTS de 2 anos e redirecionamento de HTTP para HTTPS |
| Rede | banco e containers sem portas públicas; Portainer e Grafana só em `127.0.0.1`, acessados por túnel SSH |
| Autenticação | JWT com expiração de 1 hora, Google OIDC com `email_verified` e domínio conferidos, `state` do OAuth assinado com HMAC |
| Senhas | hash bcrypt; recuperação por código de 6 dígitos gerado com CSPRNG, válido por tempo limitado |
| Entrada | validação de DTOs com `whitelist` no backend e schemas no frontend |
| Abuso | rate limit no nginx e na API; mensagem genérica quando há excesso de tentativas |
| Navegador | CSP com nonce, `X-Frame-Options`, COOP/COEP/CORP |
| Segredos | só em variáveis de ambiente e GitHub Secrets; Gitleaks no histórico completo a cada PR |
| Logs e métricas | sem e-mail, nome, token ou dados de produção |

## 4. Esteira de segurança (DevSecOps)

Todo PR passa por testes com cobertura mínima de 90%, CodeQL, Semgrep, Gitleaks, `npm audit` de produção e Trivy nas imagens. Vulnerabilidade **HIGH ou CRITICAL bloqueia** a entrega até ser corrigida ou ter uma exceção documentada com motivo e prazo. Depois de cada deploy, o OWASP ZAP faz um scan em produção. O Dependabot verifica npm, Docker e Actions toda semana.

## 5. Direitos do titular (LGPD, art. 18)

1. O titular pede ao administrador (canal institucional do IFPE) acesso, correção, exclusão ou informação sobre os seus dados.
2. O administrador confirma a identidade pelo e-mail institucional.
3. Correção: feita pelo administrador na tela de Funcionários. Exclusão: a conta é inativada na hora (perde o acesso); a remoção definitiva é decidida pelo controlador, considerando a obrigação de manter o histórico da produção do IFPE.
4. O pedido e a resposta ficam registrados.

## 6. Incidentes de segurança

1. Conter o acesso e preservar evidências, sem copiar dados pessoais além do necessário.
2. Trocar as credenciais possivelmente expostas e identificar os titulares e sistemas afetados.
3. Registrar linha do tempo, impacto, causa e correção.
4. O controlador (IFPE) avalia a comunicação aos titulares e à **ANPD**, conforme o risco (LGPD, art. 48).
5. Fazer o pós-incidente e garantir que a correção entrou nos gates automáticos.

## 7. Rotina

- Acessos e contas ativas: revisão trimestral.
- Alertas de segurança: revisão semanal (Dependabot, CodeQL, ZAP).
- Retenção e backups: revisão semestral.
