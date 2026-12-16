# FDA Drug Shortages Analysis

**Stack:** Power BI · DAX (Calculation Groups, Field Parameters) · JSON Data Modeling · openFDA API

Interactive dashboard transforming raw, nested openFDA JSON records into a structured analytical tool for tracking active drug availability and chronic pharmaceutical supply shortages.

> **[Open Live Interactive Dashboard](https://app.powerbi.com/view?r=eyJrIjoiZmU2MDEwNDUtZmJhNi00YzUwLWI2YzktMDI5YThmM2JmNThmIiwidCI6IjY1ODhmZDQwLTBjNmUtNDczNy1hNWIzLTNjMmNkODFkNzE2ZSJ9)**

## Challenge & Architecture

- **The Challenge:** Raw openFDA drug shortage exports arrive as nested JSON files containing list-type columns and high rates of missing values, making direct exploration and decision-making impractical.
- **Data Modeling:** Parsed and flattened the nested JSON structure into a clean, BI-ready dimensional model with interactive cross-filtering across drugs, active substances, and National Drug Codes (NDCs).
- **DAX Architecture (6 Calculation Groups):** Built a system of **6 interacting Calculation Groups** orchestrated via strict precedence rules to prevent recursion and format-string collisions. Powers context-aware time intelligence (`YoY`, `QoQ`, `MoM`, `DoD`) adapting to date drill-down depth, synchronized state switching (`Shortages`, `Recurring`, `Discontinued NDCs`), and dynamic visual titles alongside **Field Parameters**.

## Key Analytical Use Cases

- **Active NDC Availability:** Monitor currently available vs. impacted National Drug Codes across the market.
- **Chronic Shortage & Cohort Tracking:** Analyze shortage duration cohorts and dynamically switch views across active shortages, recurring disruptions, and discontinued NDCs.
- **Multi-Level Drill-Through:** Navigate from global overviews into country-level decomposition trees (`Therapeutic Category`, `Generic Name`, `Brand Name`, `NDC`) down to manufacturer-level details.

## Dashboard Preview

**Overview**
<img width="1398" height="786" alt="Overview" src="https://github.com/user-attachments/assets/475d3469-86f7-4420-8bff-2af827b6bd4e" />

**Country Details**
<img width="1398" height="787" alt="Country Details" src="https://github.com/user-attachments/assets/e33d1041-bac3-424f-bee7-aa2b56e6aea7" />

**Cohort Analysis**
<img width="1398" height="786" alt="Cohort" src="https://github.com/user-attachments/assets/d28758fe-a65a-4748-9a6b-825c7f3703aa" />

## Target Audience

- Sourcing Specialists
- Supply Chain Analysts
- Pharmaceutical Buyers
- Healthcare Retailers

## Data Source
[openFDA API](https://open.fda.gov/)
