# Technology Assessment


## Assessment Framework

### Evaluation Criteria

| Criterion | Weight | Description |
|---|---|---|
| Scalability | 20% | Ability to handle 10x growth (50M daily transactions) without re-architecture |
| Cost Efficiency | 20% | Total Cost of Ownership over 3 years including licensing, compute, and operational overhead |
| Ecosystem Fit | 15% | Integration depth with Microsoft Fabric, Purview, Entra ID, Power BI, and Azure services |
| Talent Pool | 15% | Availability of engineers in the market; internal training feasibility within 6 months |
| Vendor Stability | 10% | Financial health, market position, product roadmap confidence |
| Open Standards | 10% | Use of open formats/protocols; data portability; avoidance of proprietary lock-in |
| Security / Compliance | 10% | Support for SOC 2, PCI-DSS, GDPR, and multi-jurisdiction data residency requirements |


---

## Component Evaluations

### Ingestion Layer

The ingestion layer must handle two distinct workloads: a high-throughput real-time stream of 5M+ daily transactions at sub-5-second latency, and batch/historical loads from SaaS systems and legacy SQL Server. No single tool handles both optimally — the evaluation assesses the best fit for each, with a hybrid approach recommended.

| Option | Scalability | Cost Efficiency | Ecosystem Fit | Talent Pool | Vendor Stability | Open Standards | Security / Compliance | **Weighted Score** |
|---|---|---|---|---|---|---|---|---|
| **Azure Event Hubs** | 5/5 | 4/5 | 5/5 | 4/5 | 5/5 | 4/5 | 5/5 | **4.60** |
| Apache Kafka (self-managed) | 5/5 | 3/5 | 3/5 | 3/5 | 4/5 | 5/5 | 3/5 | **3.75** |
| Confluent Cloud (Kafka SaaS) | 5/5 | 2/5 | 3/5 | 4/5 | 4/5 | 4/5 | 4/5 | **3.65** |
| Azure Data Factory (batch) | 3/5 | 4/5 | 5/5 | 4/5 | 5/5 | 3/5 | 5/5 | **3.95** |
| Fivetran | 3/5 | 2/5 | 4/5 | 5/5 | 4/5 | 3/5 | 4/5 | **3.35** |
| AWS Kinesis | 4/5 | 3/5 | 1/5 | 3/5 | 5/5 | 2/5 | 4/5 | **3.00** |

*Weighted totals: Scalability×0.20 + Cost×0.20 + Ecosystem×0.15 + Talent×0.15 + Vendor×0.10 + Open Standards×0.10 + Security×0.10*

**Scores explained:**

**Azure Event Hubs (4.60):** The strongest overall fit for the Fabric stack. Kafka-compatible API means existing Kafka producers require zero code changes, removing migration risk. Native integration with Fabric Eventstream, Purview audit logging, and Entra ID RBAC. Premium tier supports 4 Processing Units at ~$28K/year — well within budget. Data residency controls via Azure region selection satisfy GDPR requirements. Scored 4/5 on Open Standards because the Kafka-compatible API is open but the management plane is proprietary.

**Azure Data Factory (3.95):** The right choice for the batch ingestion workload — SaaS connectors, incremental loads from SQL Server via DMS, and scheduled pipeline orchestration. Not suitable for sub-5-second streaming. Best used alongside Event Hubs, not instead of it. Included in Fabric capacity at no additional compute cost for pipeline runs.

**Apache Kafka self-managed (3.75):** Maximum flexibility and truly open-source, but the operational overhead of running Kafka on AKS (broker management, partition rebalancing, JVM tuning) is unjustifiable for a team of 3 engineers already carrying legacy maintenance debt. Scored 3/5 on Ecosystem Fit because Kafka integrates with Fabric via custom connectors, not natively.

**Fivetran (3.35):** Excellent for SaaS-to-warehouse batch ingestion with minimal engineering effort — 300+ pre-built connectors, automatic schema drift handling. The cost model (rows-based pricing) becomes expensive at scale and the 3/5 on Open Standards reflects proprietary connectors. Recommended as a complement for SaaS sources, not a replacement for Event Hubs on transaction streaming.

**Confluent Cloud (3.65):** Better managed experience than self-managed Kafka, but costs 2–3x more than Event Hubs for equivalent throughput on Azure. The premium features (ksqlDB, Kafka Streams) are compelling but redundant given Azure Stream Analytics handles stream processing in this stack.

**→ Selected: Azure Event Hubs (streaming) + Fivetran + Azure Data Factory (batch)**

---

### Processing Layer

The processing layer handles two fundamentally different workloads: stateful real-time stream processing for fraud feature computation (<100ms freshness), and large-scale batch transformation for the dbt/Silver layer pipeline. These are evaluated separately.

#### Real-time Stream Processing

| Option | Scalability | Cost Efficiency | Ecosystem Fit | Talent Pool | Vendor Stability | Open Standards | Security / Compliance | **Weighted Score** |
|---|---|---|---|---|---|---|---|---|
| **Azure Stream Analytics** | 4/5 | 5/5 | 5/5 | 3/5 | 5/5 | 3/5 | 5/5 | **4.25** |
| Apache Flink (on AKS) | 5/5 | 3/5 | 2/5 | 2/5 | 4/5 | 5/5 | 3/5 | **3.35** |
| Fabric Eventstream | 3/5 | 5/5 | 5/5 | 2/5 | 4/5 | 3/5 | 4/5 | **3.65** |
| Spark Structured Streaming | 4/5 | 3/5 | 4/5 | 4/5 | 5/5 | 5/5 | 4/5 | **3.95** |
| Azure Databricks Streaming | 5/5 | 2/5 | 3/5 | 4/5 | 5/5 | 4/5 | 4/5 | **3.60** |

**Scores explained:**

**Azure Stream Analytics (4.25):** Purpose-built managed streaming that integrates natively with Event Hubs and outputs directly to Fabric OneLake, ADX, and Fabric Warehouse. SQL-like query language (SAQL) is accessible to analytics engineers without Scala/Java expertise. Serverless pricing model: ~$0.11/Streaming Unit/hour, auto-scaling. The 3/5 on Talent Pool reflects SAQL being less widely known than SQL or Python — mitigated by the fact that any SQL-proficient engineer can be productive within 2 weeks.

**Spark Structured Streaming (3.95):** Available natively inside Fabric Spark notebooks — no additional infrastructure. Strong for engineers with PySpark experience. Micro-batch architecture (default 10s trigger intervals) is sufficient for most fraud features but may not meet sub-100ms latency requirements for the most time-sensitive signals. Recommended as a secondary option for fraud features where 10s freshness is acceptable.

**Fabric Eventstream (3.65):** Microsoft's newest native streaming product, included in Fabric capacity. GA as of 2024 but less battle-tested than Stream Analytics. The 3/5 on Scalability reflects limited production evidence at 5M+ events/day fintech workloads. Recommended for Phase 2 evaluation — if it matures as expected by Month 14, it could replace Stream Analytics and eliminate the standalone service dependency.

**Apache Flink (3.35):** Unmatched for complex stateful stream processing (exactly-once semantics, large state stores) but requires AKS cluster management, Flink job deployment expertise, and Java/Scala engineering skills. The operational overhead on a small team, combined with poor native Fabric integration, makes it the wrong choice for this stack despite its technical superiority.

**→ Selected: Azure Stream Analytics (primary) + Fabric Spark Structured Streaming (secondary, where 10s latency acceptable)**

#### Batch Processing & Transformation

| Option | Scalability | Cost Efficiency | Ecosystem Fit | Talent Pool | Vendor Stability | Open Standards | Security / Compliance | **Weighted Score** |
|---|---|---|---|---|---|---|---|---|
| **dbt Core on Fabric Spark** | 4/5 | 5/5 | 5/5 | 4/5 | 5/5 | 5/5 | 4/5 | **4.55** |
| Azure Databricks + dbt | 5/5 | 2/5 | 3/5 | 4/5 | 5/5 | 4/5 | 4/5 | **3.65** |
| Fabric Dataflows Gen2 | 3/5 | 5/5 | 5/5 | 3/5 | 4/5 | 2/5 | 4/5 | **3.60** |
| Azure Synapse Pipelines | 3/5 | 3/5 | 4/5 | 3/5 | 4/5 | 3/5 | 4/5 | **3.30** |
| SQLMesh | 4/5 | 4/5 | 3/5 | 2/5 | 3/5 | 5/5 | 3/5 | **3.40** |

**Scores explained:**

**dbt Core on Fabric Spark (4.55):** The strongest combination for analytics engineering at this team size and stack. dbt provides modular SQL transformations, built-in testing, auto-generated documentation, and lineage that feeds directly into Purview. Running on Fabric Spark means it draws from the F64 capacity pool at zero additional compute cost. The 4/5 on Talent Pool reflects the large and growing dbt community — the most in-demand analytics engineering skill in 2024. 5/5 on Open Standards because dbt Core is fully open-source Apache-licensed.

**Fabric Dataflows Gen2 (3.60):** Low-code Power Query-based transformation included in Fabric. Excellent for analyst-authored pipelines that don't warrant full dbt modelling — a useful complementary tool for domain teams who own simple data products. Not recommended as the primary transformation layer because it lacks version control, automated testing, and CI/CD integration that dbt provides.

**Azure Databricks + dbt (3.65):** The best combination for ML-heavy transformation workloads, but adds ~$80–120K/year in Databricks compute costs on top of Fabric. Justified only if the ML engineering workload exceeds what Fabric Spark can handle — flagged as a Phase 3 re-evaluation trigger if ML team grows to 4+ engineers.

**→ Selected: dbt Core on Fabric Spark**

---

### Storage Layer

| Option | Scalability | Cost Efficiency | Ecosystem Fit | Talent Pool | Vendor Stability | Open Standards | Security / Compliance | **Weighted Score** |
|---|---|---|---|---|---|---|---|---|
| **Fabric OneLake + Delta Lake** | 5/5 | 5/5 | 5/5 | 4/5 | 5/5 | 5/5 | 5/5 | **4.90** |
| ADLS Gen2 standalone | 5/5 | 5/5 | 4/5 | 4/5 | 5/5 | 5/5 | 5/5 | **4.70** |
| Azure Synapse Analytics | 4/5 | 3/5 | 4/5 | 3/5 | 4/5 | 3/5 | 4/5 | **3.60** |
| Snowflake | 4/5 | 2/5 | 2/5 | 4/5 | 4/5 | 3/5 | 4/5 | **3.10** |
| Amazon S3 + Delta Lake | 5/5 | 4/5 | 1/5 | 5/5 | 5/5 | 5/5 | 3/5 | **3.60** |
| Apache Iceberg (on Azure) | 5/5 | 4/5 | 3/5 | 2/5 | 4/5 | 5/5 | 4/5 | **3.70** |

**Scores explained:**

**Fabric OneLake + Delta Lake (4.90):** Near-perfect score for this stack. OneLake is a single logical data lake that spans all Fabric workspaces — a Payments domain engineer and a Fraud domain engineer both write to OneLake and read each other's data without copying or moving it. Delta Lake provides ACID transactions, time-travel (critical for point-in-time regulatory reconstruction), schema enforcement, and Z-order indexing for query acceleration. The ADLS Gen2-compatible API means data is readable by any Azure or open-source tool without Fabric dependency. Azure Blob immutability (WORM) satisfies the SOC 2 immutable audit trail requirement. OneLake storage billed at ~$0.023/GB/month — for a 10TB lakehouse, ~$2.8K/year.

**ADLS Gen2 standalone (4.70):** Essentially what OneLake is built on — appropriate if you want full control of storage configuration without the Fabric workspace abstraction. Slightly lower Ecosystem Fit score because it requires manual Fabric integration versus OneLake's native connectivity. Recommended as the fallback if OneLake governance features prove insufficient for the multi-domain data mesh model.

**Snowflake (3.10):** Excellent product with strong talent pool, but a poor fit for this stack. Proprietary storage format (no Delta Lake), no native Fabric integration, and significant cost duplication with Fabric Warehouse at steady state. Would require data to be replicated from OneLake into Snowflake for analytics — adding latency, cost, and lineage complexity. Not recommended.

**Amazon S3 + Delta Lake (3.60):** The right answer on AWS — the wrong answer when 80% of the platform runs on Azure. Scored 1/5 on Ecosystem Fit because cross-cloud data movement for every query introduces latency, egress costs (~$0.08/GB), and compliance complexity around data residency.

**Apache Iceberg (3.70):** A strong open-standard alternative to Delta Lake with better multi-engine support (Flink, Trino, Hive). Scored 3/5 on Ecosystem Fit because Microsoft's Fabric tooling is optimised for Delta Lake — Iceberg support in Fabric is roadmap, not GA as of Q4 2024. Re-evaluate in Phase 3 if multi-engine portability becomes a priority.

**→ Selected: Fabric OneLake + Delta Lake**

---

### Orchestration Layer

| Option | Scalability | Cost Efficiency | Ecosystem Fit | Talent Pool | Vendor Stability | Open Standards | Security / Compliance | **Weighted Score** |
|---|---|---|---|---|---|---|---|---|
| **Fabric Data Pipelines + ADF** | 4/5 | 5/5 | 5/5 | 3/5 | 5/5 | 3/5 | 5/5 | **4.25** |
| Apache Airflow (Astronomer) | 4/5 | 3/5 | 3/5 | 5/5 | 4/5 | 5/5 | 3/5 | **3.75** |
| Azure Managed Airflow (MWAA) | 4/5 | 3/5 | 4/5 | 5/5 | 5/5 | 5/5 | 4/5 | **4.05** |
| Prefect Cloud | 3/5 | 3/5 | 2/5 | 3/5 | 3/5 | 4/5 | 3/5 | **2.95** |
| Dagster Cloud | 4/5 | 3/5 | 2/5 | 3/5 | 3/5 | 5/5 | 3/5 | **3.20** |
| Azure Logic Apps | 2/5 | 4/5 | 5/5 | 3/5 | 5/5 | 2/5 | 5/5 | **3.40** |

**Scores explained:**

**Fabric Data Pipelines + ADF (4.25):** Included in F64 capacity at zero incremental licensing cost. Native Purview lineage integration on every run. Low operational overhead — no Kubernetes, no scheduler infrastructure to maintain. The GUI-based pipeline canvas is less powerful than Airflow DAGs for complex conditional branching, but covers 85% of the orchestration use cases in this platform. ADF handles the heavy-lifting connector integrations (SQL Server CDC, SaaS sources, REST APIs). The 3/5 on Talent Pool reflects the fact that ADF/Fabric Pipelines expertise is less portable across employers than Airflow — a mild retention risk but not a hiring blocker.

**Azure Managed Airflow (4.05):** The best Airflow option if the team has existing Python/Airflow expertise and needs code-first DAG definitions. Microsoft's managed Airflow on Azure (in preview as of Q4 2024) removes Kubernetes management overhead. Scored 4/5 on Ecosystem Fit because Microsoft has published native Airflow operators for Fabric. At ~$30–40K/year additional cost, justifiable if 4+ engineers are writing complex multi-step DAGs regularly.

**Airflow via Astronomer (3.75):** Slightly lower Ecosystem Fit than Azure Managed Airflow because Astronomer runs on AKS and requires more custom integration with Fabric. The talent pool score of 5/5 is Airflow's strongest argument — it is the most widely-known orchestration tool in data engineering and simplifies hiring significantly. Flagged as the preferred alternative if team Airflow expertise is high.

**Prefect Cloud (2.95):** Below the 3.0 threshold on Vendor Stability (early-stage, fundraising-dependent) and poor Ecosystem Fit with Fabric. The developer experience is genuinely superior to Airflow but the risk profile is inappropriate for a regulated fintech platform. Not recommended.

**Dagster Cloud (3.20):** Strong asset-based orchestration model that aligns well with a data mesh approach, and genuinely open-source. However, limited Azure/Fabric-specific integrations and a smaller talent pool than Airflow make it difficult to justify over the native Fabric option at this stage. Re-evaluate in 12–18 months as the ecosystem matures.

**→ Selected: Fabric Data Pipelines + Azure Data Factory (primary). Azure Managed Airflow as a conditional add-on if engineering team exceeds 6 data engineers in Year 2.**

---

### Serving Layer — Real-time OLAP

| Option | Scalability | Cost Efficiency | Ecosystem Fit | Talent Pool | Vendor Stability | Open Standards | Security / Compliance | **Weighted Score** |
|---|---|---|---|---|---|---|---|---|
| **Azure Data Explorer (ADX)** | 5/5 | 4/5 | 5/5 | 3/5 | 5/5 | 3/5 | 5/5 | **4.30** |
| Apache Pinot (on AKS) | 5/5 | 3/5 | 2/5 | 2/5 | 3/5 | 5/5 | 3/5 | **3.25** |
| ClickHouse (Cloud) | 5/5 | 4/5 | 2/5 | 3/5 | 4/5 | 4/5 | 3/5 | **3.55** |
| Apache Druid (on AKS) | 4/5 | 2/5 | 2/5 | 2/5 | 3/5 | 5/5 | 3/5 | **2.90** |
| Fabric Warehouse (SQL endpoint) | 3/5 | 5/5 | 5/5 | 5/5 | 5/5 | 4/5 | 5/5 | **4.20** |

**Scores explained:**

**Azure Data Explorer / Kusto (4.30):** Purpose-built for sub-second analytics on high-volume time-series and event data — exactly the fraud dashboard and real-time risk scoring use case. Ingests directly from Event Hubs with <10s end-to-end latency. Kusto Query Language (KQL) returns results in under 100ms on billions of rows with proper indexing. Native Purview integration, Entra ID RBAC, and Azure Private Endpoint for network isolation. The 3/5 on Talent Pool reflects KQL being less widely known than SQL — mitigated by KQL's similarity to SQL and rapid learning curve (productive within 1–2 weeks for SQL engineers). ~$40K/year at the cluster size required for this workload.

**Fabric Warehouse SQL endpoint (4.20):** The Fabric Warehouse is appropriate for analytical queries where sub-second latency is not required (regulatory reports, complex multi-join analyses). Included in F64 capacity. The 3/5 on Scalability reflects Fabric Warehouse's higher latency profile for fresh streaming data compared to ADX — queries on data <5 minutes old are slower than ADX. Recommended as the primary analytical serving layer for non-time-critical workloads.

**ClickHouse Cloud (3.55):** Technically impressive — open-source OLAP engine with strong throughput at low cost. Scored 2/5 on Ecosystem Fit because no native Azure/Fabric integration exists; data must be copied from OneLake via custom pipelines. Worth monitoring for Year 3+ if ADX costs grow with the ML workload expansion.

**Apache Pinot / Druid on AKS (3.25 / 2.90):** Both require self-managed AKS clusters, ZooKeeper, and specialised operational expertise. Technically capable but the operational overhead is unjustifiable compared to ADX managed service for a team of this size. Both score below 3.0 on Ecosystem Fit for Fabric integration reasons.

**→ Selected: Azure Data Explorer (real-time OLAP, fraud dashboards) + Fabric Warehouse (analytical OLAP, regulatory reports)**

---

### Serving Layer — Self-Service Analytics & BI

| Option | Scalability | Cost Efficiency | Ecosystem Fit | Talent Pool | Vendor Stability | Open Standards | Security / Compliance | **Weighted Score** |
|---|---|---|---|---|---|---|---|---|
| **Power BI via Fabric** | 4/5 | 5/5 | 5/5 | 5/5 | 5/5 | 3/5 | 5/5 | **4.65** |
| Looker | 4/5 | 2/5 | 2/5 | 3/5 | 4/5 | 3/5 | 4/5 | **3.05** |
| Tableau | 4/5 | 2/5 | 3/5 | 5/5 | 4/5 | 2/5 | 3/5 | **3.20** |
| Metabase (OSS) | 3/5 | 5/5 | 2/5 | 3/5 | 3/5 | 5/5 | 3/5 | **3.25** |
| Apache Superset | 3/5 | 5/5 | 2/5 | 2/5 | 3/5 | 5/5 | 3/5 | **3.10** |

**Scores explained:**

**Power BI via Fabric (4.65):** The most decisive score differential in this assessment. At F64 capacity, Power BI viewer access is included for unlimited users — eliminating ~$130K/year in per-user licensing that Looker or Tableau would require for 200+ users. The Power BI semantic model layer (successor to Analysis Services tabular models) provides the equivalent of Looker's LookML: a governed, version-controlled layer of business logic that enforces consistent metric definitions across all reports. Row-level security integrates with Entra ID groups for jurisdiction-scoped access. The 3/5 on Open Standards reflects proprietary .pbix format and XMLA endpoint dependency — mitigated by the fact that semantic model definitions can be exported to TMDL (open format) from Power BI Desktop.

**Looker (3.05):** Industry-leading semantic layer (LookML) and the best choice on AWS or GCP. On a Fabric stack, Looker requires a separate Google Cloud dependency (Looker is GCP-hosted), adds ~$130K/year in licensing for 200 users, and integrates with Fabric Warehouse via JDBC — functional but not native. The 2/5 on Ecosystem Fit is not a reflection of Looker's quality, but of its fit in a Microsoft-native stack.

**Tableau (3.20):** Strongest data visualisation and exploration UX in the market. Scored 2/5 on Open Standards (Tableau extracts are proprietary) and 2/5 on Ecosystem Fit (Salesforce-owned, no Azure-native integration). The $150K+/year licensing for 200 users and absence of a semantic layer equivalent to Power BI's make it difficult to justify in this context.

**→ Selected: Power BI via Fabric (F64 — included in capacity)**

---

### ML Platform

| Option | Scalability | Cost Efficiency | Ecosystem Fit | Talent Pool | Vendor Stability | Open Standards | Security / Compliance | **Weighted Score** |
|---|---|---|---|---|---|---|---|---|
| **Azure Machine Learning** | 4/5 | 4/5 | 5/5 | 4/5 | 5/5 | 4/5 | 5/5 | **4.35** |
| Databricks MLflow | 5/5 | 2/5 | 3/5 | 4/5 | 5/5 | 5/5 | 4/5 | **3.65** |
| Vertex AI (GCP) | 5/5 | 3/5 | 1/5 | 3/5 | 5/5 | 4/5 | 4/5 | **3.15** |
| Amazon SageMaker | 5/5 | 3/5 | 1/5 | 4/5 | 5/5 | 3/5 | 4/5 | **3.15** |
| Custom MLflow (on AKS) | 4/5 | 3/5 | 3/5 | 3/5 | 3/5 | 5/5 | 3/5 | **3.25** |

**Scores explained:**

**Azure Machine Learning (4.35):** Native Azure service with direct integration with OneLake (training data from Delta Lake), Fabric Notebooks, Entra ID, and Purview lineage tracking for model artifacts. Supports the full MLOps lifecycle: experiment tracking, model registry, deployment to managed endpoints, and automated retraining pipelines. The 4/5 on Open Standards reflects that Azure ML uses MLflow as its underlying experiment tracking format — models trained in Azure ML can be served by any MLflow-compatible runtime. ~$60K/year at this scale for training compute and endpoint hosting.

**Databricks MLflow (3.65):** The industry benchmark for ML engineering at scale. Unity Catalog provides the best-in-class ML governance story. However, adding Databricks to a Fabric stack introduces a significant cost layer (~$80–120K/year) and a third-party dependency. Recommended as the upgrade path if the ML team grows to 4+ engineers and Azure ML's feature set becomes limiting.

**Vertex AI / SageMaker (3.15 each):** Both score 1/5 on Ecosystem Fit — cross-cloud ML serving with training data on Azure OneLake creates egress costs, latency, and data residency compliance complexity. Not appropriate for this stack.

**→ Selected: Azure Machine Learning + Tecton (feature store)**

---

## Recommendations

### Selected Stack

| Layer | Selected Technology | Score | Annual Cost | Runner-Up |
|---|---|---|---|---|
| Ingestion — Streaming | Azure Event Hubs Premium (4 PUs) | 4.60 | ~$28K | Confluent Cloud |
| Ingestion — Batch | Fivetran + Azure Data Factory | 3.95 | ~$30K | Airbyte |
| Processing — Real-time | Azure Stream Analytics | 4.25 | ~$15K | Fabric Eventstream |
| Processing — Batch | dbt Core on Fabric Spark | 4.55 | ~$0 (in Fabric) | Fabric Dataflows Gen2 |
| Storage | Fabric OneLake + Delta Lake | 4.90 | ~$3K (storage only) | ADLS Gen2 standalone |
| Orchestration | Fabric Data Pipelines + ADF | 4.25 | ~$0 (in Fabric) | Azure Managed Airflow |
| Serving — Real-time OLAP | Azure Data Explorer (ADX) | 4.30 | ~$40K | ClickHouse Cloud |
| Serving — Analytical OLAP | Fabric Warehouse | 4.20 | ~$0 (in Fabric) | Azure Synapse Analytics |
| Serving — BI | Power BI via Fabric (F64) | 4.65 | ~$0 (in Fabric) | Looker |
| ML Platform | Azure Machine Learning | 4.35 | ~$60K | Databricks MLflow |
| Feature Store | Tecton on Azure | — | ~$30K | Azure ML Feature Store |
| Governance | Microsoft Purview | — | ~$12K | Collibra |
| Security | Azure Key Vault + Entra ID P1 | — | ~$8K | HashiCorp Vault |
| Data Quality | Monte Carlo + dbt tests | — | ~$24K | Great Expectations |
| IaC / CI/CD | Terraform + Azure DevOps | — | ~$6K | Pulumi |
| Fabric Capacity | Microsoft Fabric F64 (1-yr reserved) | 4.10 | ~$50K | Fabric F128 |
| **Total steady-state** | | | **~$306K/year** | |

### Justification

Microsoft Fabric F64 scores highest across the evaluation because bundling Power BI, Spark, Warehouse, and Pipelines into a single capacity unit eliminates ~$548K/year in per-service costs compared to an equivalent AWS component stack. Azure Event Hubs was selected over self-managed Kafka because its Kafka-compatible API removes producer code migration risk while its managed service model is sustainable for a 3-engineer team carrying legacy maintenance debt. dbt Core on Fabric Spark scored 4.55 — the highest of any processing option — because it is open-source, version-controlled, natively integrated with Purview lineage, and draws from the F64 capacity pool at zero additional compute cost. Azure Data Explorer was chosen for real-time OLAP over Pinot and ClickHouse because it is the only option that scores 5/5 on both Ecosystem Fit and Security/Compliance, with native Event Hubs ingest and Purview integration out of the box. The full stack delivers ~$306K/year in steady-state infrastructure cost against a current $15M spend — a 98% reduction — while satisfying every technical and regulatory requirement for the 3-year growth plan.

---

### Migration Considerations

Migrating from the legacy on-premises SQL Server + ad-hoc Spark stack to the target Fabric-based architecture is the highest-risk delivery phase. The following principles and workload plans govern the migration approach.

#### Migration Principles

1. **No big-bang cutovers** — every source system follows a parallel-run pattern with dual-write or dual-read before the legacy system is decommissioned. The new platform must prove output parity before the old one is turned off.
2. **Historical data migration before streaming cutover** — 3 years of historical transaction data must be available in Bronze OneLake before the live transaction stream is redirected from SQL Server inserts.
3. **Business continuity is non-negotiable** — SQL Server remains operational for legacy reporting consumers until every report and every consumer has a validated Fabric alternative with confirmed data parity.
4. **Data parity validation is a gate, not a checkbox** — every migrated dataset runs parallel reconciliation checks (row counts, key metrics, statistical distributions, spot-checks on critical fields) for a minimum of 30 days before sign-off. Discrepancies >0.01% on financial figures block cutover.

#### Migration Workload Plan

| Migration Workload | Approach | Risk Level | Estimated Effort | Phase |
|-------------------|---------|------------|-----------------|-------|
| SQL Server DW historical tables → Fabric OneLake Bronze | Full load via Azure Database Migration Service (DMS); Delta Lake format; 3-year history first, then incremental daily loads via CDC | High | 3 months | Phase 1 |
| SQL Server live transaction inserts → Event Hubs stream | Deploy SQL Server CDC connector; route real-time inserts to Event Hubs; parallel-run for 60 days before disabling SQL writes | High | 2 months | Phase 1–2 |
| Ad-hoc Spark jobs → dbt models on Fabric Spark | Catalogue all Spark scripts; rewrite as dbt SQL models; validate output parity in Fabric sandbox before promoting to Silver | Medium | 2 months | Phase 1 |
| Manual ETL scripts (SQL Agent + Python) → Fabric Data Pipelines + ADF | Inventory all scheduled jobs; prioritise by business criticality (Tier 0 first); migrate top 20 in Phase 1, remainder in Phase 2 | Medium | 2 months | Phase 1–2 |
| Manual CSV / Excel drops → Automated ADF ingestion | Replace manual drops with SFTP-triggered or API-based ADF pipelines; external feeds via ADF REST connector | Low | 1 month | Phase 1 |
| On-premises SQL Server → Azure SQL VM (interim) | Lift-and-shift SQL Server to Azure VM to eliminate on-premises hardware dependency while Fabric migration completes | Low | 3 weeks | Phase 1 (Month 1) |
| Ad-hoc Power BI / Excel reports → Power BI semantic layer | Audit existing reports; rebuild critical reports on Power BI semantic models; validate metric parity; retire legacy reports with business sign-off | Medium | Ongoing Phase 1–3 | Phase 1–3 |

#### Key Migration Risks

| Risk | Mitigation |
|------|-----------|
| SQL Server CDC enabling disrupts production transaction throughput | Enable CDC during off-peak window; benchmark I/O impact in staging; confirm with DBA before production |
| dbt-fabric adapter bugs causing Silver layer output differences from Spark scripts | Run both systems in parallel for 30 days; use reconciliation dbt tests comparing key metrics at row level |
| Business report consumers resistant to Power BI migration | Engage analysts early (Phase 1 Month 2); co-develop new reports; maintain read-only SQL Server access for 90 days post-cutover as safety net |
| Historical data volume causing Fabric OneLake ingest timeouts | Use Azure Data Factory parallelised copy activities with partition pruning; limit to 3-year window initially; archive older data to cold storage tier |

---

### Risk Factors

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Fabric Eventstream immaturity for fintech-scale streaming | Medium | Medium | Stream Analytics is primary; Eventstream only evaluated as Phase 2 consolidation candidate |
| KQL / ADX talent scarcity | Medium | Low | KQL is SQL-adjacent; engineers productive within 2 weeks. Only 1–2 team members need KQL depth |
| dbt-fabric adapter limitations (early-stage as of Q4 2024) | Low | Medium | Validate full dbt test suite in sandbox before production; fallback to dbt-synapse adapter |
| Tecton usage-based pricing growth with fraud model scale | Low | Medium | Negotiate annual cap at contract signing; evaluate Azure ML Feature Store in Phase 3 |
| Power BI semantic model bypass by business users | Medium | High | Analytics Engineers only publish to production workspaces; business users are Viewer-only |
| APAC data residency requiring dedicated regional capacity | Medium | Medium | Legal review per jurisdiction before Phase 2; budget ~$25K/year for regional Fabric F32 if needed |

---

*Technology Assessment | Data Engineering Office | Q4 2024 | Owner: Data Engineering Tech Lead | Next review: Month 10*