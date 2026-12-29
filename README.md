<div align="center">

# Guilherme Dambroski

**Analista de Dados Sênior | Analytics Engineer**

[![Portfólio](https://img.shields.io/badge/Portfólio-guilherme--dambroski.web.app-0f172a?style=flat-square&logo=google-chrome&logoColor=38bdf8)](https://guilherme-dambroski.web.app/pt-br/data)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-guilherme--dambroski-0f172a?style=flat-square&logo=linkedin&logoColor=0077b5)](https://www.linkedin.com/in/guilherme-dambroski/)
[![Experiência](https://img.shields.io/badge/Carreira-5%20anos%20de%20experiência-0f172a?style=flat-square&logo=codewars&logoColor=34d399)](https://guilherme-dambroski.web.app/pt-br/data)
[![Modalidade](https://img.shields.io/badge/Regime-100%25%20Remoto-0f172a?style=flat-square&logo=linux&logoColor=f43f5e)](https://guilherme-dambroski.web.app/pt-br/data)

</div>

---

### Visão Geral

Com **5 anos de experiência**, atuo conectando engenharia analítica, modelagem dimensional e inteligência de negócios à tomada de decisão executiva. Meu foco prático está em desenhar pipelines determinísticos, eliminar gargalos de processamento em grandes volumes de dados e entregar camadas analíticas confiáveis para Produto, Customer Success, Operações e Diretoria.

Construo arquiteturas no modelo Medallion (Bronze, Silver e Gold) priorizando simplicidade operacional: processamento local e ágil com DuckDB e dbt quando o objetivo é velocidade e validação rápida de regras, e escalabilidade em nuvem (AWS S3, Glue e Athena) quando a demanda envolve grandes volumes e governança centralizada.

---

### Stack Técnica

| Domínio | Ferramentas & Tecnologias |
| :--- | :--- |
| **Engenharia Analítica & Modelagem** | dbt Core, dbt test, DuckDB, Apache Airflow, Modelagem Dimensional (Star Schema), Arquitetura Medallion (Bronze/Silver/Gold) |
| **SQL & Bancos de Dados** | SQL Avançado (CTEs, Window Functions, Query Tuning), Amazon Redshift, PostgreSQL, SQL Server |
| **Business Intelligence & Dashboards** | Amazon QuickSight (Embedded, RLS, SPICE), Power BI (Star Schema, DAX, Power Query, Gateway D-1), Tableau, Excel Avançado |
| **Cloud & Armazenamento** | AWS (S3, Glue, Athena), GCP / BigQuery (uso básico/pontual em validações analíticas diárias) |
| **Ambiente, Automação & Infra** | Python (automação, Boto3 e pipelines), Linux, Docker, Bash/Shell, Git |

---

### Casos Reais & Engenharia em Destaque

#### 1. [Quality Gate B3 com DuckDB e dbt Core (Código Aberto)](https://github.com/guilherme-dambroski/b3-dbt-duckdb-quality-gate)
- **Cenário:** Processamento e consolidação de cotações de pregão da B3 com inconsistências cadastrais de fontes públicas.
- **Decisão:** Estruturação de pipeline analítico em dbt Core e DuckDB conteinerizado via Docker e orquestrado por Apache Airflow, com **17 testes automatizados (`dbt test`)** validados em CI no GitHub Actions (16 checagens críticas de unicidade e não-nulidade + 1 integridade referencial). Tratamento de duplicidades de CNPJ zerado (`cnpj <> '00000000000000'`) que inflavam a visão final.
- **Resultado:** Bloqueio de **80.080 linhas espúrias** antes do consumo em BI e 17/17 testes aprovados deterministicamente em execução local e no GitHub Actions.

#### 2. Otimização de Performance SQL e Engenharia Analítica (Locaweb / Wake)
- **Cenário:** Rotinas diárias de análise de churn e retenção de receita na Locaweb/Wake apresentavam demora em consultas críticas sobre o DW em Amazon Redshift.
- **Decisão:** Construção e refatoração de modelos modulares em dbt Core e SQL (CTEs) sobre Amazon Redshift (protocolo PostgreSQL), com conciliação origem x destino, `dbt test` e orquestração no Apache Airflow.
- **Resultado:** Redução de **até 98% no tempo de análises recorrentes** (fluxo D-1), otimização de consultas críticas de **3 minutos para 10 segundos (94,4% mais rápidas)** e redução de **30% no backlog** de solicitações analíticas do time de Customer Success.

#### 3. Arquitetura Medallion e Ingestão Cloud (Supermercado Irmãos Gonçalves)
- **Cenário:** Bases transacionais em SQL Server sem camada analítica unificada, gerando concorrência em produção e atraso na entrega de relatórios gerenciais.
- **Decisão:** Estruturação do zero da arquitetura Bronze/Silver/Gold utilizando Python (Boto3) para ingestão em AWS S3 particionado por `ano/mês/dia/tabela`, catalogação no AWS Glue e consulta via AWS Athena, com validação diária automática `SQL Server x S3` e reenvio em caso de divergência.
- **Resultado:** Desacoplamento dos relatórios do banco transacional e ganho de **+5% a +12% no giro de estoque** e eficiência de promoções.

#### 4. BI Corporativo em Escala (Contextos Separados)
- **Locaweb / Wake (Amazon QuickSight Embedded + RLS):** Desenvolvimento e sustentação de **30+ dashboards executivos** em Amazon QuickSight com Row-Level Security (RLS) por carteira de clientes para leitura de churn, consumo e receita recorrente.
- **Supermercado Irmãos Gonçalves (Power BI e Tableau):** Construção de painéis gerenciais em Power BI (`Star Schema`, `DAX` com inteligência de tempo `YoY/MoM`, `Power Query` e `Gateway D-1`) e Tableau cobrindo vendas, faturamento diário, compras e giro de estoque.

---

### Contato & Portfólio

- **Portfólio Web:** [guilherme-dambroski.web.app/pt-br/data](https://guilherme-dambroski.web.app/pt-br/data)
- **LinkedIn:** [linkedin.com/in/guilherme-dambroski](https://www.linkedin.com/in/guilherme-dambroski)
- **E-mail:** [guilherme.dambroski7@gmail.com](mailto:guilherme.dambroski7@gmail.com)
