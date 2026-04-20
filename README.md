# ClinicaPro Analytics

End-to-end healthcare analytics pipeline built with Python, SQLite, Pandas, and Power BI.

---

## Project Overview

ClinicaPro is a simulated medical clinic that needed visibility into its operations: revenue by specialty, consultation trends, top patients, and medication usage.

This project builds a complete analytics pipeline from raw data to an interactive dashboard — covering database creation, data extraction, cleaning, transformation, KPI calculation, and visualization.

---

## Tech Stack

| Layer | Tool |
|---|---|
| Database | SQLite (via `sqlite3`) |
| Data processing | Python · Pandas · NumPy |
| Export | Excel (openpyxl · 10-sheet report) |
| Visualization | Power BI Desktop |
| Notebook | Jupyter Notebook |

---

## Pipeline

```
SQLite Database
      │
      ▼
pd.read_sql() ──► Pandas DataFrames
      │
      ▼
Cleaning & Transformation
(nulls · dtypes · derived columns)
      │
      ▼
KPI Calculation
      │
      ├──► Excel Report (10 sheets)
      │
      └──► Power BI Dashboard
```

---

## Database Schema

```
patients      (id_patient, name, age, city, gender)
doctors       (id_doctor, name, speciality, shift)
consultations (id_consultation, id_patient, id_doctor, date, consultation_type, cost)
medications   (id_medication, name, category, unit_price)
prescriptions (id_prescription, id_consultation, id_medication, quantity)
```

5 tables · relational model · foreign keys enforced

---

## KPIs Calculated

| KPI | Description |
|---|---|
| Revenue by specialty | Total income grouped by medical specialty |
| Consultations per doctor/month | Volume trends by specialty over time |
| Top 5 patients | Most frequent patients by visit count |
| Top 5 medications | Most prescribed medications by quantity |
| Avg cost by consultation type | Cost benchmarking across service types |

---

## How to Run

1. Clone this repository
2. Open `notebooks/clinicapro_pipeline.ipynb` in Jupyter
3. Run **Kernel → Restart & Run All**
4. Output files will be generated in the `output/` folder

> Note: The CREATE TABLE and INSERT cells are commented out after the first run to avoid UNIQUE constraint errors on re-execution.

**Requirements:**
```
pandas
numpy
openpyxl
sqlite3 (built-in)
```

---

## Dashboard Preview

![ClinicaPro Dashboard](clinicapro_dashboard.png)

**Visuals included:**
- KPI cards: Total Revenue · Total Consultations · Total Patients
- Bar chart: Revenue by specialty
- Line chart: Consultations by month and specialty
- Tables: Top 5 patients · Top 5 medications
- Slicers: Specialty · Month range

---

## Project Structure

```
clinicapro-analytics/
├── README.md
├── notebooks/
│   └── clinicapro_pipeline.ipynb
├── data/
│   └── clinicapro.db
├── output/
│   └── clinicapro_report.xlsx
└── dashboard/
    └── clinicapro_dashboard.png
```

---

## Key Learnings

- **SQLite + Pandas integration** — using `pd.read_sql()` as the bridge between a relational database and a DataFrame-based workflow
- **Defensive data patterns** — `_raw + .copy()` pattern to preserve original extractions throughout the pipeline
- **Derived columns** — building `total_amount`, `visit_frequency`, and `cost_category` from raw transactional data
- **Multi-sheet Excel export** — structuring a professional report with `pd.ExcelWriter` and `openpyxl`
- **Consistent column naming** — enabling automatic relationship detection in Power BI without manual configuration

---

## Author

**Iván Jarpa Manríquez** — Senior BI Analyst  
[GitHub](https://github.com/jarpaivan-wq) · [LinkedIn](https://linkedin.com/in/biexcel)
