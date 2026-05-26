# Dagster + dbt Multi-Adapter Docker Stack

Dagster orchestration with dbt transformations targeting:
**PostgreSQL · Snowflake · Oracle · MS SQL Server · DuckDB**

---

## File Structure

```
.
├── Dockerfile_user_code     # Heavy image: Dagster code + all dbt adapters + OS drivers
├── Dockerfile_dagster       # Lean image: webserver and daemon only
├── docker-compose.yml       # Orchestrates all 4 services
├── dagster.yaml             # Dagster instance config (PostgreSQL storage, Docker launcher)
├── workspace.yaml           # Points webserver/daemon to the user-code gRPC server
├── .env.example             # Template — copy to .env and fill in credentials
├── dagster_project/         # Your Dagster definitions (assets, jobs, schedules)
│   ├── definitions.py
│   └── project.py           # DbtProject reference
└── dbt_project/             # Your dbt project
    ├── dbt_project.yml
    ├── profiles.yml          # All targets using env_var() references
    └── models/
```

---

## Quick Start

### 1. Set up credentials
```bash
cp .env.example .env
# Edit .env with your actual database credentials
```

### 2. Build and start
```bash
docker compose up --build
```
First build takes several minutes due to Oracle Instant Client and ODBC driver downloads.

### 3. Open Dagit
```
http://localhost:3000
```

### 4. Materialize assets
In Dagit → Assets → Select All → Materialize Selected

---

## Selecting a dbt Target

The default dbt target is **DuckDB** (local file, no credentials needed).

To run against a specific warehouse, set the target in your Dagster `DbtCliResource`:

```python
# dagster_project/definitions.py
from dagster_dbt import DbtCliResource, DbtProject

dbt_project = DbtProject(project_dir="/opt/dagster/app/dbt_project")

dbt_resource = DbtCliResource(
    project_dir=dbt_project,
    target="snowflake",   # or: postgres, oracle, mssql, duckdb
)
```

Or pass the target at runtime via Dagster's run config.

---

## Adapter Notes

### MS SQL Server
Requires **ODBC Driver 18** — installed in `Dockerfile_user_code` via Microsoft's apt repo.
Connections are **encrypted by default** (`encrypt: true` in profiles.yml).
For self-signed certs, set `DBT_MSSQL_TRUST_CERT=true` and update profiles.yml.

### Oracle
Requires **Oracle Instant Client 21.x** — installed in `Dockerfile_user_code`.
Uses `python-oracledb` (thin mode by default in dbt-oracle 1.x, no Instant Client
actually required in thin mode). The Instant Client is included for thick mode
compatibility and legacy cx_Oracle scenarios.

### DuckDB
File-based. The database file lives at `DBT_DUCKDB_PATH` inside the container,
backed by the `duckdb_data` Docker volume for persistence.
Use DuckDB as your **dev/CI default** to avoid needing live warehouse credentials
during development and testing.

---

## Useful Commands

```bash
# Start stack (detached)
docker compose up -d

# View logs for a specific service
docker compose logs -f dagster_user_code

# Rebuild user-code image after code changes
docker compose up --build dagster_user_code

# Stop everything
docker compose down

# Stop and remove volumes (full reset)
docker compose down -v

# Run dbt commands inside the user-code container
docker compose exec dagster_user_code dbt run --target duckdb --project-dir dbt_project

# Test a specific dbt target
docker compose exec dagster_user_code dbt debug --target snowflake --project-dir dbt_project
```

---

## Version Pinning

All Dagster packages are pinned to `DAGSTER_VERSION=1.11.5`.
All dbt packages are pinned to `1.9.*`.

To upgrade, change the version in both `Dockerfile_user_code` and `Dockerfile_dagster`
**and** update dbt adapter pins together — dbt adapter minor versions must match dbt-core.

---

## Security Reminders

- Never commit `.env` to version control — it is in `.gitignore`
- Rotate credentials regularly, especially for shared Oracle/MSSQL service accounts
- In production, prefer a secrets manager (AWS Secrets Manager, HashiCorp Vault)
  over plain `.env` files; inject secrets as environment variables at runtime
