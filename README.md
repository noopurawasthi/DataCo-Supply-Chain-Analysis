# DataCo Supply Chain Analysis

An End-to-End Data Analytics Project | Python | Power BI | Supply Chain Analytics

## Project Overview

Supply chain performance depends on the effective coordination of order management, logistics, inventory movement, and delivery operations.

This project explores the **DataCo Smart Supply Chain dataset** to examine operational performance, assess data quality, validate key performance indicators (KPIs), and translate business data into meaningful analytical insights through an interactive Power BI dashboard.

The project follows a structured analytical workflow, beginning with data understanding and quality assessment, followed by KPI validation and dashboard development.

## Business Objectives

- Analyze supply chain operations and order-related information.
- Assess dataset quality and identify potential data inconsistencies.
- Validate important business KPIs before using them for reporting.
- Examine operational performance across relevant business dimensions.
- Present analytical findings through interactive Power BI visualizations.
- Support data-driven understanding of supply chain performance.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis and data quality assessment |
| Pandas | Data manipulation and analysis |
| Jupyter Notebook | Exploratory analysis and KPI validation |
| Power BI | Interactive dashboard development |
| Microsoft Excel | Supporting data review and reporting |
| CSV | Dataset and analytical data storage |

## Project Structure

```text
DataCo-Supply-Chain-Analysis/
│
├── Dashboard_Screenshots/
│   └── Power BI dashboard screenshots
│
├── Data_Quality_Reports/
│   └── Data quality reports and analytical outputs
│
├── Python_Notebooks/
│   ├── Data_Quality_Audit.ipynb
│   └── KPI Validation.ipynb
│
├── DataCo Project.pbix
├── DataCo_Presentation_Noopur.pptx
├── README.md
└── .gitignore
```

**Note:** The original dataset is not stored in this repository because of GitHub's browser upload size restriction. Its source and download instructions are provided below.

## Analytical Workflow

### 1. Data Understanding
- Examined the structure and dimensions of the source dataset.
- Reviewed available fields and their business relevance.
- Used the accompanying data dictionary to understand column definitions.

### 2. Data Quality Assessment
- Checked for duplicate records.
- Reviewed missing and potentially problematic fields.
- Identified unusual profit-ratio records for further examination.
- Documented data quality observations and cleaning decisions.

### 3. KPI Validation
- Reviewed business metrics and their calculation logic.
- Validated KPI calculations before dashboard reporting.
- Used a dedicated notebook to document the validation process.

### 4. Power BI Dashboard Development
- Developed an interactive dashboard to present supply chain performance.
- Organized analytical information into visual reports.
- Used dashboard visualizations to communicate operational insights.

## Data Quality Observations

The data quality assessment identified the following:

- **Duplicate records:** No duplicate rows were identified in the assessed dataset.
- **Unusual profit ratios:** 6,301 records were flagged for unusual profit-ratio values. These were retained for review rather than automatically removed.
- **Missing information:** The Product Description field was found to be entirely missing.
- **Sensitive fields:** Email and password fields were excluded from the analytical dataset.

These observations were documented as part of the data quality assessment process.

## Dashboard Preview

The Power BI dashboard screenshots are available in the `Dashboard_Screenshots` folder.

### Executive Dashboard

![Executive Dashboard](Dashboard_Screenshots/executive%20dashboard.jpeg)

The complete interactive Power BI report is available as:

`DataCo Project.pbix`

## Dataset Source

**Original Dataset:** DataCo SMART SUPPLY CHAIN FOR BIG DATA ANALYSIS

**Source:** Kaggle

https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis

Download the original dataset from Kaggle before reproducing the analysis.

The repository does not include the original raw CSV file due to its upload size.

## Project Deliverables

- Data quality audit notebook.
- KPI validation notebook.
- Data quality reports and supporting analytical outputs.
- Interactive Power BI dashboard.
- Dashboard screenshots.
- Project presentation.

## Key Learning Outcomes

Through this project, I worked on:

- Understanding real-world supply chain data.
- Assessing data quality before analysis.
- Documenting data cleaning decisions.
- Validating business KPIs.
- Developing analytical dashboards in Power BI.
- Communicating findings through structured reports and visualizations.

## Author

**Noopur Awasthi**

MCA Graduate | Data Analytics | Python | Power BI

This project demonstrates my practical approach to data analysis, data quality assessment, KPI validation, and business intelligence reporting.
