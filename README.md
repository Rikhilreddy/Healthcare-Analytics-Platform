# 🏥 Healthcare Analytics & Intelligence Platform

## 📌 Project Overview

This project simulates a real-world healthcare intelligence system built using Python, SQL, and Business Intelligence tools.

The dataset contains **55,000+ patient records** including demographics, medical conditions, admission data, billing information, physician assignment, insurance coverage, and clinical outcomes.

The objective of this project was to:

- Perform exploratory data analysis (EDA)
- Build operational and financial KPIs
- Develop a composite patient risk scoring system
- Apply machine learning models
- Segment patients using clustering
- Design executive-level analytical insights

This project demonstrates how healthcare data can be transformed into actionable intelligence for hospital administrators and decision-makers.

---

## 🔧 Tools & Technologies

- Python (Pandas, NumPy, Scikit-learn)
- SQL (Window Functions, Ranking, Rolling Metrics)
- Matplotlib & Seaborn
- Jupyter Notebook
- Power BI (Dashboard Layer – built separately)

---

## 🏗 Project Architecture

The workflow follows a structured analytics pipeline:

1. Data ingestion
2. Data cleaning & transformation
3. Feature engineering
4. KPI development
5. Machine learning modeling
6. SQL-based analytics
7. Business intelligence reporting

---

# 🔹 Data Engineering Layer

### ✔ Data Cleaning

- Removed inconsistencies and null values
- Standardized categorical variables
- Converted date columns to datetime format
- Ensured billing fields were numeric and consistent

### ✔ Feature Engineering

- Calculated **Length of Stay**
- Created **Admission Month & Year**
- Developed **Composite Risk Score**
- Categorized patients into Risk Groups (Low / Medium / High)

### ✔ ETL-Style Structure

Raw and processed data were organized into structured directories to simulate a production-ready analytics pipeline.

---

# 🔹 Business Analytics Layer

## KPI Development

The following operational KPIs were calculated:

- Total Patients
- Patient Volume
- Total Revenue
- Average Length of Stay
- Abnormal Test Percentage
- High Risk Patient Percentage
- Doctor Performance Metrics

These KPIs simulate executive-level hospital performance reporting.

---

## Revenue Segmentation

Analysis revealed:

- Revenue concentration among a subset of physicians
- High-risk patients generate disproportionately higher billing amounts
- Certain admission types contribute more significantly to overall revenue

---

## Operational Insights

- Average Length of Stay provides insight into hospital efficiency
- Admission trends highlight seasonal or operational fluctuations
- Repeat patient patterns indicate chronic condition clusters

---

# 🔹 Machine Learning Layer

## 1️⃣ Long-Stay Patient Classification (Random Forest)

A classification model was built to predict long hospital stays.

### Features Used:

- Age
- Billing Amount
- Risk Score
- Engineered variables

### Findings:

- Limited predictive strength using demographic features alone
- Length of Stay appears influenced by deeper clinical variables
- Indicates potential improvement with richer medical data

---

## 2️⃣ Composite Risk Score Modeling

A normalized risk score was constructed using:

- Age
- Length of Stay
- Billing Amount

Patients were categorized into:

- Low Risk
- Medium Risk
- High Risk

This framework simulates hospital triage prioritization systems.

---

## 3️⃣ KMeans Patient Segmentation

Patients were segmented using clustering based on:

- Age
- Billing Amount
- Length of Stay
- Risk Score

### Clustering Insights:

- Identified high-revenue patient segments
- Revealed operationally intensive clusters
- Segmented patients based on resource utilization

This simulates real-world healthcare segmentation strategies.

---

# 🔹 SQL Analytics Layer

Advanced SQL techniques were applied including:

### ✔ Window Functions

- Revenue ranking by doctor
- Percentage revenue contribution
- Rolling monthly revenue analysis

### ✔ Doctor Contribution Analysis

Identified revenue concentration among top-performing physicians.

### ✔ Trend Analysis

Computed monthly and yearly revenue trends using SQL aggregation and window functions.

---

# 📈 Key Business Insights

- High-risk patients contribute disproportionately to total revenue.
- Revenue concentration exists among a limited group of physicians.
- Length of Stay shows weak correlation with basic demographic variables.
- Patient clustering reveals resource-intensive segments.
- Financial performance varies across admission types and medical conditions.

---

## 📊 Sample Outputs

### Executive KPI Overview

![Executive Overview](dashboards/executive_overview.png)

### Risk Segmentation

![Risk Segmentation](dashboards/risk_segmentation.png)

### Patient Clustering

![Clustering Output](dashboards/clustering_output.png)

# 📁 Folder Structure

Healthcare_KPI_Project/

├── data/
│ ├── raw/
│ └── processed/
│
├── notebooks/
│ ├── 01_data_understanding.ipynb
│ ├── 02_data_cleaning.ipynb
│ └── 03_kpi_analysis.ipynb
│
├── sql/
│ └── healthcare_analysis.sql
│
├── dashboards/
│
├── README.md
└── requirements.txt

---

# 🚀 How to Run

1. Clone the repository:

git clone <your_repo_url>

2. Install dependencies:

pip install -r requirements.txt

3. Run notebooks in sequence:

- 01_data_understanding.ipynb
- 02_data_cleaning.ipynb
- 03_kpi_analysis.ipynb

---

# 💼 Project Outcome

This project demonstrates the integration of:

- Data Engineering
- Business Analytics
- Machine Learning
- SQL Reporting
- Healthcare Intelligence Design

It simulates a hospital intelligence system capable of supporting:

- Executive decision-making
- Operational efficiency monitoring
- Risk-based patient segmentation
- Financial performance tracking

---

# 🎯 Career Relevance

This project showcases skills relevant for:

- Data Analyst
- Business Intelligence Analyst
- Healthcare Analyst
- Junior Data Scientist

It highlights both technical depth and business-driven analytical thinking.

---

# 🔮 Future Enhancements

- Deploy interactive Streamlit dashboard
- Expand predictive modeling with advanced features
- Integrate cloud-based data pipeline
- Implement real-time analytics simulation
