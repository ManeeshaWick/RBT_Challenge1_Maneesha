# Vendor Analysis Report

## Decision 1: Cloud Data Platform

### Options

**Option 1 — Microsoft Fabric (Recommended)**
Microsoft's unified analytics platform combining OneLake storage, Spark compute, a SQL warehouse, real-time pipelines, and Power BI under a single Capacity Unit billing model. Fabric F64 at ~$50K/year includes Power BI for unlimited viewers — eliminating separate BI licensing entirely. OneLake stores data in open Delta Lake format, avoiding proprietary lock-in at the storage layer. Native integration with Purview, Entra ID, and Azure Key Vault satisfies SOC 2, GDPR, and PCI-DSS requirements without third-party tooling. As of 2024, Fabric is GA but newer than equivalent AWS/Databricks offerings — production maturity is growing rapidly but is less battle-tested at extreme scale.

**Option 2 — Databricks on Azure**
The industry benchmark for large-scale data + ML workloads. Databricks Unity Catalog provides best-in-class governance, Delta Lake is its native format, and MLflow + Mosaic ML give it the strongest end-to-end ML story of any option. Real-time support via Structured Streaming is mature. The trade-off: Databricks is significantly more expensive at scale, requires separate Power BI licensing for 200+ users (~$130K/year), and introduces a third-party dependency layer between your data and Azure's native security fabric. Talent is widely available but commands a premium salary.

**Option 3 — AWS (Redshift + EMR + MSK)**
The original architecture considered in v1.0 of the platform strategy. Mature, battle-tested, and deeply modular — every component (MSK, EMR, Redshift Serverless, SageMaker) can be right-sized independently. The trade-off is the opposite of Fabric: maximum flexibility, maximum operational complexity. Running 6+ discrete managed services requires more engineering overhead, no bundled BI licensing (Looker adds ~$130K/year), and no existing Microsoft ecosystem synergy. At your transaction volume AWS is well within comfort zone, but the total cost of ownership is ~$548K/year higher than Fabric at steady state.

### Evaluation Matrix

| Criterion | Weight | Microsoft Fabric | Databricks on Azure | AWS Component Stack |
|---|---|---|---|---|
| Real-time processing | 20% | 3/5 | 5/5 | 4/5 |
| Cost at scale | 20% | 5/5 | 2/5 | 3/5 |
| ML integration | 15% | 3/5 | 5/5 | 4/5 |
| Governance & compliance tools | 15% | 5/5 | 4/5 | 3/5 |
| Talent availability | 15% | 4/5 | 4/5 | 5/5 |
| Ecosystem & integration | 15% | 5/5 | 3/5 | 3/5 |
| **Weighted total** | **100%** | **4.10/5** | **3.75/5** | **3.55/5** |

*Weighted totals: Fabric = (3×0.20)+(5×0.20)+(3×0.15)+(5×0.15)+(4×0.15)+(5×0.15) = 4.10 | Databricks = (5×0.20)+(2×0.20)+(5×0.15)+(4×0.15)+(4×0.15)+(3×0.15) = 3.75 | AWS = (4×0.20)+(3×0.20)+(4×0.15)+(3×0.15)+(5×0.15)+(3×0.15) = 3.55*

### Recommendation

**Microsoft Fabric (F64, 1-year reserved from Month 3)**

Fabric wins primarily on cost and governance integration — the two highest-impact criteria for a fintech company with no existing Microsoft estate and a $5M annual budget constraint. The $548K/year infrastructure saving over AWS, combined with eliminating $130K/year in Looker/Power BI licensing, funds nearly an additional engineer annually. Purview's native integration with OneLake provides automated PII lineage and classification that would require significant custom engineering to replicate in the AWS stack.

The real-time processing score of 3/5 is the honest weakness. Fabric Eventstream is GA but less mature than Databricks Structured Streaming or AWS Flink for complex stateful fraud feature computation. This is mitigated architecturally: Azure Event Hubs (kept as a standalone service, Kafka-compatible) and Azure Stream Analytics handle the streaming layer independently of Fabric, with Fabric consuming the processed results. This hybrid keeps Fabric's cost advantage while not betting the fraud platform on its newest and least-proven capability.

Databricks is the correct answer if ML workloads become the primary platform driver in Year 3+. If the fraud model programme expands to 10+ production models requiring advanced MLflow features, champion-challenger at scale, or GPU training clusters, a Databricks layer on top of Fabric OneLake (reading the same Delta files) is a viable evolution path that doesn't require re-platforming.

**Conditions for revisiting this decision:** Fabric capacity utilisation consistently exceeds 85% at F128 (signals workload outgrown the bundled model), or ML team grows beyond 3 engineers requiring Databricks-native MLOps features.

---

## Decision 2: Orchestration Platform

### Options

**Option 1 — Fabric Data Pipelines + Azure Data Factory (Recommended)**
Microsoft's native orchestration layer, fully integrated with Fabric workspaces, OneLake, and Event Hubs. Fabric Data Pipelines provide a managed, low-code pipeline canvas that is included in the Fabric capacity cost — no additional licensing. ADF handles complex dependency graphs, incremental loads, and SaaS connector integrations (complementing Fivetran for edge cases). Native Purview integration means every pipeline run automatically registers lineage. The trade-off: less code-first than Airflow; complex Python-based transformation logic requires Fabric Notebooks rather than native Airflow operators.

**Option 2 — Apache Airflow (Azure Managed — MWAA or Astronomer)**
The industry standard for data orchestration. DAG-as-code (Python) gives maximum flexibility, and a vast provider ecosystem covers every source system. Airflow's directed acyclic graph model handles complex dependency chains elegantly. It is also the most operationally demanding option: even managed Airflow (Astronomer on Azure) requires Kubernetes infrastructure management and adds ~$30–50K/year in licensing/compute. The talent pool is deep and the community is large — a meaningful advantage when hiring in Year 2+. No native Fabric or Purview integration; lineage requires custom OpenLineage instrumentation.

**Option 3 — Prefect (Cloud)**
A modern, Python-native orchestrator with a superior developer experience to Airflow and lower operational overhead. Prefect Cloud handles the control plane; your compute runs in your Azure environment. Strong observability out of the box. The limitation: smaller community than Airflow, fewer pre-built integrations, and no native Fabric/Azure integration. Best suited to teams with strong Python engineering culture who find Airflow's complexity a productivity drag. At $0.50/task run pricing, costs can surprise at high-frequency pipeline schedules (5M daily transactions = many task runs).

### Evaluation Matrix

| Criterion | Weight | Fabric Pipelines + ADF | Apache Airflow (Managed) | Prefect Cloud |
|---|---|---|---|---|
| Integration with Fabric/Azure | 25% | 5/5 | 3/5 | 2/5 |
| Operational complexity | 20% | 5/5 | 2/5 | 4/5 |
| Cost | 20% | 5/5 | 3/5 | 3/5 |
| Developer experience | 15% | 3/5 | 4/5 | 5/5 |
| Community & talent | 10% | 3/5 | 5/5 | 3/5 |
| Observability & lineage | 10% | 4/5 | 3/5 | 4/5 |
| **Weighted total** | **100%** | **4.35/5** | **3.15/5** | **3.35/5** |

### Recommendation

**Fabric Data Pipelines + Azure Data Factory**

For a team of 3 existing engineers modernising a platform while maintaining legacy operations, operational simplicity is not a nice-to-have — it is a survival requirement. Fabric Pipelines are included in the F64 capacity (zero additional cost), natively register lineage in Purview without instrumentation, and integrate with OneLake without credential management overhead. ADF covers the SaaS connector and complex dependency scenarios that Fabric Pipelines alone cannot handle.

The critical concession: for teams with strong Python/Airflow experience who want code-first pipeline definitions, introduce **Airflow in a limited capacity for the most complex DAGs only** (e.g., multi-step fraud feature computation with conditional branching). Astronomer on Azure at ~$25K/year is justifiable if more than 3 engineers are writing pipelines regularly. Do not adopt Airflow for simple ingestion pipelines where Fabric Pipelines handles the job for free.

Prefect is not recommended at this stage. The absence of native Azure/Fabric integration and the task-run pricing model create unnecessary cost risk for a high-frequency transaction platform.

**Revisit trigger:** If the analytics engineering team grows to 4+ members writing complex Python DAGs, the productivity cost of Fabric Pipelines' low-code model may outweigh its cost advantage. Re-evaluate Airflow at the Phase 2 go/no-go checkpoint.

---

## Decision 3: Data Quality Framework

### Options

**Option 1 — Monte Carlo (Recommended)**
A SaaS data observability platform that automatically learns the statistical profile of your data (volume, freshness, distribution, schema) and alerts on anomalies without requiring manual test authoring. Particularly powerful for detecting silent pipeline failures — the exact failure mode that plagues the current stack. Native integration with Fabric, dbt, and Purview. Pricing is based on monitored assets (~$20–30K/year at your scale). The trade-off: Monte Carlo is an observability layer, not a test framework — it works alongside dbt tests, not instead of them. Cannot enforce schema contracts or run pre-load validation checks.

**Option 2 — Great Expectations (OSS + GX Cloud)**
The industry standard for code-defined data quality. Expectations (assertions about data) are written in Python, version-controlled, and run as part of pipeline CI/CD. GX Cloud adds a managed control plane with a UI, collaboration features, and alerting (~$15–20K/year). Best-in-class for pre-load validation and enforcing data contracts at pipeline boundaries. The trade-off: requires significant upfront authoring time (each table needs manual expectation suites), no anomaly detection, and no out-of-the-box Fabric integration — requires custom runner implementation.

**Option 3 — dbt Tests + Native Fabric DQ (Built-in only)**
dbt's built-in test framework (not_null, unique, accepted_values, relationships) catches a meaningful subset of data quality issues at zero incremental cost. Fabric also provides basic row-count and freshness monitoring natively. This is the lowest-cost option and appropriate for Phase 1 while the platform is being built. The limitation: dbt tests only run at transformation time (not on raw ingested data), have no anomaly detection, and produce no observability dashboard. This option is a starting point, not a destination.

### Evaluation Matrix

| Criterion | Weight | Monte Carlo | Great Expectations (GX Cloud) | dbt Tests + Fabric Native |
|---|---|---|---|---|
| Anomaly detection (no authoring) | 25% | 5/5 | 1/5 | 1/5 |
| Pre-load schema validation | 20% | 2/5 | 5/5 | 4/5 |
| Fabric / dbt integration | 20% | 5/5 | 3/5 | 5/5 |
| Time to value | 15% | 5/5 | 2/5 | 5/5 |
| Cost | 10% | 3/5 | 4/5 | 5/5 |
| Observability & alerting UI | 10% | 5/5 | 4/5 | 2/5 |
| **Weighted total** | **100%** | **4.10/5** | **2.90/5** | **3.25/5** |

### Recommendation

**Monte Carlo — with dbt tests as a complementary layer**

These two are not competing choices — they operate at different points in the pipeline and should be used together. The recommended approach:

- **dbt tests** (free): enforce schema contracts and business rule assertions at transformation time (Silver and Gold layers). Required for all production dbt models regardless of Monte Carlo adoption.
- **Monte Carlo** (~$24K/year): provides automated anomaly detection on raw ingested data (Bronze layer) and freshness/volume monitoring across all layers. Catches issues that dbt tests cannot — e.g., a payment processor silently sending 40% fewer events than normal, with all remaining events individually valid.

Great Expectations is the right choice if your team has strong Python engineering capacity and wants to version-control data contracts as code from day one. However, the authoring overhead for 40+ pipeline migrations in Phase 1 makes it a productivity risk. It can be introduced in Phase 3 for the most critical pipelines (PCI-DSS card data flows) where contract precision is regulatory-grade rather than operational.

**Phase rollout:** Use dbt tests only in Phase 1 (zero additional cost, immediate value). Introduce Monte Carlo at Phase 2 kickoff when the Silver layer has stabilised and there are enough monitored assets to justify the subscription. Evaluate GX Cloud for regulated data pipelines in Phase 3.

---

## Summary Matrix

| Decision | Selected Option | Runner-Up | Annual Cost | 3-Year Cost | Adoption Timeline |
|---|---|---|---|---|---|
| Cloud Data Platform | **Microsoft Fabric F64** | Databricks on Azure | ~$50K (capacity only) | ~$150K | Phase 1, Month 1 — PAYG; Month 3 — reserved |
| Orchestration Platform | **Fabric Pipelines + ADF** | Apache Airflow (Astronomer) | ~$0 (included in Fabric) | ~$0 | Phase 1, Month 2 — first pipelines |
| Data Quality Framework | **Monte Carlo + dbt tests** | Great Expectations | ~$24K (Monte Carlo) | ~$72K | dbt: Phase 1 Month 1 / Monte Carlo: Phase 2 Month 11 |
| **Total (decisions 1–3)** | | | **~$74K/year** | **~$222K** | |

### Key Decision Dependencies

```
Fabric F64 selection
    ├── Enables: Fabric Pipelines at zero incremental cost  →  ADF only for edge cases
    ├── Enables: Power BI for 200+ users at zero incremental cost
    ├── Enables: OneLake as unified storage (Bronze / Silver / Gold)
    └── Requires: Event Hubs + ADX kept as standalone services for real-time layer

Monte Carlo adoption (Phase 2)
    ├── Depends on: Silver layer stabilised (end of Phase 1)
    ├── Complements: dbt tests (not a replacement)
    └── Feeds into: Purview DQ scores on data product catalog entries
```

### Decisions Deferred to Phase 2

| Decision | Options to Evaluate | Decision Deadline |
|---|---|---|
| Feature Store | Tecton vs. Azure ML Feature Store (GA roadmap) | Month 10 (Phase 1 close) |
| Streaming maturity | Fabric Eventstream vs. retain Azure Stream Analytics long-term | Month 14 |
| ML Ops tooling | Azure ML only vs. introduce MLflow layer | Month 14 |

---