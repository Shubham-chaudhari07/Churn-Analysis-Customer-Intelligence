# Churn Analysis & Customer Intelligence

## Live Interactive Dashboard

[View Live Customer Churn Dashboard](https://shubham-chaudhari07.github.io/Churn-Analysis-Customer-Intelligence/customer_churn_dashboard_updated.html)

Explore customer churn trends, business KPIs, customer risk and interactive filters.

## Project Overview

An end-to-end customer churn analysis project designed to understand customer behavior, identify churn patterns, evaluate customer risk, and develop actionable retention strategies for an OTT subscription business.

The project combines SQL, Python, data cleaning, feature engineering, exploratory data analysis, data visualization, and an interactive HTML dashboard.

## Business Objectives

- Identify customers who have churned.
- Understand factors associated with customer churn.
- Analyze customer retention and subscription performance.
- Identify high-risk customers using churn scores.
- Analyze the relationship between customer support escalations and churn.
- Provide data-driven business recommendations.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis |
| SQL & SQLite | Database management and data extraction |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical analysis and feature engineering |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Development and analysis |
| HTML, CSS & JavaScript | Interactive dashboard |

## Dataset Overview

The project uses a SQLite database containing three tables:

- **db_customer:** Customer demographics and geographic information.
- **db_subscription:** Subscription plans, monthly charges, churn scores, and cancellation details.
- **db_support:** Customer complaints, escalations, and satisfaction scores.

The cleaned dataset contains 21 customer records and 23 columns.

## Project Workflow

1. Database connection and data extraction
2. SQL analysis
3. Data cleaning and preprocessing
4. Data transformation and merging
5. Feature engineering
6. Exploratory data analysis
7. Business KPI calculation
8. Data visualization
9. Interactive dashboard development
10. Business insights and recommendations

## Key Performance Indicators

| Metric | Result |
|---|---:|
| Total Customers | 21 |
| Churned Customers | 6 |
| Non-Churned Customers | 15 |
| Churn Rate | 28.57% |
| Retention Rate | 71.43% |
| Average Monthly Charge (ARPU Proxy) | 18.85 |
| Escalation-Churn Correlation | +0.65 |

## Key Business Insights

### Churn by Plan Type

| Plan Type | Churn Rate |
|---|---:|
| Basic | 60.00% |
| Standard | 22.22% |
| Premium | 14.29% |

Basic plan customers have the highest observed churn rate, indicating an opportunity to investigate subscription value and customer satisfaction.

### Churn by Subscription Type

- Referral: 83.33%
- Paid: 16.67%
- Organic: 0.00%

Referral customers show the highest observed churn rate in this dataset.

### Customer Risk Analysis

Customers are segmented into three risk categories using existing churn scores.

| Risk Category | Churn Score | Customers |
|---|---|---:|
| Low | Below 50 | 13 |
| Medium | 50 to below 70 | 2 |
| High | 70 and above | 6 |

### Escalation vs Churn Analysis

Customer support escalations show a positive Pearson correlation of approximately 0.65 with customer churn, based on seven customers with known escalation status.

This suggests an association between support escalations and customer churn, but does not establish causation.

## Interactive Dashboard

The interactive HTML dashboard includes:

- Total Customers
- Churned Customers
- Churn Rate
- Retention Rate
- ARPU
- Churn by Plan Type
- Monthly Churn Trend
- Churn by State
- Customer Risk Analysis
- Escalation vs Churn Analysis
- Interactive filters for signup year, state, plan type, and risk category

[Download Dashboard File](customer_churn_dashboard_updated.html)

Download the HTML file and open it in a web browser to explore the interactive dashboard.

## Business Recommendations

- Investigate the causes of high churn among Basic plan customers.
- Improve customer onboarding and engagement for referral customers.
- Prioritize complaint resolution and customer support quality.
- Review high-risk customers without recorded cancellations for retention opportunities.
- Monitor churn patterns and customer satisfaction regularly.

## Repository Structure

| File | Description |
|---|---|
| churn_data.ipynb | Python and SQL analysis notebook |
| customer_churn.db | SQLite database |
| cleaned_churn_data.csv | Processed customer dataset |
| customer_churn_dashboard_updated.html | Interactive dashboard |
| README.md | Project documentation |

## How to Run the Project

1. Download or clone the repository.
2. Install Python and the required libraries: pandas, numpy, matplotlib, seaborn, and jupyter.
3. Keep the SQLite database in the same directory as the notebook.
4. Open churn_data.ipynb using Jupyter Notebook.
5. Execute the notebook cells sequentially.
6. Open the HTML dashboard in a web browser.

## Project Limitations

- The dataset contains only 21 customers.
- Escalation correlation is based on seven customers with known support escalation status.
- Missing escalation values represent unknown information.
- Retention represents customers without a recorded cancellation.
- Average monthly charges are used as an ARPU proxy, not actual collected revenue.
- Risk categories are based on existing churn scores, not a newly trained prediction model.
- Further analysis with a larger dataset is recommended.

## Conclusion

This project demonstrates practical skills in SQL, Python, data preprocessing, exploratory data analysis, business analytics, and interactive dashboard development.

The analysis highlights how customer subscription behavior and support interactions can be explored to support customer retention strategies.

## Author

**Shubham Chaudhari**

Aspiring Data Analyst

Skills: Python | SQL | Excel | Power BI | Pandas | NumPy | Data Visualization
