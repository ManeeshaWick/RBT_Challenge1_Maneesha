# Data Platform Roadmap: 2026–2029

## Strategic Objectives

1. Modernise data infrastructure for real-time capabilities — eliminate 24–48 hour latency, achieve sub-minute Tier 0 pipelines
2. Enable self-service analytics organisation-wide — 200+ active Power BI users, <4 hours to answer a new business question
3. Build a production ML/AI platform — fraud detection model in production, feature store operational, MLOps lifecycle automated
4. Achieve regulatory compliance across all jurisdictions — SOC 2 Type II, GDPR, PCI-DSS across 3 new regions by end of 2027

---

## Roadmap Overview

### Phase 1: Foundation (Q1–Q2 2026)
**Theme:** Cloud Migration and Core Platform

**Objective:** Establish the cloud-native data lake foundation, migrate critical data sources, validate streaming capability, and deploy the data catalog — making the new platform the system of record for all new data workloads.

| Initiative | Description | Dependencies | Team Size | Investment |
|------------|-------------|--------------|-----------|------------|
| Microsoft Fabric F64 provisioning | Provision Fabric capacity, configure OneLake workspaces (Bronze/Silver/Gold), set up Entra ID RBAC and Purview connectivity | None | 2 | $50K |
| Cloud data lake setup | Migrate top 80% of SQL Server tables to Fabric OneLake (Bronze layer) via Azure DMS; implement Delta Lake table format and Z-order indexing | Fabric provisioned | 2 | $200K |
| Streaming ingestion POC | Deploy Azure Event Hubs Premium (4 PUs); route live transaction events to Bronze; validate Kafka-compatible producer integration | Cloud lake | 2 | $150K |
| Data catalog deployment | Deploy Microsoft Purview; register all Tier 1 datasets; configure automated PII classification scans; set initial data ownership | None | 1 | $100K |
| dbt Core foundation | Install dbt-fabric adapter; implement Bronze → Silver transformation models for top 5 critical domains; establish CI/CD via Azure DevOps | Cloud lake | 2 | $75K |
| Legacy ETL migration (Batch) | Catalogue all manual ETL scripts; migrate top 20 pipelines to Azure Data Factory; decommission equivalent SQL Agent jobs | Cloud lake | 2 | $75K |
| Observability baseline | Configure Azure Monitor alerts, Fabric capacity dashboards, and pipeline failure alerting via Teams/email | Fabric provisioned | 1 | $25K |

**Phase 1 Total Investment: ~$675K**

**Exit Criteria:**
- [ ] Fabric OneLake operational with 80% of SQL Server data sources migrated to Bronze layer
- [ ] Streaming POC processing 1M+ events/day with p99 latency <5 seconds end-to-end
- [ ] Microsoft Purview data catalog indexing 100% of Tier 1 datasets with PII classification active
- [ ] dbt Silver layer models live for top 5 domains; all models passing CI/CD test suite
- [ ] 20 legacy ETL pipelines migrated to Azure Data Factory; no missed SLAs during migration
- [ ] Zero undetected pipeline failures — all failures alerting within 15 minutes of occurrence
- [ ] SQL Server remains operational in parallel-run mode for historical reporting continuity

---

### Phase 2: Real-Time & Governance (Q3–Q4 2026)
**Theme:** Real-Time Processing and Compliance

**Objective:** Deploy the production fraud feature pipeline, establish the full governance and compliance framework for multi-jurisdiction operations, extend the Silver layer to full coverage, and onboard the first wave of self-service analytics users.

| Initiative | Description | Dependencies | Team Size | Investment |
|------------|-------------|--------------|-----------|------------|
| Fraud feature pipeline (production) | Deploy Azure Stream Analytics for real-time fraud feature computation; <100ms feature freshness; exactly-once semantics via Event Hubs checkpointing | Phase 1 streaming POC validated | 3 | $150K |
| Azure Data Explorer (ADX) deployment | Provision ADX cluster; configure Event Hubs direct ingest; build fraud KPI dashboards in KQL; validate <5s query latency on 30-day transaction window | Streaming pipeline live | 2 | $75K |
| Full Silver layer coverage | Extend dbt models to all remaining source domains; implement cross-domain entity resolution (customer, account, transaction deduplication) | Phase 1 dbt foundation | 2 | $100K |
| PCI-DSS tokenisation pipeline | Deploy Azure Key Vault Token Vault in isolated VNet; implement PAN tokenisation at Bronze ingestion boundary; audit trail via Purview | Cloud lake, Purview | 2 | $75K |
| GDPR data residency tagging | Enforce jurisdiction metadata tagging on all ingested events; configure Purview data residency policies; legal review per jurisdiction | Purview catalog | 1 | $50K |
| Power BI semantic layer (Wave 1) | Build governed Power BI semantic models for Payments, Fraud, and Finance domains; configure row-level security via Entra ID groups; onboard 50 business users | Silver layer | 2 | $75K |
| Monte Carlo DQ deployment | Deploy Monte Carlo; configure anomaly detection on all Silver layer datasets; integrate DQ scores into Purview catalog entries | Silver layer stabilised | 1 | $50K |
| SOC 2 Type II audit preparation | Engage external auditor; implement audit log pipeline (all access events to immutable Bronze audit table); document controls | PCI tokenisation, GDPR tagging | 1 | $75K |

**Phase 2 Total Investment: ~$650K**

**Exit Criteria:**
- [ ] Real-time fraud feature pipeline processing 5M events/day with <100ms feature freshness
- [ ] ADX fraud dashboard operational with <5s end-to-end query latency
- [ ] 100% of PCI-scoped datasets tokenised; no raw PANs stored past Bronze boundary
- [ ] GDPR jurisdiction tags applied to 100% of EU-originating data assets in Purview
- [ ] Power BI semantic layer live for 3 domains; 50+ active business users onboarded
- [ ] Monte Carlo monitoring 100% of Silver layer datasets; DQ scores published in catalog
- [ ] SOC 2 Type II audit evidence collection complete; no critical control gaps

---

### Phase 3: Self-Service & ML (Q1–Q2 2027)
**Theme:** Democratisation and Intelligence

**Objective:** Scale self-service analytics to 200+ users, deploy the production fraud detection ML model, establish the full MLOps lifecycle, and enable the domain data engineering model for federated data product ownership.

| Initiative | Description | Dependencies | Team Size | Investment |
|------------|-------------|--------------|-----------|------------|
| Fraud detection model v1 (production) | Train and deploy fraud classification model on Azure ML; integrate Tecton feature store for online (<10ms) and offline serving; deploy to Azure ML managed endpoint | Phase 2 fraud features, Tecton | 3 | $150K |
| Tecton feature store deployment | Provision Tecton on Azure; migrate fraud feature definitions from Stream Analytics output to Tecton feature groups; validate online/offline parity | ADX, Azure ML | 2 | $75K |
| Azure ML MLOps pipeline | Implement automated retraining triggers (data drift detection); champion-challenger A/B deployment; model performance monitoring dashboard | Fraud model v1 | 2 | $75K |
| Self-service analytics expansion (Wave 2) | Extend Power BI semantic models to all 8 business domains; self-service report authoring training for analysts; onboard 200+ users | Phase 2 semantic layer | 2 | $75K |
| Gold layer data products | Publish certified Gold layer data products for Payments, Fraud, Customer, and Compliance domains; SLA contracts in Purview catalog | Full Silver coverage | 2 | $100K |
| Domain data engineering enablement | Onboard first domain data engineers in Payments and Fraud domains; transfer domain model ownership; document data product publishing standards | Gold layer, governance framework | 1 | $50K |
| Monte Carlo Gold layer coverage | Extend Monte Carlo monitoring to Gold layer and Power BI semantic model refresh freshness; configure SLA-breach alerting | Gold layer live | 1 | $25K |
| dbt test coverage expansion | Achieve 100% dbt test coverage on all production Silver and Gold models; implement cross-domain referential integrity tests | Full Silver/Gold coverage | 1 | $25K |

**Phase 3 Total Investment: ~$575K**

**Exit Criteria:**
- [ ] Fraud detection model v1 live in production: <100ms inference latency, >85% precision at 90% recall threshold
- [ ] Tecton feature store serving online features at <10ms p99; offline training datasets available for all fraud features
- [ ] 200+ active Power BI users across all business domains; monthly active user rate >70%
- [ ] Certified Gold layer data products published for all 4 core domains with SLA contracts
- [ ] Domain data engineers owning Payments and Fraud domain models independently
- [ ] Monte Carlo DQ coverage: 100% of Silver and Gold datasets; silent failure rate <0.1%
- [ ] Automated model retraining pipeline tested and validated (data drift trigger functional)

---

### Phase 4: Scale & Optimise (Q3–Q4 2027)
**Theme:** Multi-Region Expansion and Platform Optimisation**Objective:** Extend the platform to 3 new regulatory jurisdictions with full data residency compliance, optimise platform cost and performance for 10x growth, advance the ML programme to multi-model production, and validate the architecture against the 50M transaction/day scale target.

| Initiative | Description | Dependencies | Team Size | Investment |
|------------|-------------|--------------|-----------|------------|
| Multi-region deployment (Jurisdiction 1) | Provision dedicated Fabric F32 capacity in target region; configure jurisdiction-routing via Event Hubs namespace; validate data residency with legal | Legal sign-off, jurisdiction-tagging from Phase 2 | 3 | $100K |
| Multi-region deployment (Jurisdictions 2 & 3) | Replicate jurisdiction 1 pattern; automate region provisioning via Terraform modules; cross-region lineage in Purview | Jurisdiction 1 complete | 3 | $100K |
| Scale validation (50M transactions/day) | Load test all Tier 0 and Tier 1 pipelines at 10x current volume; identify bottlenecks; right-size Event Hubs PUs and Fabric capacity | All phases complete | 2 | $75K |
| Platform cost optimisation | Implement Fabric auto-pause for non-critical workloads; negotiate 3-year reserved capacity; right-size ADX cluster; review Tecton usage | Scale validation complete | 2 | $50K |
| Fraud model v2 + champion-challenger | Train fraud model v2 with 18 months of production data; run champion-challenger split; promote winner via automated pipeline | MLOps pipeline, 12 months model data | 2 | $100K |
| Advanced data mesh (all domains) | Onboard domain data engineers for Customer and Compliance domains; full federated data product model operational | Phase 3 domain enablement | 2 | $75K |
| Platform 2028–2030 roadmap | Architecture review: evaluate Fabric Eventstream maturity (vs retain Stream Analytics); evaluate Iceberg adoption; evaluate Dagster; document 3-year forward roadmap | All phases complete | 1 | $25K |

**Phase 4 Total Investment: ~$525K**

**Exit Criteria:**
- [ ] Platform operational and compliant in all 3 new regulatory jurisdictions with data residency validated by legal
- [ ] Scale validation complete: architecture confirmed to support 50M daily transactions without re-architecture
- [ ] Total steady-state infrastructure spend at or below $400K/year
- [ ] Fraud model v2 deployed via champion-challenger; performance uplift over v1 documented
- [ ] Full data mesh model operational: all 4 domains have federated data engineers and certified data products
- [ ] 2028–2030 platform roadmap drafted and reviewed with VP of Engineering

---

## Dependencies and Risks

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| Legacy SQL Server migration complexity exceeds estimates | High | High | Parallel-run dual-write for 60 days minimum; Azure DMS for CDC; SQL Server remains operational for legacy reports until every consumer has a validated Fabric alternative |
| Fabric Eventstream maturity insufficient for fintech-scale fraud workloads | Medium | High | Azure Stream Analytics is primary; Eventstream only evaluated as Phase 2 consolidation candidate — no production dependency in Phase 1 |
| Regulatory approval delays for new jurisdictions (Phase 4) | Medium | High | Engage legal counsel per jurisdiction by Q2 2026; treat regulatory sign-off as a Phase 4 gating dependency, not a parallel workstream |
| Hiring 4 qualified data engineers per year in competitive market | High | Medium | Begin recruiting Q4 2025; partner with Azure-specialist agencies; offer Fabric/dbt training as hiring incentive; consider nearshore contractors as bridge |
| dbt-fabric adapter instability (early-stage as of Q4 2024) | Low | Medium | Full test suite validation in sandbox before production use; fallback to dbt-synapse adapter; monitor GitHub issues and contribute upstream |
| KQL talent scarcity for ADX operations | Medium | Low | Internal KQL training programme (SQL engineers productive within 2 weeks); only 2 team members need deep KQL expertise; mitigated by SQL similarity |
| Tecton feature store pricing growth with fraud model scale | Low | Medium | Negotiate annual usage cap at contract signing; evaluate Azure ML Feature Store GA as alternative at Phase 3 go/no-go checkpoint |
| Business continuity disruption during SQL Server cutover | High | High | Blue-green migration strategy: new platform serves new data; SQL Server serves historical reports; no hard cutover until 100% consumer validation complete |
| Multi-region data residency compliance complexity (GDPR/PDPA/LGPD) | Medium | High | Jurisdiction metadata tagging implemented in Phase 1; legal review per jurisdiction before any regional Event Hubs namespace goes live |
| Power BI semantic model governance bypass by business users | Medium | High | Viewer-only access for all business users in production workspaces; Analytics Engineers are sole publishers; monitored via Fabric audit logs |
| Fabric capacity over-utilisation at F64 headroom | Low | Medium | Capacity utilisation alerts configured at 75% threshold; Fabric F128 upgrade path evaluated if sustained utilisation exceeds 85% for 30+ days |

---

## Resource Plan

### Team Growth Trajectory

| Period | Event | Cumulative FTE |
|--------|-------|----------------|
| Q1 2026 (Phase 1 start) | Baseline: 3 DE + 2 Analysts + 1 Data Scientist | 6 FTE |
| Q2 2026 | Hire: Analytics Engineer (dbt, Power BI semantic layer) | 7 FTE |
| Q3 2026 | Hire: Data Quality Engineer (Monte Carlo, DQ SLAs) | 8 FTE |
| Q1 2027 | Hire: ML Engineer (Azure ML, Tecton, MLOps) | 9 FTE |
| Q2 2027 | Hire: Data Governance Analyst (Purview, GDPR/PCI compliance) | 10 FTE |
| Q3–Q4 2027 | Domain DE hires: Payments + Fraud domain embed (Phase 3 milestone) | 12 FTE |
| 2028 | Domain DE hires: Customer + Compliance domain embed | 14 FTE |

*Hiring constraint: max 4 new data engineers per year. All Phase 1–2 deliverables scoped within the existing 3-engineer team + 1 hire.*

### Skills Requirements

| Skill | Current Proficiency | Required Proficiency | Path |
|-------|--------------------|--------------------|------|
| Microsoft Fabric (Spark, Warehouse, Pipelines) | None | Expert | 3-month internal training + Fabric Analytics Engineer DP-600 cert |
| dbt Core (SQL transformations, testing, documentation) | None | Proficient | 6-week self-paced + dbt Fundamentals certification |
| Azure Event Hubs + Stream Analytics | None | Proficient | Phase 1 hands-on labs; Azure Data Engineer DP-203 certification |
| Microsoft Purview (catalog, classification, lineage) | None | Proficient | Internal training + Microsoft documentation; SC-900 |
| KQL — Kusto Query Language | None | Basic–Intermediate | 2-week internal workshop (2 engineers); ADX documentation |
| Azure Machine Learning + MLflow | Limited (1 DS) | Expert (ML Engineer hire) | Azure AI Engineer AI-102 certification; MLOps patterns course |
| Terraform (Infrastructure as Code) | Limited | Proficient | 4-week self-paced + HashiCorp Terraform Associate certification |
| Delta Lake / Lakehouse architecture patterns | Limited | Expert | Delta Lake Academy; Fabric documentation; internal architecture workshops |
| Power BI semantic models (TMDL, DAX, row-level security) | Basic | Proficient | Power BI Analytics Engineer PL-300 certification |

### Training Plan

| Phase | Quarter | Training Activities | Target Engineers | Budget |
|-------|---------|--------------------|-----------------| -------|
| Phase 1 | Q1 2026 | Microsoft Fabric Fundamentals (all 3 DEs); dbt Fundamentals certification; DP-203 Azure Data Engineer (2 DEs) | All 3 DEs | $8K |
| Phase 1 | Q2 2026 | Delta Lake architecture workshop; Terraform Associate certification (1 DE); Purview administration basics | 2 DEs + new Analytics Engineer | $6K |
| Phase 2 | Q3 2026 | KQL / ADX workshop (2 engineers); Stream Analytics patterns deep-dive; PL-300 Power BI certification | Analytics Engineer + 1 DE | $6K |
| Phase 2 | Q4 2026 | Monte Carlo DQ platform training; SOC 2 / PCI-DSS controls awareness (all team); dbt advanced patterns | All 6+ FTE | $5K |
| Phase 3 | Q1 2027 | Azure AI Engineer AI-102 (ML Engineer hire); Tecton feature store onboarding; MLOps patterns | ML Engineer + 1 DE | $6K |
| Phase 3 | Q2 2027 | Data Mesh architecture patterns (all); domain data engineering enablement (domain DEs) | All 9+ FTE | $5K |
| Phase 4 | Q3–Q4 2027 | Multi-region architecture patterns; GDPR/PDPA/LGPD jurisdiction training; advanced Power BI (composite models) | All | $6K |

**Annual training budget: ~$30K/year**

---

## Success Metrics

| Phase | Milestone | Metric | Target |
|-------|-----------|--------|--------|
| Phase 1 | Cloud data lake operational | % of SQL Server data sources migrated to Bronze | ≥ 80% of Tier 1 sources |
| Phase 1 | Streaming POC validated | Events processed per day with p99 latency | 1M events/day, p99 < 5s |
| Phase 1 | Data catalog coverage | % of Tier 1 datasets catalogued and classified | 100% in Purview |
| Phase 1 | Pipeline observability | Time-to-alert on pipeline failure | < 15 minutes from failure |
| Phase 1 | ETL migration | Legacy pipelines migrated to ADF | ≥ 20 pipelines, 0 SLA misses during migration |
| Phase 2 | Real-time fraud latency | End-to-end latency from transaction event to fraud feature availability | < 1 minute (Tier 0 SLA) |
| Phase 2 | Fraud dashboard performance | ADX query latency (last 30 days, unindexed) | < 5 seconds p99 |
| Phase 2 | PCI-DSS compliance | % of PCI-scoped datasets tokenised | 100% — no exceptions |
| Phase 2 | GDPR compliance | % of EU-originating data assets with residency tags in Purview | 100% |
| Phase 2 | Self-service adoption (Wave 1) | Active Power BI users per month | ≥ 50 MAU |
| Phase 2 | Data quality coverage | % of Silver layer datasets monitored by Monte Carlo | 100% |
| Phase 3 | Fraud model production | Fraud model inference latency (p99) | < 100ms |
| Phase 3 | Fraud model accuracy | Precision at 90% recall threshold | > 85% |
| Phase 3 | Self-service scale | Active Power BI users per month | ≥ 200 MAU |
| Phase 3 | Time-to-insight | Time from business question to first validated answer | < 4 hours |
| Phase 3 | DQ silent failure rate | % of pipeline failures caught by platform before business impact | < 0.1% silent failure rate |
| Phase 4 | Multi-region compliance | Jurisdictions live with data residency legally validated | 3 of 3 new jurisdictions |
| Phase 4 | Platform cost efficiency | Total annual data infrastructure spend | ≤ $400K/year |
| Phase 4 | Scale validation | Max daily transaction volume supported without re-architecture | 50M transactions/day |
| Phase 4 | ML programme maturity | Production fraud models under active champion-challenger management | ≥ 2 models |
| Ongoing | Tier 0 pipeline reliability | % of Tier 0 pipelines meeting <1 minute SLA | ≥ 99.5% |
| Ongoing | Platform availability | Uptime for Tier 0 and Tier 1 data pipelines | ≥ 99.9% |
| Ongoing | Infrastructure cost | Annual platform spend vs. $5M budget | ≤ $400K/year by Phase 4 end |

---

*Data Platform Roadmap | Data Engineering Office | Owner: Data Engineering Tech Lead | Version 1.0 | March 2026 | Next review: Phase 1 Exit (Q2 2026)*
