# Dev Kalariya: Data Analyst Projects

Four projects from the resume, each built end to end and run. Every number quoted in the READMEs came from running the code in this folder.

| # | Project | Data | What you get |
|---|---------|------|--------------|
| 1 | [Customer Churn Analysis and Prediction](01-customer-churn) | **Real**: IBM Telco churn dataset, 7,043 customers | Cleaning, EDA, logistic regression, 7 SQL queries, charts, HTML dashboard, scored customer file for Power BI |
| 2 | [Retail Sales and Inventory Performance](02-retail-sales-inventory) | **Synthetic** (seeded generator, deliberately messy) | Data generator, automated cleaning pipeline, MySQL schema, 8 SQL queries, Excel report with charts, HTML dashboard |
| 3 | [KickCart: E-Commerce Database and Sales Analytics](03-kickcart) | **Synthetic** demo data | MySQL schema (8 tables), seed script, Node.js/Express API, storefront, 8 analytics queries, report |
| 4 | [HR Employee Attrition Analysis](04-hr-attrition) | **Real**: IBM HR Analytics dataset, 1,470 employees | MySQL schema + view, 10 SQL queries, Excel report with charts and heat-map formatting, HTML dashboard, high-risk segments |

## Be upfront about these when you show them
- **Projects 2 and 3 run on synthetic data**, because no real retail or shop data was provided. Say so in interviews and in the project READMEs. The code is real; the findings are not business findings.
- **Power BI files (.pbix) can't be created here.** Every project exports a clean CSV and has a self-contained HTML dashboard instead. [POWERBI_GUIDE.md](POWERBI_GUIDE.md) lists the steps and measures to build the actual Power BI versions, which your resume says you did.
- The resume line "reducing manual reporting time significantly" (project 2) is not something this code measured. The pipeline runs in about 3 seconds. Only keep that claim if you can back it up.

## Setup
```bash
pip install -r requirements.txt
# MySQL or MariaDB running locally; set MYSQL_USER / MYSQL_PASSWORD if not root with an empty password
```
Run each project from its own folder (see its README). Projects 1, 2 and 4 use Python; project 3 uses Node.js 18+.
