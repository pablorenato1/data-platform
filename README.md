# DigiSUS Data Platform

Pipeline de dados que extrai os relatórios de planejamento do DigiSUS (API pública do Ministério da Saúde), carrega os dados brutos no Databricks e os modela com dbt. O objetivo final é exportar os marts em Parquet para um site estático.

Acesse o site: [BroadHub](https://broadhub.com.br/)

## Arquitetura

```mermaid
flowchart LR
    A[API DigiSUS] --> B[Meltano<br/>tap-digisus]
    B --> C[Databricks<br/>Volume + tabelas raw]
    C --> D[dbt<br/>raw / staging / marts]
    D --> E[Parquet<br/>planejado]
    E --> F[Site estático<br/>planejado]
    G[Airflow<br/>Docker local] -.orquestra.-> B
    G -.orquestra.-> C
```

## Stack

- **Extração:** Meltano + tap customizado (Meltano Singer SDK), saída em Parquet
- **Orquestração:** Airflow 3 em Docker Compose (execução local)
- **Armazenamento e processamento:** Databricks (Free Edition), via Databricks CLI
- **Modelagem:** dbt (`dbt-databricks`)
- **Exportação e site:** planejados

## Estrutura

| Pasta | Conteúdo |
|---|---|
| [airflow/](airflow/README.md) | Dockerfile e DAGs |
| [extraction/](extraction/README.md) | Projeto Meltano e `tap-digisus` |
| [databricks/](databricks/README.md) | Notebook de carga (Parquet do Volume → tabela raw) |
| [transform/](transform/README.md) | Projeto dbt |
| [export/](export/README.md) | Exportação dos marts para Parquet (planejado) |
| [docs/](docs/README.md) | Decisões (ADRs) e dicionário de dados |
| [site/](site/README.md) | Arquivos do site estático (planejado, ainda sem conteúdo) |

## Como rodar localmente

Pré-requisitos: Docker com Compose e uma conta Databricks (catálogo, schema e Volume já criados).

```bash
cp .env.example .env        # preencha os valores (ver comentários no arquivo)
docker compose up airflow-init
docker compose up -d --build
```

Airflow em http://localhost:8080 (usuário e senha padrão `airflow`/`airflow`, definidos por `_AIRFLOW_WWW_USER_*`). A DAG `digisus_extraction` é criada pausada e roda no dia 1 de cada mês; para executar manualmente, ative-a na interface e use *Trigger*.

> Atenção: uma execução completa chama a API do DigiSUS para todos os municípios e consome cota do Databricks.

Depois da DAG, rode o notebook de [databricks/](databricks/README.md) para criar a tabela raw e então a modelagem em [transform/](transform/README.md).

## Status do projeto

| Etapa | Estado |
|---|---|
| Extração (tap-digisus + Meltano) | Pronta |
| Orquestração (DAG mensal, Docker local) | Pronta |
| Envio dos Parquet ao Volume (DAG) | Pronto |
| Carga Volume → tabela raw (notebook) | Pronta, executada manualmente |
| Modelagem dbt | **Em andamento**: `staging`, `intermediate` e `marts` (relatórios, metas, inconsistências, completude); falta o export |
| Exportação para Parquet | Planejada |
| Site estático | Planejado |

## Decisões de projeto

- **Recarga completa** a cada execução, por simplicidade e idempotência ([ADR 0001](docs/decisions/0001-recarga-completa.md)).
- **Execução local, best-effort**, sem SLA ([ADR 0002](docs/decisions/0002-execucao-local-best-effort.md)).
- **Databricks Free Edition como processamento**, não como camada de serving ([ADR 0003](docs/decisions/0003-databricks-como-processamento.md)).
- **Monorepo** ([ADR 0004](docs/decisions/0004-monorepo.md)).
