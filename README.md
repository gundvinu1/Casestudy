# Team No. 4 — Indian E-Commerce Transaction Analysis (EDA Capstone)

Exploratory Data Analysis (EDA) on 2 million+ Indian e-commerce transactions spanning January 2022 to December 2024.

**Team:** Team No. 4  
**Course:** PG-DBDA – Statistics & Data Insights  
**Institution:** C-DAC Kharghar, Navi Mumbai  

---

## Project Objectives

- Identify key drivers and category patterns behind product returns.
- Evaluate delivery performance, SLA adherence, and seasonal impact across Indian states.
- Analyze customer payment preferences and potential savings from reducing Cash on Delivery (COD) reliance.
- Assess regional and category-wise revenue, Average Order Value (AOV), and ratings.
- Examine customer segmentation, repeat-purchase behavior, and lifetime value (LTV).
- Detect monthly seasonality trends, outliers, and data-quality anomalies.
- Provide actionable, data-backed business recommendations.

---

## Technologies Used

- **Language:** Python 3
- **Data & Statistics:** `pandas>=2.0`, `numpy`, `scipy`
- **Visualization:** `matplotlib`, `seaborn`
- **Environment:** Jupyter Notebook (`jupyter`)
- **Large File Storage:** Git LFS

---

## Project Modules & Notebooks

All notebooks live inside `EDA_CAPSTONE/notebooks/` and repeat data setup so each can run independently:

| Team Module | Analysis Scope | Notebook |
|---|---|---|
| Core | Data cleaning, feature engineering & integrated EDA | [`capstone-eda.ipynb`](EDA_CAPSTONE/notebooks/capstone-eda.ipynb) |
| A | Return Analysis | [`returns.ipynb`](EDA_CAPSTONE/notebooks/returns.ipynb) |
| B | Delivery Performance | [`delivery.ipynb`](EDA_CAPSTONE/notebooks/delivery.ipynb) |
| C | Payment Mode Analysis | [`payments.ipynb`](EDA_CAPSTONE/notebooks/payments.ipynb) |
| D & E | Regional and Category Performance | [`regional_category.ipynb`](EDA_CAPSTONE/notebooks/regional_category.ipynb) |
| F, G & H | Customer Segmentation, LTV, Seasonality & Anomalies | [`customer_time.ipynb`](EDA_CAPSTONE/notebooks/customer_time.ipynb) |

---

## Repository Structure

```text
.
├── .gitattributes
├── README.md
└── EDA_CAPSTONE/
    ├── .gitignore
    ├── README.md
    ├── requirements.txt
    ├── data/
    │   ├── raw/
    │   │   └── ecommerce-transactions-raw.csv        # 2,030,000 rows, 30 cols (Git LFS)
    │   ├── processed/
    │   │   └── ecommerce-transactions-cleaned.xls    # 2,000,000 rows, 42 cols, CSV format (Git LFS)
    │   └── quality/
    │       ├── data_quality_summary.csv              # Spark pipeline quality metrics (30 -> 46 cols)
    │       └── data_quality_summary.xls              # Per-column profile (42 cols, 2M rows)
    ├── notebooks/
    │   ├── capstone-eda.ipynb
    │   ├── returns.ipynb
    │   ├── delivery.ipynb
    │   ├── payments.ipynb
    │   ├── regional_category.ipynb
    │   └── customer_time.ipynb
    ├── reports/
    │   ├── executive_summary.pdf                     # 1-page executive summary
    │   ├── eda_report.pdf                            # 6-page visual EDA report (Modules A–H)
    │   └── data_cleaning_report.pdf                  # 3-page Databricks/PySpark quality report
    ├── scripts/
    │   └── data_cleaning.py                          # Standalone Pandas cleaning script
    └── visualizations/
        └── cell_*.png                                # 21 exported analysis charts
```

---

## Dataset & Storage (Git LFS)

- **Raw dataset:** `EDA_CAPSTONE/data/raw/ecommerce-transactions-raw.csv` — `2,030,000` rows, `30` columns, `491.45 MB` (`2022–2024`).
- **Cleaned dataset:** `EDA_CAPSTONE/data/processed/ecommerce-transactions-cleaned.xls` — `2,000,000` deduplicated rows, `42` columns (CSV-formatted text with a `.xls` extension), `638.05 MB`.

Both large dataset files are stored via **Git LFS** so the repository remains intact and reproducible when cloned.

---

## Key Findings Summary (Pandas Baseline)

- **Returns (Module A):** Electronics has a ~15.15% return rate; the 80th percentile return window is 17 days; state-level return differences are not statistically significant (`p = 0.737`).
- **Delivery (Module B):** On-time delivery rate is ~38–39% under an assumed 7-day SLA (below the 90% target); the monsoon Welch test (`p = 0.3163`) shows no statistically significant delivery slowdown.
- **Payments (Module C):** Payment shares are nearly uniform (`COD` 16.71%, `UPI` 16.68%, `unknown` 16.67%), with a ~15.10% COD return rate; a 2024 shift scenario estimates Rs. 835,335 in gross savings at Rs. 75 per shifted order.
- **Regional & Category (Modules D & E):** Maharashtra leads revenue (Rs. 39.10 crore), followed by Delhi (Rs. 32.17 crore), while Rajasthan has an AOV of Rs. 5,325.81. Furniture leads successful-sales revenue; COGS is absent, so partial contribution figures do not represent net profit.
- **Customers, Seasonality & Anomalies (Modules F–H):** Successful-purchase repeat rate is 37.01% with annual revenue around Rs. 87 crore/year; negative shipping costs and price outliers are flagged for operational review rather than assumed to be fraud.

---

## How to Run

1. **Install Git LFS and clone the repository:**
   ```bash
   git lfs install
   git clone https://github.com/gundvinu1/Team_04_EDA_Capstone.git
   cd Team_04_EDA_Capstone
   git lfs pull
   ```
   *(Verify that `EDA_CAPSTONE/data/raw/ecommerce-transactions-raw.csv` is the full ~491 MB file rather than a small LFS pointer file.)*

2. **Install Python dependencies:**
   ```bash
   cd EDA_CAPSTONE
   pip install -r requirements.txt
   ```

3. **Run the Pandas cleaning script (optional):**
   ```bash
   python scripts/data_cleaning.py
   ```
   This reads `data/raw/ecommerce-transactions-raw.csv` and writes the cleaned output to `data/processed/ecommerce-transactions-cleaned.csv`.

4. **Open and execute the notebooks:**
   Launch Jupyter from `EDA_CAPSTONE/` and run `notebooks/capstone-eda.ipynb` or any module notebook (`returns.ipynb`, `delivery.ipynb`, `payments.ipynb`, `regional_category.ipynb`, `customer_time.ipynb`) from the first cell.

---

## Methodology & Baseline Notes

Two separate cleaning implementations exist in the project deliverables and should not have their outputs mixed without rerunning on an aligned policy:

1. **Pandas Analysis Baseline (`notebooks/*.ipynb`, `scripts/data_cleaning.py`, `reports/eda_report.pdf`):**
   - Retains missing `payment_mode` values as `unknown`, recalculates `final_price`, clears invalid delivery/return dates to `NaT`, and removes duplicate `transaction_id` rows (`35` columns from `scripts/data_cleaning.py`; `42` columns in `ecommerce-transactions-cleaned.xls` after notebook feature engineering).
   - Analysis assumptions documented in the notebooks and reports include a 7-day delivery SLA, an 18% revenue multiplier, COD cost assumptions, and the absence of COGS.
2. **Databricks / PySpark Pipeline (`reports/data_cleaning_report.pdf`, `data/quality/data_quality_summary.csv`):**
   - Drops 30,000 exact duplicate rows (`2,030,000 -> 2,000,000`), imputes `333,422` missing `payment_mode` entries as `COD`, retains original `final_price` values, and adds anomaly/mismatch flags (`46` output columns).

---

## Reports

- [`executive_summary.pdf`](EDA_CAPSTONE/reports/executive_summary.pdf) — Concise business impact and key metrics summary.
- [`eda_report.pdf`](EDA_CAPSTONE/reports/eda_report.pdf) — Full module-by-module charts and statistical findings.
- [`data_cleaning_report.pdf`](EDA_CAPSTONE/reports/data_cleaning_report.pdf) — Detailed PySpark data-cleaning audit and quality flag report.

---

## Team & Maintainer

**Team No. 4** — PG-DBDA | C-DAC Kharghar, Navi Mumbai  
Repository Maintainer: **Vinayak Gund** (`gundvinu1`)
