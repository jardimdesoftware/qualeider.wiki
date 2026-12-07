# 📘 Manual de Uso do Sistema — QuaLact

Este manual explica, passo a passo, como usar o **QuaLact** no dia a dia do curral do IFPE: entrar no sistema, cadastrar o rebanho, registrar a coleta de leite e acompanhar a produção.

- **Endereço:** <https://alexandrejota.me>
- **Funciona em:** computador e celular (navegador atualizado: Chrome, Edge, Firefox ou Safari).

---

## 1. Perfis de acesso

O sistema tem dois perfis. Cada pessoa só vê o que o seu perfil permite.

| Perfil | Quem é | O que pode fazer |
|---|---|---|
| **Administrador** | Responsável pelo rebanho (professor ou coordenação) | Tudo: animais, coletas, raças, tipos de animal, destinos, funcionários e relatórios |
| **Vaqueiro** | Quem faz a ordenha | Ver o início, registrar a coleta do dia e consultar os animais |

| Menu | Administrador | Vaqueiro |
|---|:---:|:---:|
| Início | ✅ | ✅ |
| Dados diários (registrar coleta) | ✅ | ✅ |
| Meus Animais | ✅ | ✅ |
| Coletas registradas | ✅ | — |
| Raças | ✅ | — |
| Tipos de Animal | ✅ | — |
| Destinos | ✅ | — |
| Funcionários | ✅ | — |
| Relatórios | ✅ | — |

---

## 2. Entrar no sistema

### 2.1 Administrador (e-mail e senha)
1. Abra <https://alexandrejota.me>.
2. Preencha **E-mail** e **Senha**.
3. Clique em **Entrar**.

### 2.2 Vaqueiro (conta Google do IFPE)
1. Peça ao administrador para **liberar o seu e-mail** `@ifpe.edu.br` (ver [seção 8](#8-funcionários-só-administrador)).
2. Na tela de login, clique em **Entrar com Google (email @ifpe.edu.br)**.
3. Escolha a sua conta do IFPE.

> Se o e-mail não estiver liberado, o acesso é recusado. Fale com o administrador.

### 2.3 Esqueci minha senha
1. Na tela de login, clique em **Esqueci minha senha**.
2. Digite o seu e-mail e clique em **Enviar código**.
3. Abra o e-mail recebido, copie o código de 6 dígitos e informe-o junto com a nova senha.

A senha precisa ter **no mínimo 8 caracteres**, com **letra maiúscula, letra minúscula, número e caractere especial** (ex.: `@`, `!`, `%`).

### 2.4 Sair
Clique em **Sair**, no fim do menu lateral. Em computador compartilhado, sempre saia ao terminar.

---

## 3. Início (painel)

Logo depois do login aparece o painel com:
- **Leite coletado** no período;
- **Evolução dos últimos 7 dias** (gráfico);
- **Produção por animal** no mês e a **maior produção do mês**.

No canto superior direito aparece a data de hoje. A versão do sistema fica no rodapé do menu lateral.

---

## 4. Animais (Meus Animais)

### 4.1 Cadastrar um animal
1. Menu **Meus Animais** → botão **Novo Animal**.
2. Preencha:
   - **Número de identificação (brinco)** — ex.: `15`. Não pode repetir no rebanho.
   - **Nome do animal** (opcional) — ex.: `Tanajura`.
   - **Tipo de animal** e **Raça** — obrigatórios (ver [seção 7](#7-raças-tipos-de-animal-e-destinos-só-administrador)).
   - **Idade (anos)** — obrigatória.
   - **Estágio de lactação**, **data do último parto** e **pai/reprodutor** — opcionais.
   - **Mãe** — *Não informar*, *Do rebanho* (escolhe uma vaca cadastrada) ou *Não cadastrada* (digita o número do brinco).
3. Clique em **Cadastrar**.

> Se a mãe foi informada como *Não cadastrada* com o brinco `15` e depois a vaca `15` for cadastrada, o sistema liga as duas automaticamente.

### 4.2 Buscar, ver, editar e inativar
- Use a busca **"Buscar por número, nome, tipo ou raça..."**.
- Na linha do animal: 👁️ **ver perfil**, ✏️ **editar** e 🗑️ **excluir**.
- Um animal **com histórico de coletas não pode ser excluído**: ele é **inativado** (só o administrador pode inativar). Use **Mostrar inativos** para vê-lo de novo.

---

## 5. Registrar a coleta do dia (Dados diários)

Esta é a tela que o vaqueiro mais usa.

1. Menu **Dados diários** → **Registrar Coleta Diária**.
2. Informe os dados gerais da coleta:
   - **Data** (não pode ser no futuro);
   - **Nº de ordenhas**, **local de ordenha**, **lactações**, se houve **ração** e **assistência técnica**.
3. Em cada vaca ordenhada:
   - busque pelo nome ou brinco em **"Buscar por nome ou brinco..."**;
   - informe a **quantidade (L)**;
   - se fizer o teste, marque a **caneca** e o **CMT** (*Negativo*, *Suspeito* ou *Positivo*).
4. Em **Total coletado e destino do leite**, confira o total e escolha **para onde o leite vai** (ex.: Refeitório).
5. Clique em **Registrar**. Aparece **"Coleta registrada com sucesso!"**.

> A soma das vacas precisa bater com o total, e a mesma vaca não pode aparecer duas vezes na mesma ordenha.

---

## 6. Coletas registradas (só administrador)

Menu **Coletas registradas** mostra todas as coletas com **data, quem registrou, quantidade, destino e nº de animais**.
- Filtre por **Registrada por** e **Destino**.
- **Ver** abre os detalhes: total, nº de animais, ordenhas, ração e **produção por animal**.
- ✏️ edita e 🗑️ exclui a coleta (pede confirmação).

---

## 7. Raças, Tipos de Animal e Destinos (só administrador)

São os cadastros de apoio usados nos formulários.

| Tela | Para que serve | Exemplo |
|---|---|---|
| **Raças** | Opções do campo *Raça* do animal | Leiteira, Girolando |
| **Tipos de Animal** | Opções do campo *Tipo* | Vaca, Cabra |
| **Destinos** | Para onde o leite coletado vai | Refeitório, Laticínio, Bezerros |

Em cada tela: **Novo/Cadastrar**, **Editar** e **Excluir** (a exclusão pede confirmação).

---

## 8. Funcionários (só administrador)

### 8.1 Liberar o login com Google de um vaqueiro
1. Menu **Funcionários**.
2. No painel de **e-mails liberados**, informe o e-mail `@ifpe.edu.br` da pessoa e confirme.
3. A pessoa já pode entrar com **Entrar com Google**; a conta é criada no primeiro acesso.

### 8.2 Cadastrar um funcionário com e-mail e senha
1. **Funcionários** → **Adicionar Funcionário**.
2. Preencha **Nome completo**, **E-mail**, **Cargo** (*Vaqueiro* ou *Administrador*), **Senha** e **Confirmar senha**.
3. Clique em **Cadastrar Funcionário**.

### 8.3 Acompanhar e desativar
- A lista mostra nome, e-mail, cargo e situação (**Ativo**/**Inativo**).
- **Atividade** mostra o histórico de cada funcionário (logins e coletas/animais criados ou editados).
- Para tirar o acesso de alguém, **inative** a conta.

---

## 9. Relatórios (só administrador)

Menu **Relatórios** mostra o desempenho da produção no período escolhido:
- **Produção total**, **nº de coletas**, **média por coleta** e **média por animal**;
- **Produção por animal** e **Histórico de coletas**.

Para baixar, use os botões de exportação: **PDF** (relatório de produção ou de ordenhas) e **CSV** (para abrir no Excel/Planilhas).

---

## 10. Dúvidas e problemas comuns

| Situação | O que fazer |
|---|---|
| "Já existe um animal com esse número de identificação" | Use outro número de brinco ou deixe o campo em branco. |
| Login com Google recusado | Peça ao administrador para liberar o seu e-mail `@ifpe.edu.br`. |
| "Data de coleta não pode ser futura" | Corrija a data para hoje ou um dia anterior. |
| A soma das vacas não bate com o total | Revise as quantidades de cada vaca ou o total. |
| Sessão expirou / voltou para o login | A sessão dura 1 hora. Entre de novo. |
| Não aparece o menu de Relatórios/Funcionários | O seu perfil é Vaqueiro; essas telas são só do Administrador. |

Problemas de segurança devem ser reportados como descrito no [SECURITY.md](https://github.com/jardimdesoftware/qualeider/blob/main/SECURITY.md).
