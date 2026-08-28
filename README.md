# 📊 HR Analytics Dashboard | Employee Attrition Insights

An interactive **Power BI dashboard** that analyzes employee attrition patterns across an organization — built on the classic **IBM HR Analytics Employee Attrition dataset**. The report combines a clean dark/light themed UI with dynamic slicers, letting HR stakeholders drill into attrition by department, gender, age group, education field, and job role in real time.

🔗 **[View Live Interactive Dashboard](https://app.powerbi.com/view?r=eyJrIjoiNzRmMDdmMjktMjJhNS00ZGFhLWE5OTgtZGI5ZTA3MDRhMDc5IiwidCI6IjNjZDA3OTg4LTUyNjMtNDA2NC1hZDU1LWU5NTZhYjNkZDExNyIsImMiOjEwfQ%3D%3D)**

![Dashboard Overview](Dashboard_Img/Dark_version.png)

---

## 🔍 Overview

Employee attrition is one of the most expensive and hardest-to-diagnose problems in HR. This dashboard turns raw HR records into a single-page, decision-ready view — surfacing **who is leaving, from where, and why** — so people teams can act before attrition trends turn into retention crises.

**Live highlights from the current dataset:**

| Metric | Value |
|---|---|
| Total Employees | 3,000 |
| Total Attrition | 495 |
| Attrition Rate | 16.5% |
| Average Tenure | 7.2 years |
| Average Salary | 6.46K |
| Average Age | 37.05 years |

---

## ✨ Key Features

- **Dual-theme UI** — one-click toggle between a dark, executive-style theme and a soft light theme, both fully re-skinned (backgrounds, KPI cards, and chart palettes all switch together).
- **Department slicers** — filter the entire report by *Human Resources*, *Research & Development*, or *Sales* with a single click.
- **Gender breakdown cards** — clickable Female/Male cards that cross-filter every visual on the page.
- **KPI card grid** — six at-a-glance cards covering headcount, attrition count, attrition %, average tenure, average salary, and average age.
- **Attrition by Age Group** — column chart segmenting attrition across five age bands (18–25 up to 55+).
- **Attrition by Years at Company** — a smoothed area/line chart showing how attrition risk spikes early in tenure and tapers off with seniority.
- **Attrition by Education Field** — donut chart with a live center KPI, broken down across six education fields (Life Sciences, Medical, Marketing, Technical Degree, Other, Human Resources).
- **Job Satisfaction by Role** — 100%-stacked bar chart showing the distribution of satisfaction ratings (1–4) across ten job roles.
- **Fully cross-filtered** — every slicer (department, gender) instantly updates all six visuals and all KPI cards, demonstrating a properly connected data model rather than isolated charts.

![Light Theme with Cross-Filtering](Dashboard_Img/Light_version.png)

---

## 🧠 Insights Surfaced by the Report

- Attrition is heavily concentrated in the **26–35 age group**, far outpacing every other band.
- Risk of leaving is highest in an employee's **first 1–2 years**, with a sharp early spike that decays as tenure increases — a classic early-tenure churn signal.
- **Life Sciences and Medical** education fields account for the largest share of attrition (over 60% combined).
- Job satisfaction scores vary widely by role, with roles like *Manager* and *Research Director* trending toward higher satisfaction bands than *Laboratory Technician* or *Sales Representative*.
- Filtering by department reveals **Research & Development** carries a disproportionately high attrition percentage relative to its headcount, even though Sales and HR contribute meaningfully to the raw attrition count.

---

## 🛠️ Tech Stack

| Layer | Tools |
|---|---|
| Data Modeling | Power BI (star schema) |
| Transformation | Power Query (M) |
| Calculations | DAX |
| Visualization | Power BI native visuals (cards, column, donut, area, 100% stacked bar) |
| Theming | Custom dark/light Power BI theme with bookmark-driven toggle |
| Source Data | IBM HR Analytics Employee Attrition & Performance dataset |

---

## 🗂️ Data Model

The report is built on a **star schema** for clean, fast cross-filtering:

- **Fact table:** Employee records (attrition flag, age, department, education field, job role, job satisfaction, years at company, salary, gender)
- **Dimension logic:** Age is bucketed into age-group bins; tenure is bucketed into year ranges for the area chart
- **Measures:** DAX measures for Attrition Count, Attrition %, Average Salary, Average Age, and Average Tenure, all fully responsive to slicer context

---

## 🚀 How to Use

**Option 1 — View online (no installation needed)**
Open the [live interactive dashboard](https://app.powerbi.com/view?r=eyJrIjoiNzRmMDdmMjktMjJhNS00ZGFhLWE5OTgtZGI5ZTA3MDRhMDc5IiwidCI6IjNjZDA3OTg4LTUyNjMtNDA2NC1hZDU1LWU5NTZhYjNkZDExNyIsImMiOjEwfQ%3D%3D) directly in your browser and interact with all slicers and visuals.

**Option 2 — Run locally**
1. Clone this repository.
2. Open **Power BI Desktop** and load `HR_Analytics.csv` as the data source.
3. Use the **Human Resources / Research & Development / Sales** buttons to filter by department.
4. Click the **Female / Male** cards to filter by gender.
5. Toggle **DARK / LIGHT** in the top-right corner to switch themes.
6. Hover over any chart for tooltips with exact values.

---

## 📁 Repository Structure

```
HR-Analytics-Dashboard/
├── Dashboard_Img/
│   ├── Dark_version.png     # Dashboard screenshot — dark theme
│   └── Light_version.png    # Dashboard screenshot — light theme
├── HR_Analytics.csv         # Source dataset (IBM HR Analytics)
├── LICENSE
└── README.md
```

---

## 👤 Author

**Md Idris (Shawon)**
Junior Data Analyst | Power BI · SQL · Python · Excel

- Portfolio: [shawon-analyst-portfolio.vercel.app](https://shawon-analyst-portfolio.vercel.app)
- GitHub: [@shawon-analyst](https://github.com/shawon-analyst)
- LinkedIn: [shawonanalyst](https://linkedin.com/in/shawonanalyst)

---

⭐ If you found this project useful or interesting, consider giving it a star!
