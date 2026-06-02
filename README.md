# 🏥 Healthcare Patient Analytics Dashboard
### Power BI Report — Darshana Bhandari (24045861)
A single-page interactive Power BI dashboard providing an end-to-end view of patient demographics, visit patterns, diagnoses, and billing performance for a healthcare dataset.

---

## 📊 Dashboard Overview
The report is built on two core tables — **Patients** and **Visits** — and presents 10 visuals on a single page covering key metrics across patient demographics, clinical activity, and financial data.
### Visuals at a Glance
| Visual | Type | Description |
|--------|------|-------------|
| KPI Card | Card | Total patient count & average metric |
| Gender Distribution | Pie Chart | Patient split by gender |
| Diagnosis Breakdown | Donut Chart | Visit count per diagnosis category |
| Billing Gauge | Gauge | Sum of bill amounts vs. target |
| Diagnosis vs. Billing | Table | Bill amount by diagnosis |
| Diagnosis Filter | Slicer | Interactive filter by diagnosis |
| Patient Map | Map | Patient locations by country |
| Billing Over Time | Bar Chart | Sum of bill amount by visit date |
| Revenue Trend (1) | Line Chart | Total bill amount trend over time |
| Revenue Trend (2) | Line Chart | Total bill amount trend (secondary view) |

---

## 🗂️ Data Model
### Tables
**Patients**
- `PatientID` — Unique patient identifier
- `Gender` — Patient gender
- `Country` — Patient country (used for map visual)
- `Total Number` *(measure)* — Count of patients
- `Average` *(measure)* — Average metric across patients

**Visits**
- `PatientID` — Foreign key linking to Patients
- `Diagnosis` — Diagnosis category
- `BillAmount` — Billing amount per visit
- `VisitDate` — Date of the visit
- `Total Bill Amount` *(measure)* — Aggregated billing measure

---

## 🔍 Key Insights Enabled
- **Patient Demographics** — Understand gender distribution and geographic spread across countries.
- **Clinical Load** — Identify which diagnoses drive the most visits using the donut chart and slicer.
- **Financial Performance** — Track total and average billing against targets with the gauge and trend lines.
- **Time-Series Analysis** — Spot seasonal or monthly patterns in visit frequency and revenue via bar and line charts.

---

## 🛠️ Tools & Requirements
| Requirement | Detail |
|-------------|--------|
| Tool | Microsoft Power BI Desktop |
| File Format | `.pbix` |
| Created From | Power BI Cloud (2026.03 release) |
| Pages | 1 |
| Visuals | 10 |

---

## 🚀 Getting Started
1. **Download** the `.pbix` file from this repository.
2. **Open** it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free download).
3. **Connect** your own data source or use the embedded sample data.
4. Use the **Diagnosis slicer** to filter all visuals interactively.
5. Hover over any visual for tooltips and drill-down options.

---

## 📁 Repository Structure
```
├── DarshanaBhandari_24045861.pbix   # Main Power BI report file
└── README.md                        # This file
```


**Darshana Bhandari**  
Student ID: 24045861
