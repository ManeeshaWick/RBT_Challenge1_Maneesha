# Data Platform Vision

## Executive Summary
The company currently processes 5 million transactions daily on a legacy on-premises SQL Server data warehouse, supported by ad-hoc Apache Spark jobs, manual ETL pipelines, and a team of six data professionals. This architecture imposes a 24–48 hour data latency that makes real-time fraud detection impossible, exposes the business to mounting financial and regulatory risk, and cannot scale to support 200+ self-service business users or the compliance requirements of international expansion into three new jurisdictions. With $15M in annual data infrastructure spend and no observability layer, the current platform is a strategic liability that is actively constraining business growth.

This document presents a three-year data platform strategy to modernise the company's data infrastructure using a cloud-native lakehouse architecture built on Microsoft Fabric, Azure Event Hubs, and a medallion data model (Bronze → Silver → Gold). The target architecture combines a real-time streaming lane — handling sub-minute fraud feature computation via Azure Stream Analytics — with a governed batch lane that produces trusted, jurisdiction-compliant data products through dbt Core transformations. Microsoft Purview provides end-to-end lineage, automated PII classification, and multi-jurisdiction compliance governance across all data assets, while Power BI via Fabric democratises analytics for 200+ business users at zero incremental licensing cost.

The platform delivers four quantified business outcomes: (1) sub-minute data latency enabling a real-time fraud detection platform, projected to reduce fraud losses by 30–40%; (2) self-service analytics access for 200+ business users, eliminating the reporting bottleneck on a small engineering team; (3) regulatory compliance across three new jurisdictions (SOC 2, GDPR, PCI-DSS) enabling planned international expansion; and (4) a reduction in total data infrastructure cost from $15M to approximately $306K per year at steady state — a 98% reduction — while increasing platform capability by an order of magnitude. The platform is architected to scale to 50M+ daily transactions without requiring re-architecture.


## Current State Assessment
### Platform Landscape

The current platform consists of three components with no unified governance, no observability layer, and no real-time capability.

1. SQL Server Data Warehouse (On-Premises) - 
2. Ad-hoc Apache Spark Jobs
3. Manual ETL and Reporting


┌──────────────────────────────────────────────────────────────────────┐
│                     CURRENT STATE ARCHITECTURE                       │
│                                                                      │
│  [Transaction    [Payment        [External       [Manual             │
│   Systems]        APIs]           Data]           CSV drops]         │
│       │               │               │               │              │
│       └───────────────┴───────────────┴───────────────┘              │
│                               │                                      │
│                    ┌──────────▼─────────────┐                        │
│                    │  SQL SERVER WAREHOUSE  │                        │
│                    └──────────┬─────────────┘                        │
│                    ┌──────────┴──────────────┐                       │
│                    │                          │                      │
│          [Ad-hoc Spark Jobs]       [Manual SQL + Excel]              │
│                    │                          │                      │
│                    └──────────┬───────────────┘                      │
│                               │                                      │
│                    [Business Stakeholders]                           │
│                    Manual report distribution                        │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘

### Capability Analysis
| Capability | Current State | Gap | Priority |
|------------|--------------|-----|----------|
| Real-time Processing | None | Critical | High |
| Self-Service Analytics | Limited | Significant | High |
| ML Platform | Ad-hoc | Required | Medium |
| Data Governance | Manual | Critical | High |
| Multi-Region | None | Required | Medium |



### Data Maturity Assessment

Assessment framework: **DAMA-DMBOK Data Management Maturity Model** (5-level scale)

#### Current State: Level 2 — Repeatable

The company exhibits Level 2 maturity — some processes are repeatable and tooling is somewhat consistent, but governance is informal, quality is reactive, and data ownership is engineer-dependent rather than business-owned.

**Evidence supporting Level 2 assessment:**

| Dimension | Observation | Maturity Signal |
|-----------|-------------|----------------|
| Data Processes | Scheduled SQL Server ETL and recurring Spark jobs exist | Repeatable but fragile — engineer-dependent, no SLA |
| Data Ownership | No formal data ownership or accountability model | Informal stewardship only |
| Data Quality | Issues discovered by business users, not the platform | Reactive, no proactive DQ monitoring |
| Tooling Consistency | SQL Server as central warehouse; Spark for ad-hoc work | Some consistency, no standards |
| Metadata / Lineage | No data catalog, no lineage tracking | Non-existent |
| Observability | Pipeline failures discovered when reports break | No monitoring layer |
| Governance | No unified policy, no classification, no audit trail | Manual and ad-hoc |

**Why not Level 1:** There is a functional data warehouse and recurring ETL processes — not purely reactive. Basic repeatable patterns exist.

**Why not Level 3:** No centralised data policy, no formal metadata management, no defined data ownership roles, no data catalog. Processes are not formally documented or organisation-wide.

#### Target State by Phase

| Phase End | Target Maturity Level | Key Enablers |
|-----------|----------------------|--------------|
| Phase 1 (Q2 2026) | Level 3 — Defined | Centralised data lake, Bronze/Silver/Gold standards, Purview catalog live, defined SLA tiers |
| Phase 3 (Q2 2027) | Level 4 — Managed | Automated DQ monitoring, quantified SLAs, formal domain data ownership, Monte Carlo observability |
| Phase 4+ (2028+) | Level 5 — Optimising | Self-healing pipelines, ML-driven anomaly detection, continuous optimisation culture |



## Target Platform Architecture
### Vision Statement
By 2027, our data platform is a real-time, self-service intelligence engine that empowers every business domain with trusted, governed data products — enabling sub-minute fraud detection, compliant multi-jurisdiction operations, and ML-powered decision making at scale, while reducing total data infrastructure cost by 65% through disciplined cloud-native engineering

### Architecture Principles

1. **Cloud-first, managed services**
   *Rationale:* A team of 3 data engineers carrying legacy SQL Server maintenance debt cannot sustainably operate self-managed infrastructure. Every selected component must offer a fully managed service tier. Managed services transfer JVM tuning, broker rebalancing, cluster upgrades, and patching to the vendor — freeing the team to build platform value. This principle is the foundational constraint that drives technology selection throughout the stack.

2. **Event-driven and streaming-first design**
   *Rationale:* The fraud detection mandate requires sub-minute data latency — a requirement that batch-first architectures structurally cannot satisfy. By treating Azure Event Hubs as the platform's central nervous system, real-time use cases are first-class citizens rather than bolted-on afterthoughts. Batch pipelines are treated as consumers of the same event stream, ensuring all latency tiers share a single source of truth rather than diverging data copies.

3. **Lakehouse architecture (Bronze → Silver → Gold medallion model)**
   *Rationale:* The three-layer medallion model solves three distinct regulatory and operational requirements simultaneously. Bronze (immutable raw) enables point-in-time reconstruction for regulatory audits — a hard requirement for SOC 2 and PCI-DSS. Silver (validated and conformed) enforces data quality contracts and jurisdiction tagging before any consumer sees the data. Gold (business-ready aggregates) ensures consistent metric definitions across 200+ self-service users, eliminating the "different numbers from different reports" problem that plagues the current environment.

4. **Built-in observability and governance**
   *Rationale:* The current platform's most costly failure mode is silent pipeline breakdowns discovered by business users rather than the data team — a Level 2 maturity symptom. Observability and governance are not layers added after the platform is built; they are non-negotiable constraints from day one. Every pipeline registers lineage in Purview automatically. Every dataset has a Monte Carlo DQ score. Every workspace has capacity alerts. The principle: "If you can't observe it, you can't operate it."

5. **Domain-driven, Data Mesh-ready design**
   *Rationale:* As the company expands to 3 new jurisdictions and scales to 200+ business users, a central data team of 3–7 engineers cannot be the sole producer of all data products without becoming a bottleneck. The platform is designed around domain ownership (Payments, Fraud, Compliance, Customer) with federated data product publishing to OneLake. Data products follow a hub-and-spoke governance model — platform team sets the standards and the infrastructure; domain teams own the data within those guardrails. This positions the organisation to evolve toward full Data Mesh without re-architecting the underlying infrastructure.

### Logical Architecture Diagram
[Ingestion, Processing, Storage, Serving, Governance layers]

┌───────────────────────────────────────────────────────────────────────────────┐
│                          DATA SOURCES                                         │
│   Transaction Systems │ Payment APIs │ SaaS Platforms │ External Feeds        │
└──────────────────────────────────┬────────────────────────────────────────────┘
                                   │
               ┌───────────────────┴────────────────────┐
               │          INGESTION LAYER                │
               │                                         │
          STREAMING                                   BATCH
    Azure Event Hubs                           Microsoft Fabric
    (Kafka-compatible API)                     Historical migration
    <5 second latency                          Full + incremental
                                               Change data capture
                                               Fabric Data Pipelines
               │                                         │
               └───────────────────┬────────────────────┘
                                   │
┌──────────────────────────────────▼────────────────────────────────────────────┐
│                BRONZE LAYER (Raw / Immutable) — Fabric OneLake                │
└──────────────────────────────────┬────────────────────────────────────────────┘
                                   │
               ┌───────────────────┴────────────────────┐
               │         PROCESSING LAYER                │
               │                                         │
        REAL-TIME                                    BATCH
   Fabric Eventstream +                       Fabric Spark (Notebooks)
   Azure Stream Analytics                     + dbt Core on Fabric
   Fraud feature computation               Modular SQL transforms
   Fraud feature computation                  Automated testing
   <100ms feature freshness                   CI/CD via Azure DevOps
   Exactly-once semantics                     Predictable off-peak schedule
               │                                         │
               └───────────────────┬────────────────────┘
                                   │
┌──────────────────────────────────▼────────────────────────────────────────────┐
│              SILVER LAYER (Validated / Conformed) — Fabric OneLake            │
│    Tokenized PII │ Jurisdiction-tagged │ DQ-validated │ Lineage-tracked       │
│    Canonical data models │ Consistent entity resolution │ SLA-contracted      │
└──────────────────────────────────┬────────────────────────────────────────────┘
                                   │
               ┌───────────────────┴────────────────────┐
               │                                         │
        GOLD LAYER                               FEATURE STORE
    Business-ready aggregates                  Tecton on Azure
    Fabric Warehouse (SQL endpoint)            Online: <10ms serving
    Domain data products                       Offline: training datasets
    Reconciled metrics                         Azure ML integration
               │                                         │
               └───────────────────┬────────────────────┘
                                   │
┌──────────────────────────────────▼────────────────────────────────────────────┐
│                         SERVING LAYER                                         │
│                                                                               │
│   Sub-second OLAP          Analytical OLAP        ML Serving                 │
│   Power BI via Fabric      Fabric Warehouse       Azure ML Endpoints          │
│   (fraud dashboards,       (complex analytics,    (fraud scoring,             │
│    real-time risk)          regulatory reports)    risk models)               │
│                                                                               │
│   Self-Service BI          Operational APIs        Data Science               │
│   Power BI via Fabric      REST / GraphQL          Fabric Notebooks           │
│   Semantic model layer     Fraud detection svc     + Azure ML Studio          │
│   Row-level security       Event Hubs triggers     Model monitoring           │
└───────────────────────────────────────────────────────────────────────────────┘

════════════════════════════  GOVERNANCE LAYER  ══════════════════════════════════
  Microsoft Purview (catalog, PII classification, lineage) │ Fabric OneLake security
  Azure Key Vault (encryption, PAN tokenization) │ Entra ID (SSO, MFA, RBAC)
  Jurisdiction Router (Event Hubs routing) │ Token Vault (separate VNet)
  Azure Monitor + Fabric Capacity Alerts │ Monte Carlo DQ │ Azure DevOps CI/CD
═════════════════════════════════════════════════════════════════════════════════

### Key Platform Components

| Component | Purpose | Technology Options |
|-----------|---------|-------------------|
| Real-time Ingestion | Sub-5s transaction event streaming into the platform | Azure Event Hubs ✅, Apache Kafka, Confluent Cloud |
| Batch Ingestion | Scheduled and incremental loads from SaaS and legacy SQL Server | Azure Data Factory ✅, Fivetran ✅, Airbyte |
| Stream Processing | Fraud feature computation at <100ms freshness; real-time enrichment and routing | Azure Stream Analytics ✅, Apache Flink, Fabric Eventstream |
| Batch Transformation | Modular SQL transformations across Bronze → Silver → Gold layers; automated testing | dbt Core on Fabric Spark ✅, Fabric Dataflows Gen2, Azure Databricks |
| Data Lake Storage | Unified immutable storage across all medallion layers with ACID transactions | Fabric OneLake + Delta Lake ✅, ADLS Gen2, Apache Iceberg |
| Analytical Serving | Complex multi-join analytical queries and regulatory report generation | Fabric Warehouse SQL endpoint ✅, Azure Synapse Analytics |
| Real-time OLAP | Sub-second fraud dashboards and risk scoring on high-volume time-series event data | Azure Data Explorer / Kusto ✅, ClickHouse Cloud, Apache Pinot |
| Self-Service BI | Governed semantic layer and report authoring for 200+ business users | Power BI via Fabric ✅, Looker, Tableau |
| ML Platform | Fraud model training, experiment tracking, model registry, and inference serving | Azure Machine Learning ✅, Databricks MLflow, Vertex AI |
| Feature Store | Online (<10ms) and offline feature serving for fraud and risk ML models | Tecton on Azure ✅, Azure ML Feature Store |
| Orchestration | Pipeline scheduling, dependency management, retry logic, and SLA monitoring | Fabric Data Pipelines + ADF ✅, Apache Airflow (Managed), Prefect |
| Data Governance | Automated PII classification, end-to-end lineage tracking, and data catalog | Microsoft Purview ✅, Collibra, Atlan |
| Data Quality | Automated anomaly detection on ingested data; schema contract enforcement at transformation | Monte Carlo + dbt tests ✅, Great Expectations, Soda |
| Security & Identity | Encryption at rest/transit, PAN tokenisation, SSO, MFA, RBAC | Azure Key Vault + Entra ID P1 ✅, HashiCorp Vault |
| CI/CD & IaC | Infrastructure-as-code for all platform components; automated pipeline deployment | Terraform + Azure DevOps ✅, Pulumi, GitHub Actions |

## Platform Governance

### Data Platform Team Structure

The data platform team follows a **hub-and-spoke model**: a central Platform Engineering team owns the infrastructure and standards, while federated Domain Data Engineers own data products within their business domains.

#### Central Platform Team (Hub)

| Role | Headcount | Hire Timeline | Key Responsibilities |
|------|-----------|---------------|---------------------|
| Data Engineering Tech Lead | 1 (existing) | — | Platform strategy, architecture decisions, stakeholder alignment, exception governance |
| Platform Data Engineer | 2 (existing) | — | Core infrastructure: OneLake, Event Hubs, Purview, CI/CD pipelines, IaC |
| Analytics Engineer | 1 | Hire Q2 2026 | dbt models, semantic layer, Power BI datasets, certified data products |
| Data Quality Engineer | 1 | Hire Q3 2026 | Monte Carlo, dbt test suite, DQ SLAs, observability dashboards |
| ML Engineer | 1 | Hire Q1 2027 | Azure ML, Tecton feature store, fraud model MLOps, model monitoring |
| Data Governance Analyst | 1 | Hire Q2 2027 | Purview stewardship, data catalog curation, GDPR/PCI-DSS compliance |

#### Domain Data Engineering (Spoke — Phase 3+)

From Phase 3, each business domain embeds a domain data engineer responsible for authoring and maintaining domain-owned data products within the governed OneLake structure. Domains: **Payments, Fraud, Customer, Compliance**.

#### Data Ownership Model

| Role | Level | Accountability |
|------|-------|----------------|
| Domain Data Owner | Business domain (VP/Director) | Data accuracy, business definitions, access policies, DQ threshold approval |
| Data Steward | Dataset level (domain analyst or domain DE) | Schema maintenance, DQ threshold configuration, Purview catalog entries |
| Platform Engineer | Infrastructure | SLA delivery, pipeline reliability, security controls, capacity management |
| Tech Lead | Cross-domain | Platform standards, architecture review board, escalation path |

---

### Standards and Guidelines

#### Data Modelling Standards

- All **Silver layer models** follow a canonical entity model: `transactions`, `customers`, `accounts`, `events`, `jurisdictions`
- **Naming convention:** `{domain}_{entity}_{grain}` — e.g., `payments_transaction_daily`, `fraud_feature_realtime`, `compliance_report_monthly`
- All **production dbt models** require: `description`, `owner` tag, `domain` tag, `sla_tier` tag, and at minimum `not_null` + `unique` tests on primary keys before promotion to Silver or Gold
- **Gold layer models** are published as certified data products in the Purview catalog with explicit SLA contracts and ownership declared

#### Pipeline SLA Tiers

| Tier | Latency SLA | Representative Pipelines | Alerting Channel | On-Call |
|------|------------|--------------------------|-----------------|---------|
| Tier 0 — Real-time | < 1 minute end-to-end | Fraud feature computation, real-time risk scores | PagerDuty (immediate) | Yes |
| Tier 1 — Near-real-time | < 15 minutes | Transaction enrichment, live KPI dashboards | Slack + Teams alert | Business hours |
| Tier 2 — Daily | By 06:00 AM local time | Regulatory reports, P&L summaries, reconciliation | Email | No |
| Tier 3 — Ad-hoc | Best effort, no SLA | Exploratory analyses, backfills, sandbox | None | No |

#### Security and Compliance Standards

- All **PII fields** must be classified in Microsoft Purview before any dataset is promoted to the Silver layer — promotion is blocked in CI/CD if Purview classification is absent
- **PAN (card) data** is tokenised at Bronze ingestion via Azure Key Vault Token Vault; no raw PANs are stored or queryable past the Bronze ingestion boundary
- All data assets are tagged with jurisdiction metadata at ingest: `gdpr_applicable`, `pci_dss_scope`, `soc2_relevant`, `jurisdiction: {EU|US|APAC}`
- **Row-level security** in Power BI is enforced via Entra ID group membership — business users receive `Viewer` access only; no direct table access permitted
- Encryption at rest: AES-256 (Fabric OneLake default). Encryption in transit: TLS 1.2 minimum across all services
- All secrets managed in Azure Key Vault; no credentials stored in code repositories or pipeline configurations

#### Development Standards

- All pipeline code version-controlled in **Azure DevOps (Git)** — no code runs in production without a Git commit
- Pull requests require peer review from at least one other data engineer before merge to `main`
- All production deployments via **CI/CD pipeline** (Azure DevOps); no manual changes to production Fabric workspaces or Azure resources
- Infrastructure changes managed via **Terraform** — no manual Azure Portal changes in production environments
- **dbt test suite** must pass 100% before any pipeline is promoted from development to production workspace

---

### Exception Handling

When a use case cannot be served within platform standards — e.g., a domain team needs a custom data store, non-standard ingestion method, or temporary access to raw Bronze data — the following governance process applies:

#### Exception Request Process

1. **Requestor** raises an Exception Request ticket in the data platform Jira board, including: business justification, proposed technical approach, risk assessment (security, compliance, data quality), and rollback plan
2. **Tech Lead review** within 5 business days — approves, rejects, or schedules an architecture review session with the wider team
3. **Approved exceptions** are time-bounded (maximum 6 months) with a documented migration plan to the standard pattern embedded in the ticket
4. **Permanent or security-impacting exceptions** require co-sign from the VP of Engineering and the CISO

#### Common Exception Categories

| Exception Type | Approval Level | Maximum Duration | Notes |
|----------------|---------------|-----------------|-------|
| Non-standard data store (e.g., domain team adding ClickHouse or MongoDB) | Tech Lead | 6 months | Must include migration-to-standard plan |
| Bypassing dbt testing requirements on a pipeline | Tech Lead | 1 month (emergency only) | Must file remediation ticket same day |
| Direct Bronze layer access for ML training data | Tech Lead + CISO | Per-project, max 12 months | Must be anonymised/tokenised at access layer |
| Connecting an external BI tool to the warehouse | Tech Lead | 3 months evaluation | Full Power BI migration plan required |
| GDPR/PCI-DSS data residency deviation | **Not permitted** | — | Escalated immediately to Legal and CISO |