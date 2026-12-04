# fintech-data-pipeline

Projeto de portfólio que simula o pipeline de dados de uma fintech: transações financeiras de várias fontes consolidadas em um Data Warehouse confiável, seguindo a abordagem ELT em camadas (bronze, silver e gold).

> 🚧 **Em construção.** Este README reflete o estado real do projeto. Veja a tabela de status abaixo.

## Problema

Uma fintech mantém clientes, contas e transações em um banco transacional (Postgres). O time de análise precisa de relatórios e de dados para um modelo de fraude, sem sobrecarregar a operação e sem perder o histórico dos dados. Este projeto constrói esse caminho: extrair, carregar o dado bruto, transformá-lo em camadas e disponibilizá-lo para análise.

## Arquitetura planejada

```mermaid
flowchart LR
    A[Postgres transacional<br/>dados sintéticos] --> B[Airbyte<br/>extração e carga]
    C[API pública de câmbio] --> B
    D[Dataset Kaggle<br/>fraude em cartão] --> B
    B --> E[(Bronze<br/>dado bruto)]
    E --> F[dbt<br/>transformação]
    F --> G[(Silver)]
    G --> H[(Gold<br/>marts)]
    H --> I[Looker Studio]
```

## Status

| Item | Estado |
|---|---|
| Estrutura do repositório, `.gitignore` e `.env.example` | ✅ Concluído |
| Fluxo de branches (`develop → main`) e proteção da `main` | 🔄 Em andamento |
| ADR-001: ELT em vez de ETL | 🔄 Em andamento |
| Gerador de dados sintéticos (Postgres) | 📋 Planejado |
| Extração e carga com Airbyte | 📋 Planejado |
| Transformação com dbt (staging, intermediate, marts) | 📋 Planejado |
| Testes de qualidade de dados | 📋 Planejado |
| Data Warehouse (Snowflake) | 📋 Planejado |
| Dashboard (Looker Studio) | 📋 Planejado |

## Stack planejada

| Ferramenta | Papel |
|---|---|
| PostgreSQL | Fonte transacional (dados sintéticos) |
| Python e Faker | Gerador de dados sintéticos |
| Airbyte | Extração e carga (EL) |
| dbt | Transformação (T), testes e documentação |
| Snowflake | Data Warehouse |
| Looker Studio | Visualização |
| Docker e Docker Compose | Ambiente local |
| GitHub Actions | Integração contínua (CI) |

## Fontes de dados

| Fonte | Tipo |
|---|---|
| Postgres transacional (clientes, contas, transações) | Sintética, gerada por script |
| API pública de câmbio | Real |
| Dataset "Credit Card Fraud Detection" (Kaggle) | Real |

Arquivos de dados não são versionados (`.csv`, `.zip`, `.xlsx` e `.parquet` estão no `.gitignore`). As instruções para obter o dataset do Kaggle serão adicionadas quando essa etapa for implementada.

## Estrutura do repositório

```
fintech-data-pipeline/
├── .github/workflows/     # CI
├── docs/
│   ├── decisions/         # ADRs (registro de decisões de arquitetura)
│   ├── architecture.md
│   └── PROGRESS.md        # estado atual e próximo passo
├── data_generator/        # geração de dados sintéticos
├── airbyte/connections/   # configurações de conexão, sem credenciais
└── dbt_project/           # modelos e testes dbt
```

## Decisões de arquitetura

As decisões e seus trade-offs ficam registradas como ADRs em [`docs/decisions/`](docs/decisions/).

## Como executar

Ainda não disponível. Esta seção será preenchida quando houver algo reproduzível.

## Segurança

- Nenhuma credencial é versionada. Variáveis de ambiente ficam em `.env` (ignorado pelo Git).
- O arquivo `.env.example` lista apenas os nomes das variáveis, com valores fictícios.
- Segredos de ferramentas (Airbyte, Snowflake) nunca entram em arquivos, commits ou capturas de tela.

## Fluxo de trabalho

- **Commits:** [Conventional Commits](https://www.conventionalcommits.org/) (`feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `ci`).
- **Branches:** o trabalho acontece em branches de feature, com PR para `develop`. A `main` é protegida e só recebe código vindo da `develop`.
