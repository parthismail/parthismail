# Hi, I'm Parthiban Venkatesan 👋

**Senior Data Engineer / Data Architect — Frisco, TX**

15+ years building data platforms: legacy estates (Teradata, Oracle, SQL Server, DataStage) modernised onto cloud lakehouses, and governed analytics on Databricks and Snowflake. Currently building toward **Forward Deployed Engineer** work — embedding with clients to ship data products and operational applications, not just pipelines.

## 🏆 Certifications

- **Databricks Certified Data Engineer Professional** — issued Jun 2026, expires Jun 2028
  [Verify credentials](https://credential.net/profile/parthibanvenkatesan560612/wallet)
- Databricks Lakehouse Architecture (knowledge badge)
- Databricks Platform Administrator (accreditation)

## 🛠️ Core stack

| Area | Tools |
|---|---|
| Lakehouse | Databricks, Delta Lake, Unity Catalog, Lakeflow / DLT, Auto Loader, Databricks Asset Bundles |
| Languages | PySpark, Spark SQL, Python, SQL |
| Warehouse | Snowflake — Snowpipe, Streams & Tasks, Zero-Copy Cloning, Time Travel |
| Transformation | dbt, Medallion architecture (Bronze / Silver / Gold) |
| Orchestration & ingestion | Azure Data Factory, Oracle GoldenGate, Kafka (design & consumption) |
| Building toward | Palantir Foundry & AIP, TypeScript / React for operational apps |

## 📌 Featured projects

### [unity-catalog-dbt-poc](https://github.com/parthismail/unity-catalog-dbt-poc)
A medallion-architecture proof of concept on Databricks Unity Catalog with dbt. Unifies raw Schwab + Robinhood transaction exports into one governed Silver model, then builds Gold analytics (ticker summary, monthly cash flow, account dimension) — and reuses the same Bronze → Silver → Gold pattern on a second, unrelated domain: CCL Dallas cricket match results.

### [python_coding](https://github.com/parthismail/python_coding)
My hands-on Python / PySpark practice lab — small, self-typed exercises built up one concept at a time, from Python basics toward PySpark DataFrames.

### In progress
- **Lakehouse end-to-end** — Asset Bundle deployment, Auto Loader → Bronze, Lakeflow → Silver, Unity Catalog grants + row filters, dbt → Gold
- **Snowflake modernisation mini** — Snowpipe, Streams/Tasks, `VALIDATION_MODE` dry-run loads, Zero-Copy Cloning
- **Operational app on Gold data** — a small TypeScript/React dashboard over governed data (the FDE layer)

## 🌱 Currently deepening

- Unity Catalog privilege model and governance patterns
- TypeScript / React for client-facing operational applications
- Real-world Forward Deployed Engineer scenarios — decomposition, estimation, and client delivery

## 📫 Connect

- LinkedIn: [parthi-venkat](https://www.linkedin.com/in/parthi-venkat-a830b983)
- GitHub: you're here — follow along, the projects above are being built in the open
