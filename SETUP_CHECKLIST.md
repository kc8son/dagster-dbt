# Dagster + dbt Docker Stack — Setup Checklist

Starting directory: `~/Documents/docker/dbt_dagster`

---

## 1. Create folder structure

- [ ] `mkdir -p pgadmin`
- [ ] `mkdir -p dagster_project`
- [ ] `mkdir -p dbt_project/models`

---

## 2. Place all files

- [ ] `Dockerfile_user_code`
- [ ] `Dockerfile_dagster`
- [ ] `docker-compose.yml`
- [ ] `dagster.yaml`
- [ ] `workspace.yaml`
- [ ] `.env.example`
- [ ] `.gitignore`
- [ ] `pgadmin/servers.json`
- [ ] `pgadmin/pgpass` *(fill in real credentials — see step 4)*
- [ ] `dagster_project/__init__.py`
- [ ] `dagster_project/definitions.py`
- [ ] `dagster_project/project.py`
- [ ] `dbt_project/profiles.yml`

---

## 3. Create stub files

- [ ] Create `dagster_project/__init__.py` (empty file)
  ```bash
  touch dagster_project/__init__.py
  ```

- [ ] Create `pyproject.toml`
  ```toml
  [tool.dagster]
  module_name = "dagster_project.definitions"
  ```

- [ ] Create `dbt_project/dbt_project.yml`
  ```yaml
  name: 'multi_adapter_project'
  version: '1.0.0'
  config-version: 2
  profile: 'multi_adapter_project'
  model-paths: ["models"]
  target-path: "target"
  clean-targets: ["target", "dbt_packages"]
  ```

---

## 4. Fill in credentials

- [ ] Copy `.env.example` to `.env`
  ```bash
  cp .env.example .env
  ```
- [ ] Edit `.env` with real values for all services
- [ ] Fill in `pgadmin/pgpass` with real credentials
  ```
  dagster_postgresql:5432:*:dagster_user:your_actual_password
  ```
- [ ] Lock down `pgpass` file permissions
  ```bash
  chmod 600 pgadmin/pgpass
  ```

---

## 5. Build images

- [ ] Run the build *(first build takes 5–10 minutes)*
  ```bash
  docker compose build
  ```

---

## 6. Start the stack

- [ ] Start all services
  ```bash
  docker compose up -d
  ```
- [ ] Confirm all 5 services are running
  ```bash
  docker compose ps
  ```
- [ ] Check logs if any service failed to start
  ```bash
  docker compose logs dagster_user_code
  docker compose logs pgadmin
  ```

---

## 7. Verify UIs are accessible

- [ ] Dagit (Dagster UI) → http://localhost:3000
- [ ] pgAdmin 4 → http://localhost:5050 *(login with email/password from `.env`)*
- [ ] Confirm Dagster PostgreSQL server appears under **Dagster Stack** in pgAdmin left panel

---

## 8. Verify dbt connection

- [ ] Run dbt debug against DuckDB (no credentials needed)
  ```bash
  docker compose exec dagster_user_code \
    dbt debug --target duckdb --project-dir dbt_project
  ```
- [ ] Test additional targets as needed (postgres, snowflake, oracle, mssql)

---

## Useful commands for ongoing use

```bash
# Stop stack, keep data
docker compose down

# Full reset — wipes PostgreSQL and pgAdmin volumes
docker compose down -v

# Rebuild user-code image after code changes
docker compose up --build dagster_user_code

# Tail logs for a service
docker compose logs -f dagster_user_code

# Run dbt commands inside the container
docker compose exec dagster_user_code dbt run --target duckdb --project-dir dbt_project
```
