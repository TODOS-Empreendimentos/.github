# 🤝 Guia de Contribuição & Fluxo de Sprints (TEC TODOS)

Este guia padroniza o fluxo de trabalho da equipe de **IA & Automações** nos repositórios da organização **TODOS-Empreendimentos**.

---

## 👥 Equipe (Squad IA & Automações)

| Papel | GitHub |
| :--- | :--- |
| **Tech Lead** | [@henrique-TODOS](https://github.com/henrique-TODOS) |
| **Engenharia de IA** | [@matheusrnet](https://github.com/matheusrnet) |
| **Engenharia de IA** | [@paulogabrieldados](https://github.com/paulogabrieldados) |
| **Automações** | [@guilhermebuzimcdt](https://github.com/guilhermebuzimcdt) |

---

## 🏃 Fluxo de Sprints (Ciclos de 2 Semanas)

Todas as tarefas dos repositórios do time são centralizadas no **GitHub Projects** da organização ([Soluções Inteligentes](https://github.com/orgs/TODOS-Empreendimentos/projects/6)).

1. **Triage / Backlog:** Toda nova demanda entra via Issue usando os templates padrão (`Feature`, `Discovery / PoC` ou `Bug`) com status inicial `Backlog`.
2. **Refinement:** Itens priorizados recebem estimativa (`XS` a `L` — itens `XL` devem ser quebrados) e avançam para `Ready`.
3. **Sprint Atual (`@current`):** Na Planning quinzenal, os itens `Ready` entram na Sprint de 2 semanas.
4. **Execução:** Ao iniciar uma tarefa, mova o card para `In Progress` e crie a branch a partir da `main`.
5. **Code Review:** Ao abrir o Pull Request com `Closes #<numero>`, mova para `In Review` e solicite revisão de pelo menos 1 colega (ou `@henrique-TODOS`).
6. **Done:** Após aprovação e merge do PR, o card é movido automaticamente para `Done`.

---

## 🌿 Padrão de Branches e Commits

### Branches
Use sempre o formato `<tipo>/<issue>-<descricao-curta>`:
- `feat/42-agente-resumo-filiado`
- `fix/18-timeout-bedrock`
- `poc/25-extracao-openmetadata`
- `chore/31-atualizar-dependencias`

### Commits (Conventional Commits)
- `feat:` nova funcionalidade
- `fix:` correção de bug
- `docs:` documentação
- `refactor:` refatoração sem mudança de comportamento
- `test:` adição ou ajuste de testes
- `chore:` manutenção, CI, dependências

---

## 🚀 Padrão de CI/CD e Promoção para Produção (Alinhamento DevOps)

- **Separação Build vs. Deploy (GitHub Actions):** manter workflows de **Build (CI)** separados dos workflows de **Deploy (CD)** (*build once, deploy anywhere*). O Build valida testes/segurança e publica um artefato imutável (imagem Docker taggeada com SHA no ECR ou pacote versionado); o Deploy apenas promove esse artefato exato para HML/PRD, permitindo rollback rápido sem rebuild.
- **Testes/HML vs. Produção (Cognito & Terraform):** em ambientes de **testes, homologação ou PoC**, a equipe pode usar **Amazon Cognito** de forma ágil para validação; na promoção para **produção (PRD)**, o provisionamento via **Terraform** (IaC versionado, zero *ClickOps*) é obrigatório.

---

## 🛡️ Guardrails Obrigatórios

- **LGPD & Segredos:** Nunca comite credenciais, chaves de API, `.env` ou dados pessoais (PII) em código, prompts, issues ou logs.
- **Evidência de Execução:** Todo PR deve ser validado localmente antes de pedir review (`ruff` e `pytest` quando aplicável).
