# Hi, I'm Dhathri Aishwarya Bolisetty

**Data Engineer | DataOps | Production Support | ELK & Observability**

📍 Hyderabad, India · [Email](mailto:aishusriha@gmail.com) · [LinkedIn](https://www.linkedin.com/in/dhathri-aishwarya-bolisetty-975537183/)

**Open to opportunities | Available to join immediately**

I'm a data engineering and DataOps professional with 5+ years of overall IT experience, including approximately five years at IBM supporting large-scale financial-services data platforms. My strengths are workflow orchestration, pipeline reliability, production troubleshooting and observability. I'm expanding my development skills through reproducible projects in modern data engineering.

## Professional experience

- Supported Apache Airflow workflows across production environments, including dependency monitoring, failed-job recovery, reruns, catch-up activities and SLA-driven operations.
- Investigated data ingestion issues involving AWS S3, SQL, Python and enterprise job orchestration tools.
- Worked with Elasticsearch, Logstash, Kibana and Grafana for log ingestion, monitoring, dashboards and alerting.
- Coordinated incident response and root cause analysis with engineering and SRE teams; maintained operational runbooks and SOPs.

**Certification:** Microsoft Certified: Azure Fundamentals (AZ-900)

## Technical focus

| Production experience | Portfolio and ongoing learning |
| --- | --- |
| Apache Airflow, workflow monitoring, recovery, data validation | Pipeline development, idempotency, automated testing |
| SQL, Python, Linux, AWS S3 | PySpark, Delta Lake, medallion architecture |
| Elasticsearch, Logstash, Kibana, Grafana | dbt Core, DuckDB, Snowflake configuration |
| Incident management, RCA, SLA management | Docker, GitHub Actions, regression testing |

## Selected data engineering projects

| Project | What it demonstrates |
| --- | --- |
| [Reliable Data Pipeline](https://github.com/aishu109/reliable-data-pipeline) · [CI](https://github.com/aishu109/reliable-data-pipeline/actions) | Python and SQLite ingestion, schema validation, safe reruns, transactional rollback and reconciliation; optional Airflow wrapper. |
| [ELK Production Monitoring Lab](https://github.com/aishu109/elk-production-monitoring) · [CI](https://github.com/aishu109/elk-production-monitoring/actions) | Local Elasticsearch, Logstash and Kibana setup, synthetic API logs, threshold checks and incident runbook. |
| [AWS S3 Data Pipeline](https://github.com/aishu109/aws-s3-data-pipeline) · [CI](https://github.com/aishu109/aws-s3-data-pipeline/actions) | Boto3 S3 ingestion interface, PostgreSQL transactions, batch auditing and duplicate protection; local/mocked cloud testing. |
| [PySpark Data Engineering](https://github.com/aishu109/pyspark-data-engineering) · [CI](https://github.com/aishu109/pyspark-data-engineering/actions) | Explicit schemas, validation, window-based deduplication, dimension joins and partitioned Parquet. |
| [Delta Lake Medallion Project](https://github.com/aishu109/databricks-lakehouse-project) · [CI](https://github.com/aishu109/databricks-lakehouse-project/actions) | Bronze/Silver/Gold architecture, sequence-aware Delta MERGE and repeatable batches using local open-source Spark and Delta Lake. |
| [Snowflake & dbt Analytics Lab](https://github.com/aishu109/snowflake-dbt-analytics) · [CI](https://github.com/aishu109/snowflake-dbt-analytics/actions) | Staging models, incremental facts, revenue marts and data tests with dbt and DuckDB; optional Snowflake profile. |
| [SQL Data Engineering Interview Practice](https://github.com/aishu109/sql-data-engineering-interview) · [CI](https://github.com/aishu109/sql-data-engineering-interview/actions) | 15 runnable SQL exercises covering joins, window functions, duplicates, late events and reconciliation. |

The projects use synthetic data and were developed with AI assistance for learning and technical practice. Each has an automated CI workflow with a verified successful run. Tests are scoped to the environments documented in each repository: no managed Databricks deployment, live Snowflake warehouse or real AWS integration is claimed. The optional Airflow wrapper and full ELK Docker integration have not been independently verified in CI.

## Open-source investigation in progress

**Apache Airflow — [issue #26601](https://github.com/apache/airflow/issues/26601): StatsD metric identity collision in multi-scheduler deployments**

An AI-assisted investigation in my fork reproduced the issue using two real Airflow 3.4.1 schedulers, PostgreSQL and a StatsD exporter. The original metric reported only one scheduler's value; a candidate opt-in metric preserved separate scheduler series. The candidate integration and nine focused compatibility tests passed on the patched release image.

- [Investigation and evidence](https://github.com/aishu109/airflow-contributions/blob/investigate-statsd-26601/contribution-lab/EVIDENCE-26601.md)
- [Candidate source changes](https://github.com/aishu109/airflow-contributions/tree/fix-statsd-scheduler-metrics-26601)
- [Candidate integration results](https://github.com/aishu109/airflow-contributions/actions/runs/49227374664) · [Focused regression results](https://github.com/aishu109/airflow-contributions/actions/runs/49227924874)

**Status:** Candidate in my fork; full upstream CI and personal review remain pending. No upstream pull request has been submitted and no upstream acceptance is claimed.

## Let's connect

Open to Data Engineer, DataOps Engineer, ELK Engineer and data-platform reliability opportunities.

- **Email:** [aishusriha@gmail.com](mailto:aishusriha@gmail.com)
- **LinkedIn:** [Dhathri Aishwarya Bolisetty](https://www.linkedin.com/in/dhathri-aishwarya-bolisetty-975537183/)
- **Location:** Hyderabad, India
- **Availability:** Immediate joiner
