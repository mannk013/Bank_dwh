#  Bank Transaction Data Warehouse

### End-to-end ETL pipeline for financial transaction analysis
**Author:** Michał Mańkowski  
**Stack:** Python, PostgreSQL, Power BI, Pandas, SQLAlchemy

---

##  Project Overview
This project implements a full **ETL pipeline** and **Data Warehouse** for analyzing credit card transactions, including fraud detection patterns. The data is modeled using a **star schema** and visualized in **Power BI**.

---

## 🗄️ Architecture — Star Schema

```
dim_customer ──┐
dim_merchant ──┤── fact_transactions
dim_date     ──┘
```

| Table | Description |
|-------|-------------|
| `dim_customer` | 983 unique customers with location info |
| `dim_merchant` | 700 unique merchants with category |
| `dim_date` | 537 unique dates with time attributes |
| `fact_transactions` | 1.3M transactions with amount and fraud label |

---

##  Dataset
- **Source:** [Credit Card Fraud Detection — Kaggle](https://www.kaggle.com/datasets/kartik2112/fraud-detection)
- **Size:** 1,296,675 transactions, 23 columns
- **Period:** 2019-2020
- **Key finding:** Severe class imbalance — 99.4% legitimate vs 0.6% fraud

---

##  ETL Pipeline

### E — Extract
- Loaded raw CSV data using pandas `read_csv()`
- Dataset contains customer, merchant, and transaction information

### T — Transform
- Parsed datetime columns
- Built dimension tables by deduplicating raw data
- Linked all tables via foreign keys to create star schema

### L — Load
- Connected to PostgreSQL using SQLAlchemy
- Loaded all 4 tables into `Bank_dwh` database
- 1,321,301 rows inserted into `fact_transactions`

---

##  Key Findings

### Report 1: Top Categories by Transaction Amount
- **grocery_pos** leads with $14.5M total
- **shopping_pos** and **shopping_net** follow in 2nd and 3rd

### Report 2: Fraud Rate by Category
- **shopping_net** has highest fraud rate (1.68%) — online shopping is riskiest
- **home** category has lowest fraud rate (0.16%)

### Report 3: Monthly Trends
- Clear seasonal spike in **December 2019** (143,800 transactions)
- Holiday shopping effect clearly visible in the data

---

## ️ Tech Stack
- **Python 3.13** — pandas, numpy, SQLAlchemy, psycopg2
- **PostgreSQL 18** — data warehouse storage
- **pgAdmin 4** — database management
- **Power BI** — dashboard and visualization
- **Jupyter Notebook** — ETL development
- **Git/GitHub** — version control

---

##  How to Run

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/Bank_dwh
cd Bank_dwh
```

### 2. Install dependencies
```bash
pip install pandas numpy sqlalchemy psycopg2-binary
```

### 3. Download the dataset
Download `fraudTrain.csv` from [Kaggle](https://www.kaggle.com/datasets/kartik2112/fraud-detection) and place it in `Data/archive/`

### 4. Set up PostgreSQL
Run the following in pgAdmin Query Tool:
```sql
CREATE TABLE dim_customer (...);
CREATE TABLE dim_merchant (...);
CREATE TABLE dim_date (...);
CREATE TABLE fact_transactions (...);
```

### 5. Run the notebook
Open `Etl.ipynb` in Jupyter and run all cells

### 6. Open Power BI Dashboard
Open `bank_dwh_dashboard.pbix` in Power BI Desktop

---

##  Project Structure
```
Bank_dwh/
│
├── Data/
│   └── archive/
│       └── fraudTrain.csv    ← download from Kaggle
├── Etl.ipynb                 ← ETL pipeline
├── bank_dwh_dashboard.pbix   ← Power BI dashboard
└── README.md
```