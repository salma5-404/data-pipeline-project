# Data Pipeline Project

Projet de pipeline de données complet incluant scraping, orchestration Airflow,
ingestion NiFi, transformations dbt, et monitoring.

## Structure
- `scraper/` — Scripts de collecte de données
- `airflow/` — DAGs d'orchestration
- `nifi/` — Configurations NiFi
- `dbt/` — Modèles de transformation SQL
- `terraform/` — Infrastructure cloud
- `k8s/` — Manifests Kubernetes
- `monitoring/` — Prometheus + Grafana
- `tests/` — Tests de qualité de données

## Lancer le projet
```bash
docker-compose up
```