<div align="center">

# 🚀 TEC TODOS | TODOS Empreendimentos
### *Tecnologia, Automação e Inteligência Artificial impulsionando o maior ecossistema de saúde, educação e benefícios do Brasil.*

[![Python](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![AWS Bedrock](https://img.shields.io/badge/AWS-Bedrock-FF9900?style=for-the-badge&logo=amazon-aws&logoColor=white)](https://aws.amazon.com/bedrock/)
[![LangGraph](https://img.shields.io/badge/LangGraph-Multi--Agent-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)](https://langchain-ai.github.io/langgraph/)
[![n8n](https://img.shields.io/badge/n8n-Workflow_Automation-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)](https://n8n.io/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![LGPD](https://img.shields.io/badge/LGPD-Compliant-success?style=for-the-badge&logo=shield)](https://github.com/TODOS-Empreendimentos)

</div>

---

## 🏛️ Sobre a TEC TODOS

A **TEC TODOS** é o braço de tecnologia, inteligência de dados e inovação da **TODOS Empreendimentos**. Desenvolvemos as soluções que potencializam o maior ecossistema de inclusão social do país, integrando frentes estratégicas como:

- 🩺 **AmorSaúde:** Rede nacional de clínicas médicas e odontológicas com foco em acessibilidade e qualidade.
- 💳 **Cartão de TODOS:** Cartão de descontos e benefícios que atende mais de 16 milhões de pessoas.
- 🎓 **Educação, Benefícios & Parceiros:** Plataformas que conectam serviços essenciais ao dia a dia das famílias e empresas parceiras.

Nossa engenharia combina **Inteligência Artificial Generativa**, **Sistemas Multi-Agentes**, **RAG Híbrido** e **Automação Contínua** para transformar processos complexos em operações fluidas e de altíssimo impacto.

---

## 🧠 Núcleos Tecnológicos

| Núcleo | Stack & Padrões Corporativos |
| :--- | :--- |
| 🤖 **IA Generativa & Agentes** | AWS Bedrock (Claude), LangGraph, Strands Agents, MCP |
| 🔄 **Orquestração & Automação** | n8n Enterprise, Webhooks, Filas SQS, AWS Lambda |
| 🐍 **Engenharia de Software** | Python 3.12+, `uv`, FastAPI Assíncrono, Pydantic v2 |
| 🔍 **Busca Contextual & Vetores** | RAG Híbrido, Embeddings, Qdrant / PGVector |
| 📊 **Engenharia de Dados & OLAP** | PostgreSQL, Amazon Athena, DuckDB, Polars, Parquet |
| 📚 **Documentação & Portais** | Open WebUI, Scalar (`/docs`), MkDocs Material |
| 🛡️ **Governança & FinOps** | Proteção LGPD (`HMAC-SHA256`), Cache Semântico, RBAC/Cognito |

### 1. Inteligência Artificial & Multi-Agentes
- **AWS Bedrock & Modelos Fundacionais:** Soluções corporativas com governança, segurança em nuvem e latência otimizada.
- **LangGraph & Grafos de Decisão:** Orquestração de agentes autônomos com checkpoints, memória contextual e raciocínio multi-turno.
- **RAG Híbrido & Recuperação Avançada:** Integração de bases de conhecimento, catálogos e normas operacionais para suporte analítico e operacional.
- **FinOps de IA:** Monitoramento de tokens, cache semântico/singleflight e roteamento inteligente para máxima eficiência de custos.

### 2. Automação Corporativa & Integração Contínua
- **Workflows n8n:** Fluxos automatizados conectando CRMs, mensageria, ERPs e rotinas operacionais.
- **Microsserviços Python:** APIs rápidas, robustas e estritamente tipadas com Pydantic v2 e FastAPI para regras de negócio críticas.

---

## 👥 Equipe de IA & Automações

| Membro | Papel | GitHub |
| :--- | :--- | :--- |
| **Henrique** | Tech Lead | [@henrique-TODOS](https://github.com/henrique-TODOS) |
| **Matheus** | Engenharia de IA | [@matheusrnet](https://github.com/matheusrnet) |
| **Paulo Gomes** | Engenharia de IA | [@paulogabrieldados](https://github.com/paulogabrieldados) |
| **Guilherme** | Automações | [@guilhermebuzimcdt](https://github.com/guilhermebuzimcdt) |

> 📌 **Fluxo de trabalho e Sprints:** Consulte o [Guia de Contribuição](.github/CONTRIBUTING.md) para padrões de branches (`<tipo>/<issue>-<desc>`), Conventional Commits e organização das Sprints de 2 semanas.

---

## 📂 Convenção de Nomenclatura dos Repositórios

Para garantir governança, rastreabilidade e clareza entre squads, nossos repositórios seguem o padrão:

| Prefixo | Domínio | Exemplos |
| :--- | :--- | :--- |
| `AI-*` | Sistemas de IA Generativa, RAG, LangGraph e Agentes | `AI-Filiado-360`, `AI-projeto-veritas` |
| `AUT-*` | Automações de processos operacionais e workflows n8n | `AUT-Ranking-de-Adimplencia`, `AUT-Cross-Selling` |
| `EDT-*` | Extração e processamento automatizado de documentos/dados | `EDT-Extracao-Contas-Energia` |
| `API-*` | Microsserviços de backend, APIs REST e integrações | `API-Core-Gateway`, `API-Billing-Bridge` |
| `DASH-*` | Dashboards, portais de métricas e interfaces analíticas | `AUT-Lovable-Dashboard`, `DASH-Operacoes-Franquias` |
| `DATA-*` | Pipelines de dados, modelagem analítica e ETLs | `DATA-Lakehouse-Ingestion` |

---

## 🔒 Governança, Segurança e Privacidade (LGPD)

- **Zero PII em Treinamentos e Logs:** Higienização, tokenização e pseudonimização determinística (`HMAC-SHA256`) de dados sensíveis antes de qualquer processamento por modelos de linguagem.
- **Credenciais Seguras:** Proibição estrita de credenciais em código-fonte; uso de AWS SSM Parameter Store e variáveis seguras injetadas via ambiente (`gitleaks` no pre-commit).
- **Arquitetura Resiliente:** Monitoramento centralizado com correlação de logs, tracing ponta a ponta e controle estrito de acessos (*Least Privilege* com JWT RS256).

---

<div align="center">
  <sub>TODOS Empreendimentos • AmorSaúde • Cartão de TODOS</sub><br/>
  <sub><i>Transformando vidas através do acesso com tecnologia de ponta.</i></sub>
</div>
