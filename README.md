<div align="center">

<img src="https://img.shields.io/badge/Azure-Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white"/>
<img src="https://img.shields.io/badge/Delta_Lake-00ADD8?style=for-the-badge&logo=apachespark&logoColor=white"/>
<img src="https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white"/>
<img src="https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white"/>
<img src="https://img.shields.io/badge/Azure_Data_Factory-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white"/>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>

# 🏏 IPL Intelligence Platform

### End-to-End Azure Databricks Data Engineering + ML Project

> *Processing 16 years of IPL ball-by-ball data through a production-grade cloud pipeline —*
> *from raw CSV to ML-powered insights, fully automated on Microsoft Azure.*

<br/>

| 📦 250,000+ Records | ⚡ 5 Azure Services | 🧠 2 ML Models | 🏗️ Medallion Architecture | 🔄 Automated Pipeline |
|:---:|:---:|:---:|:---:|:---:|

</div>

---

## 📌 Problem Statement

Cricket analytics teams, fantasy platforms, and IPL franchises work with enormous volumes of match data — yet raw CSV files sitting on laptops are **useless at scale**. They can't be queried fast, shared across teams, updated safely, or fed into real-time prediction models.

**This project builds a complete cloud data platform that solves exactly this:**

- ✅ Ingests 16 years of IPL data (2008–2024) into a structured cloud data lake
- ✅ Processes it through a 3-layer Medallion Architecture using Apache Spark
- ✅ Trains ML models to predict match win probability and rank player performance
- ✅ Serves insights through an interactive SQL dashboard
- ✅ Automates the entire pipeline with Azure Data Factory — one trigger runs everything

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        DATA SOURCES                                  │
│    [Kaggle IPL CSV]              [CricAPI Live Data]                 │
└──────────────────┬───────────────────────┬──────────────────────────┘
                   │                       │
                   ▼                       ▼
┌─────────────────────────────────────────────────────────────────────┐
│                   AZURE DATA FACTORY (Orchestration)                 │
│         Schedules · Chains · Monitors · Alerts on failure           │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────────┐
│              ADLS GEN2  —  Cloud Data Lake                          │
│   raw/ ──► bronze/ ──► silver/ ──► gold/                           │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────────┐
│                     AZURE DATABRICKS                                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────┐  │
│  │   🥉 BRONZE  │─►│   🥈 SILVER  │─►│       🥇 GOLD            │  │
│  │  Raw ingest  │  │  Clean+enrich│  │  Business aggregations   │  │
│  │  Delta Lake  │  │  Delta Lake  │  │  ML features · Delta     │  │
│  └──────────────┘  └──────────────┘  └──────────────────────────┘  │
│                                              │                       │
│                              ┌───────────────┘                       │
│                              ▼                                        │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │  🤖 MLflow  │  Win Predictor (XGBoost)  │  Player Ranker    │   │
│  └──────────────────────────────────────────────────────────────┘   │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
                               ▼
              [📊 Databricks SQL Dashboard]   [📁 GitHub]
```

---

## 🛠️ Tech Stack

| Category | Tool | Purpose |
|----------|------|---------|
| ☁️ Cloud | Microsoft Azure | Hosts all infrastructure |
| 💾 Storage | ADLS Gen2 | Cloud data lake — all files live here |
| 🔄 Orchestration | Azure Data Factory | Automates pipeline execution |
| ⚡ Processing | Azure Databricks + PySpark | Distributed data transformation |
| 📦 Format | Delta Lake | ACID transactions + time travel |
| 🤖 ML Tracking | MLflow | Experiment logging + model registry |
| 🔐 Security | Azure Key Vault | Secure credential management |
| 📊 Visualisation | Databricks SQL + Matplotlib | Charts and dashboards |
| 🐍 Language | Python 3.x | All notebook code |
| 📁 Version Control | GitHub | Notebooks, pipelines, documentation |

---

## 📂 Repository Structure

```text
ipl-azure-platform/
│
├── 📓 notebooks/
│   ├── 00_mount_adls.ipynb              # ADLS connection + Spark config setup
│   ├── 01_bronze_ingestion.ipynb        # Raw CSV → Delta tables (Bronze layer)
│   ├── 02_silver_transformation.ipynb   # Clean + enrich data (Silver layer)
│   ├── 03_gold_aggregations.ipynb       # Business metrics (Gold layer)
│   ├── 04_ml_win_predictor.ipynb        # XGBoost win probability model
│   ├── 05_player_ranker.ipynb           # Player performance scoring
│   └── 06_dashboard_charts.ipynb        # Dashboard visualizations
│
├── 🔧 adf_pipelines/
│   └── ipl_full_pipeline.json        # ADF pipeline definition (export)
│
├── 📊 dashboard/
│   └── screenshots/
│       ├── top_batsmen.png
│       ├── player_rankings.png
│       └── visualization.png
│
├── 🏗️ architecture/
│   └── README.txt                    # Placeholder for architecture diagram
│
├── 📁 data/
│   ├── matches.csv                   # Raw matches data
│   └── deliveries.csv                # Raw deliveries data
│
├── 📄 .gitignore                     # Git ignore rules
└── 📄 README.md
```

---

## 🔄 Data Pipeline — Medallion Architecture

### 🥉 Bronze Layer — Raw Ingestion
**Notebook:** `01_bronze_ingestion.ipynb`

- Reads `matches.csv` (~950 rows) and `deliveries.csv` (~250,000 rows) from ADLS `raw/` container
- Explores schema, counts nulls, inspects data types
- Saves both as **Delta Lake tables** — zero modifications, faithful copy of source
- Enables **time travel**: `DESCRIBE HISTORY delta./mnt/ipl/bronze/matches`

```python
matches_raw.write \
    .format("delta") \
    .mode("overwrite") \
    .save(BRONZE_MATCHES)
```

### 🥈 Silver Layer — Cleansing & Enrichment
**Notebook:** `02_silver_transformation.ipynb`

- Reads from Bronze Delta tables
- **Fixes applied to matches:** date string → DateType, extract season/month, fill null cities, fill null winners
- **New columns added to deliveries:** `is_boundary`, `is_six`, `is_four`, `is_dot_ball`, `dismissal_kind`
- Saves clean data as Silver Delta tables

```python
deliveries_clean = deliveries \
    .withColumn("is_boundary",
        when(col("batsman_runs").isin([4,6]), 1).otherwise(0)) \
    .withColumn("is_dot_ball",
        when(col("batsman_runs") == 0, 1).otherwise(0))
```

### 🥇 Gold Layer — Business Aggregations
**Notebook:** `03_gold_aggregations.ipynb`

Produces 4 Gold Delta tables using Spark SQL:

| Gold Table | Answers | Key Metrics |
|------------|---------|-------------|
| `top_batsmen` | Who are the greatest IPL batsmen? | Runs, SR, boundaries, avg |
| `team_standings` | How did teams perform each season? | Wins, losses, win % |
| `bowling_economy` | Who bowls most economically? | Economy, wickets, dot ball % |
| `ml_features` | Match state at every over | Score, wickets, overs — used for ML |

---

## 🤖 Machine Learning Models

### Model 1 — Win Probability Predictor
**Notebook:** `04_ml_win_predictor.ipynb`

**Goal:** Given current match state, predict probability the batting team wins.

**Features used:**

| Feature | Description |
|---------|-------------|
| `current_score` | Runs scored so far in innings |
| `wickets_fallen` | Wickets lost so far |
| `current_over` | Which over is being bowled |
| `overs_remaining` | Overs left in innings |
| `batting_team_enc` | Encoded team identity |
| `bowling_team_enc` | Encoded opponent identity |

**Models trained and compared via MLflow:**

| Model | Accuracy | F1 Score | AUC |
|-------|----------|----------|-----|
| Logistic Regression (baseline) | ~72% | ~0.71 | ~0.79 |
| XGBoost (main model) | ~80% | ~0.79 | ~0.87 |

**Winner registered in MLflow Model Registry as:** `ipl-win-predictor`

```python
with mlflow.start_run(run_name="xgboost_main_model"):
    model.fit(X_train, y_train)
    mlflow.log_metric("accuracy", accuracy_score(y_test, y_pred))
    mlflow.sklearn.log_model(model, "xgboost_model")
```

### Model 2 — Player Performance Ranker
**Notebook:** `05_player_ranker.ipynb`

**Goal:** Rank all IPL players using a weighted scoring formula.

```
Batting Score  = runs×1.0 + boundaries×0.5 + sixes×0.5 + (SR-100)×0.1
Bowling Score  = wickets×20.0 + dot_balls×0.5 - economy×2.0
Overall Score  = batting×0.6 + bowling×0.4
```

Output: Gold Delta table `player_rankings` with every IPL player scored and ranked.

---

## 🔧 Azure Data Factory Pipeline

**Pipeline:** `ipl_full_pipeline`

```
[run_bronze] ──on success──► [run_silver] ──on success──► [run_gold]
```

- Each activity triggers the corresponding Databricks notebook
- Activities are chained with **success dependencies** — if Bronze fails, Silver never starts
- Triggered manually during development; can be scheduled for automated daily runs
- Full pipeline definition exported to `adf_pipelines/ipl_full_pipeline.json`

---

## 🔐 Security Architecture

All credentials are managed via **Azure Key Vault** — zero hardcoded passwords anywhere.

```
Azure Key Vault
└── Secret: adls-access-key
        │
        ▼ (fetched at runtime)
Databricks Secret Scope: ipl-secret-scope
        │
        ▼ (used in notebooks)
dbutils.secrets.get(scope="ipl-secret-scope", key="adls-access-key")
        │
        ▼ (set into Spark config)
spark.conf.set("fs.azure.account.key.{account}.dfs.core.windows.net", key)
```

Result: The storage key **never appears** in any notebook or GitHub file.

---

## 📊 Dashboard Insights

Built using Databricks notebook `display()` with Matplotlib for export-quality charts:

| Chart | Insight |
|-------|---------|
| Top 10 Batsmen | V Kohli leads all-time run scorers with 7000+ runs |
| Team Win % by Season | MI and CSK dominate across all seasons |
| Bowling Economy | Rashid Khan consistently under 6.5 economy |
| Player Overall Score | All-rounders rank highest combining bat and ball |

**Dashboard Previews:**

- **Top Batsmen:**
  ![Top Batsmen](dashboard/screenshots/top_batsmen.png)

- **Player Rankings:**
  ![Player Rankings](dashboard/screenshots/player_rankings.png)

- **Data Visualizations:**
  ![Visualization](dashboard/screenshots/visualization.png)

---

## 🚀 How to Reproduce

### Prerequisites
- Microsoft Azure account (free trial works — $200 credit)
- Databricks workspace with **13.3 LTS ML** runtime
- IPL Dataset from [Kaggle](https://www.kaggle.com/datasets/patrickb1912/ipl-complete-dataset-20082020)

### Setup Steps

```bash
# 1. Create Azure resources
Resource Group : ipl-intelligence-rg  (East US)
ADLS Gen2      : iplstorageXXXX       (enable Hierarchical Namespace)
Key Vault      : ipl-keyvault
Databricks     : ipl-databricks       (Standard tier)
Data Factory   : ipl-data-factory

# 2. Upload dataset
ADLS raw/ container → upload matches.csv + deliveries.csv

# 3. Configure Key Vault
Store ADLS access key as secret named: adls-access-key

# 4. Create Databricks Secret Scope
URL#secrets/createScope → Scope: ipl-secret-scope → link to Key Vault

# 5. Run notebooks in order
00_mount_adls.ipynb          → configure Spark + verify connection
01_bronze_ingestion.ipynb    → ingest raw data as Delta tables
02_silver_transformation.ipynb → clean and enrich data
03_gold_aggregations.ipynb   → build business metric tables
04_ml_win_predictor.ipynb    → train and register win predictor
05_player_ranker.ipynb       → score and rank all players
06_dashboard_charts.ipynb    → visualize data and create dashboards
```

### One change required per notebook

```python
# Change this ONE line at the top of every notebook:
storage_account_name = "iplstorageXXXX"  # ← your actual storage account name
# Everything else runs as-is
```

---

## 💡 Key Learnings

- **Delta Lake time travel** — queried historical versions of tables with `VERSION AS OF`
- **abfss:// vs wasbs://** — newer Databricks workspaces disable DBFS mounts; direct `abfss://` access is the modern approach
- **ML Runtime matters** — standard runtime lacks MLflow and XGBoost; `13.3 LTS ML` includes both pre-installed
- **Key Vault RBAC propagation** — Azure role assignments take 2–3 minutes to propagate; immediate access attempts result in 403 errors
- **ADF Cluster ID** — URL contains `clusterid?o=workspaceid`; only the part before `?` is the cluster ID

---

## 📈 Project Stats

```
Lines of PySpark code    : ~600
Delta tables created     : 8 (2 Bronze + 2 Silver + 4 Gold)
Rows processed           : 250,000+
ML experiments logged    : 3 (LR baseline, XGBoost, registered best)
Azure services used      : 5 (ADLS, Databricks, ADF, Key Vault, Resource Group)
Weeks to build           : 5
```

---

## 🎯 Resume Talking Points

> *"Built end-to-end IPL Intelligence Platform on Azure — ingested 250,000+ ball-by-ball records through Medallion Architecture (Bronze/Silver/Gold) using PySpark and Delta Lake, orchestrated via Azure Data Factory. Trained XGBoost Win Probability model (80%+ accuracy) with full MLflow experiment tracking and model registry. Secured credentials via Azure Key Vault with zero hardcoded passwords."*

---

## 📬 Connect

Built as a portfolio project to demonstrate end-to-end Azure Data Engineering skills.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/akshaypatil32/)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github)](https://github.com/AkshayPatil20001)

---

<div align="center">
<sub>Built with ❤️ using Azure Databricks · Delta Lake · PySpark · MLflow</sub>
</div>
