# Healthcare-Provider-Dashboard

**[🌐 View Live Power BI Report](https://app.powerbi.com/view?r=eyJrIjoiNWZlMTRiZTQtODliNy00ODg4LTlhYzItNmQyNTU0OTU0MmVlIiwidCI6IjY2ZGNhNGQyLTU0ZDktNDhiOC1hZDFhLTliOWUwNmRiMGQ5MCJ9)** | 📊 **[Download .pbix File](Healthcare%20Dashboard.pbix)**

A comprehensive Healthcare Provider Dashboard analyzing patient billing, treatment costs, and departmental revenue.

## 📌 Project Overview
This repository contains an interactive **Power BI** project focused on Healthcare Provider Analytics. The solution is streamlined into a single, comprehensive "Dashboard" tab that allows stakeholders to quickly analyze financial KPIs, patient demographics, and departmental performance. 
![Healthcare Dashboard Preview](Healthcare%20Dashboard%20Image.png)

By transforming raw healthcare records into a structured data model, this project provides a clear view of where revenue is generated and how care is distributed across different service types and procedures.

## 📊 The Dashboard Tab
The main interface is designed for high-level business intelligence, featuring interactive elements that allow for deep-dive analysis on a single page.

### **Key Performance Indicators (KPIs)**
At a glance, the dashboard tracks the most critical financial metrics and their per-visit averages:
* **Billing Amount** (Total & Average per visit)
* **Treatment & Medication Costs** 
* **Total Insurance Coverage & Out-of-Pocket Expenses**
* **Room Charges**

### **Interactive Visualizations (Bar Charts & Maps)**
* **Department Revenue:** Horizontal bar charts breaking down the total billing amount by key departments (e.g., Cardiology, Orthopedics, General Surgery).
* **Diagnosis & Service Type:** 100% stacked bar charts showing the distribution of care types (Emergency, Inpatient, Outpatient) across major diagnoses like Hypertension and Appendicitis.
* **Procedure Costs:** Column charts highlighting the most revenue-generating procedures (e.g., X-Rays, CT Scans).
* **Geospatial Analysis:** A map visual tracking total billing amounts and procedure percentages across various geographic locations.

### **Dynamic Slicers**
Users can interact with the report by slicing the data across different dimensions:
* **Demographics:** Filter insights by patient race/ethnicity (Asian, Black, Hispanic, White, Other).
* **Timeframe:** Toggle between reporting years (2024 vs. 2025) to analyze year-over-year trends.

## 🧱 Data Modeling & Architecture
The project utilizes a robust star schema data model connecting fact tables and dimension tables to ensure high-performance cross-filtering and accurate reporting.

![Data Modeling](Data%20Modeling.png)

## 🛠️ Technical Stack & Development
This project showcases a complete data workflow, from raw data to final visualization:
* **Business Intelligence:** Power BI Desktop
* **Data Transformation (ETL):** Utilized **Power Query** to clean, shape, and prepare the raw healthcare data for analysis.
* **Data Modeling:** Built a robust, optimized relational model (Star Schema) connecting facts (visits) with dimensions (patients, providers, departments, etc.) to ensure accurate cross-filtering.
* **Analytics:** Developed dynamic measures using **DAX** (Data Analysis Expressions) to calculate averages, percentages, and financial totals.

## 🚀 How to Run the Project
1. Download the `.pbix` file from this repository.
2. Open the file using **Microsoft Power BI Desktop**.
3. Use the slicers at the top of the "Dashboard" tab to interact with the data and explore different demographics and reporting years.
