# 🐳 Offline Data Stack (Docker)

A clean, production-inspired, multi-tier **Docker Data Engineering & Analytics Stack** built on `python:3.14-slim`.\
Designed for data analysts, analytics engineers, and data engineers who want **reproducible, lightweight, and offline-ready** local environments without bloating a single container or relying on complex setup scripts.

---

## 🏗️ Architecture Overview

Each tier is isolated in its own folder with explicit `Dockerfile` and `requirements.txt` definitions so you can build only what you need, customize easily, or export everything for offline use.

| Tier | Folder | Image Tag | Purpose | Key Libraries & System Packages |
| :--- | :--- | :--- | :--- | :--- |
| **1. Analytics & ML** | `ds-analytics/` | `ds-analytics:3.14` | EDA, ML modeling, visualization & Parquet I/O | `numpy`, `pandas`, `matplotlib`, `seaborn`, `scikit-learn`, `scipy`, `pyarrow` |
| **2. SQL & dbt** | `dbt-sql/` | `dbt-sql:3.14` | Relational DB connectors & SQL transformations | `SQLAlchemy`, `pyodbc`, `dbt-core`, `dbt-sqlserver`, `pyarrow` + `gcc`, `g++`, `unixodbc`, `unixodbc-dev`, `curl`, `gnupg` |
| **3. Spark ETL** | `spark-etl/` | `spark-etl:3.14` | Local & batch distributed ETL pipelines | `pyspark`, `pandas`, `numpy`, `pyarrow` + `default-jre-headless` |

---

## 📂 Repository Structure

```text
docker-offline-stack/
├── README.md
├── ds-analytics/
│   ├── Dockerfile
│   └── requirements.txt
├── dbt-sql/
│   ├── Dockerfile
│   └── requirements.txt
└── spark-etl/
    ├── Dockerfile
    └── requirements.txt
```

---

## ⚙️ Prerequisites

* **Docker Desktop** (running with `desktop-linux` context)
* **Git**
* **PowerShell** (Windows) or **Bash** (Linux/macOS)

---

## 🚀 Quick Start — Build & Download Images (`docker build`)

1. **Clone the repository** and navigate into the project folder:

```powershell
git clone <YOUR_REPO_URL>
cd docker-offline-stack
```

2. **Pull the base Python image** (optional, `docker build` will pull it automatically if missing):

```powershell
docker pull python:3.14-slim
```

3. **Build & verify each tier:**

### Tier 1: Analytics & Parquet (`ds-analytics:3.14`)

```powershell
docker build -t ds-analytics:3.14 .\ds-analytics
docker run --rm --pull=never ds-analytics:3.14 python -c "import numpy, pandas, matplotlib, seaborn, sklearn, scipy, pyarrow; print('DS OK')"
```

### Tier 2: SQL & dbt (`dbt-sql:3.14`)

```powershell
docker build -t dbt-sql:3.14 .\dbt-sql
docker run --rm --pull=never dbt-sql:3.14 python -c "import sqlalchemy, pyodbc, dbt.version; print('DBT SQL OK')"
```

### Tier 3: PySpark ETL (`spark-etl:3.14`)

```powershell
docker build -t spark-etl:3.14 .\spark-etl
docker run --rm --pull=never spark-etl:3.14 python -c "import pyspark, pyarrow; print('SPARK OK')"
```

> **Note for Linux/macOS users:** Replace backslashes (`.\ds-analytics`) with forward slashes (`./ds-analytics`).

---

## 💻 Running Your Projects (Volume Mounting)

Run any script or tool directly from your local project directory without reinstalling packages:

```powershell
# Run Python Analytics / ML / Parquet scripts
docker run --rm --pull=never -v "${PWD}:/app" ds-analytics:3.14 python analysis.py

# Run dbt / SQL commands
docker run --rm --pull=never -v "${PWD}:/app" dbt-sql:3.14 dbt --version

# Run PySpark ETL jobs
docker run --rm --pull=never -v "${PWD}:/app" spark-etl:3.14 python etl.py
```

Open an **interactive terminal** inside a container:

```powershell
docker run --rm -it --pull=never -v "${PWD}:/app" ds-analytics:3.14 bash
```

---

## 📦 Offline Portability (Save & Load `.tar` Bundle)

Export all images into a single archive to transfer to another machine or keep as an offline backup:

```powershell
docker save -o offline-data-stack.tar python:3.14-slim ds-analytics:3.14 dbt-sql:3.14 spark-etl:3.14
```

Load the images on any offline machine (no internet required):

```powershell
docker load -i offline-data-stack.tar
docker images
```

---

## 🛠️ Troubleshooting

* **Build context not found (`unable to prepare context`):** Make sure you are running `docker build` from the root `docker-offline-stack/` folder and that each tier folder (`ds-analytics`, `dbt-sql`, `spark-etl`) sits directly inside it.
* **Python 3.14 wheel compatibility (`dbt-core` / `dbt-sqlserver`):** If you ever encounter build errors on a different environment, change the first line in `dbt-sql/Dockerfile` to `FROM python:3.12-slim` and rebuild.

---

## 🤝 Contributing

Feel free to fork this repository, add your own tiers (e.g., Airflow, DuckDB, Polars, or PostgreSQL clients), and open a Pull Request!