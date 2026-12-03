<div align="center">

# Anna Siniavskaia

### Computational Linguist · MSc Student in Data Engineering

**From language data to reliable data systems.**

</div>

I work with language data and am building a stronger foundation in data engineering. My background is in Fundamental and Applied Linguistics, with a focus on computational linguistics; I am currently studying Data Engineering at HSE University.

## Focus

`Python` · `SQL` · `PostgreSQL` · `MySQL` · `DuckDB` · `Docker` · `GitHub Actions` · `Text processing`

Currently learning: `ETL/ELT` · `Apache Airflow` · `Apache Spark` · `Apache Kafka`

## Data Engineering projects

### [Learning Events Warehouse](https://github.com/anna-siniavskaia/learning-events-warehouse)

An incremental MySQL-to-PostgreSQL warehouse built from deterministic, fictional learning events. It uses a transactional source-ID watermark, idempotent loading, dimensional models, late-event handling, rollback recovery, and a JSON health report. The pipeline reports pending events at each stage. The [verification workflow](https://github.com/anna-siniavskaia/learning-events-warehouse/actions/workflows/verify.yml) checks fresh builds, replay, processing lag, and daily and CEFR-level metrics.

**Stack:** Python · MySQL · PostgreSQL · Docker Compose · GitHub Actions

### [Retail Orders Parquet Lakehouse](https://github.com/anna-siniavskaia/retail-parquet-lakehouse)

A bronze/silver/gold DuckDB and Parquet pipeline for synthetic order-change events. It includes JSON Schema validation, quarantine, digest-based replay protection, partition-aware publishing, recovery after interrupted exports, metric reconciliation, and reproducible performance checks. The [verification workflow](https://github.com/anna-siniavskaia/retail-parquet-lakehouse/actions/workflows/verify.yml) checks the fresh build, replay, and Parquet output.

**Stack:** Python · DuckDB · Parquet · Docker Compose · GitHub Actions

### [Electronic Sales Analysis](https://github.com/anna-siniavskaia/electronics-sales-analysis)

A tested command-line pipeline for cleaning customer orders and producing revenue, add-on, shipping, customer, and cohort tables. The source dataset stays outside Git. The optional notebook runs in Jupyter. The [verification workflow](https://github.com/anna-siniavskaia/electronics-sales-analysis/actions/workflows/verify.yml) installs the package and runs the CLI and synthetic tests on Python 3.11 and 3.14.

**Stack:** Python · pandas · NumPy · Matplotlib · Seaborn

## SQL and application projects

### [PostgreSQL Homework Lab](https://github.com/anna-siniavskaia/postgresql-homework)

Executable PostgreSQL implementations of five course assignments, with real tables, fictional sample rows, queries, constraints, views, recursive CTEs, JSONB exercises, and database-level verification.

**Stack:** PostgreSQL · SQL · Docker Compose

### [Es Español Fácil](https://github.com/anna-siniavskaia/es-espanol-facil)

A Spanish-learning web application with a CEFR placement test, graded reading, grammar, vocabulary, automatically checked exercises, and progress tracking. Built with PHP and MySQL. The portfolio copy is being reviewed for security, content rights, and reproducible setup.

The supplied seed data contains 50 texts, 50 grammar topics, 300 vocabulary entries, and 535 exercises. The seed and hero image are excluded from Git while distribution rights are reviewed.

**Stack:** PHP · MySQL · JavaScript · Docker

## Interests

Language technologies, data quality, analytical systems, and responsible data handling.
