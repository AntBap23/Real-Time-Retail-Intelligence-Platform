# AdventureWorks Retail Intelligence Platform

A retail analytics portfolio project combining PostgreSQL warehouse work, customer modeling, and a Streamlit interface. The application brings customer value, churn, product recommendations, and Tableau reporting into one exploration workspace.

## Business purpose

Retail teams need to understand which customers and products drive sales, how purchasing behavior changes, and where to focus further analysis. This project connects warehouse preparation with customer-level analytical views.

## Included capabilities

- AdventureWorks-oriented data cleaning and warehouse schema scripts.
- Customer lifetime value feature and model code.
- Churn classification based on purchasing history.
- Product recommendation logic.
- A Streamlit interface with customer analytics and Tableau views.

## Explore the implementation

| Area | Entry point |
| --- | --- |
| Application | [app/app.py](app/app.py) |
| Warehouse preparation | [scripts/](scripts/) |
| Customer value | [ml_models/predict_clv.py](ml_models/predict_clv.py) |
| Churn | [ml_models/classify_churn.py](ml_models/classify_churn.py) |
| Recommendations | [ml_models/recommendation_system.py](ml_models/recommendation_system.py) |
| Tableau query | [tableau_sales_query.sql](tableau_sales_query.sql) |

## Local setup

```bash
git clone https://github.com/AntBap23/Real-Time-Retail-Intelligence-Platform.git
cd Real-Time-Retail-Intelligence-Platform
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Configure a private local `.env` with `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_DB`, `POSTGRES_USER`, and `POSTGRES_PASSWORD`. Use a dedicated development database and review the warehouse scripts before running them.

```bash
streamlit run app/app.py
```

The app uses both database queries and local CSV/modeling paths. Review the selected feature's required files and schema; a fresh checkout is not a complete preconfigured database.

## Current scope and interpretation

The repository name reflects the original platform direction. The committed workflow is a batch/local-data analytics project; it does not include a working real-time streaming service, Airflow deployment, or Docker Compose stack.

Warehouse helper documentation references some scripts that are not present, so the setup wrapper needs reconciliation with the committed files. Historical churn calculations also require an appropriate observation date: using today's date against old transactions can label nearly everyone inactive.

Model outputs are exploratory analytical signals. The repository does not establish validated future customer value, deployed retention impact, or a measured revenue gain.

## Skills demonstrated

SQL warehousing, Python data preparation, customer analytics, recommendation systems, dashboard integration, and translating modeling outputs into a usable application.
