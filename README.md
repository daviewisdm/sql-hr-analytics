# HR Attrition SQL Analysis

A structured SQL analysis of HR employee data using Python, SQLite, and Jupyter Notebook. The project explores key drivers of employee attrition across departments, overtime patterns, and job satisfaction levels — translating raw HR data into actionable business insights.

---

## Project Overview

Employee attrition is one of the most costly challenges organizations face. This project uses pure SQL queries inside a Jupyter Notebook environment to profile, analyze, and visualize attrition patterns across a dataset of 1,470 employees.

The analysis answers three core business questions:

- Which departments are losing the most employees?
- Does working overtime significantly increase attrition risk?
- Do employees with lower job satisfaction leave more often?

---

## Dataset

- **Source:** HR Data 2025 (Excel)
- **Records:** 1,470 employees
- **Columns:** 39 fields including department, job role, monthly income, overtime status, job satisfaction, years at company, and attrition status
- **No missing values** across key columns

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Data loading and orchestration |
| pandas | Reading Excel file, displaying query results |
| SQLite (in-memory) | SQL query engine |
| Jupyter Notebook | Interactive analysis environment |
| Matplotlib | Data visualizations |

---

## Project Structure

```
hr-attrition-sql-analysis/
│
├── HR Data 2025 (1) (1).xlsx    # Source dataset
├── hr_sql.ipynb                  # Main analysis notebook
└── README.md
```

---

## Analysis Structure

The notebook follows a professional data analysis workflow:

### 1. Setup
Loads the Excel dataset into an in-memory SQLite database and defines a `run()` helper function for clean query execution.

### 2. Data Exploration
- Preview raw data with `SELECT * LIMIT 10`
- Confirm row counts
- Check column availability

### 3. Data Profiling & Quality Checks
- NULL checks across key columns
- Value range analysis for `Monthly Income` (min, max, average)

### 4. Core Attrition Analysis

#### Attrition by Department
```sql
SELECT Department,
    COUNT(*) AS total,
    SUM(CASE WHEN Attrition = 'Yes' THEN 1 ELSE 0 END) AS left_company,
    ROUND(100.0 * SUM(CASE WHEN Attrition = 'Yes' THEN 1 ELSE 0 END) / COUNT(*), 2) AS attrition_pct
FROM employees
GROUP BY Department
ORDER BY attrition_pct DESC
```

#### Attrition by Overtime
```sql
SELECT "Over Time",
    COUNT(*) AS total,
    SUM(CASE WHEN Attrition = 'Yes' THEN 1 ELSE 0 END) AS left_company,
    ROUND(100.0 * SUM(CASE WHEN Attrition = 'Yes' THEN 1 ELSE 0 END) / COUNT(*), 2) AS attrition_rate
FROM employees
GROUP BY "Over Time"
ORDER BY attrition_rate DESC
```

#### Attrition by Job Satisfaction
```sql
SELECT "Job Satisfaction",
    COUNT(*) AS total_employees,
    SUM(CASE WHEN Attrition = 'Yes' THEN 1 ELSE 0 END) AS left_company,
    ROUND(100.0 * SUM(CASE WHEN Attrition = 'Yes' THEN 1 ELSE 0 END) / COUNT(*), 2) AS attrition_rate
FROM employees
GROUP BY "Job Satisfaction"
ORDER BY "Job Satisfaction" ASC
```

### 5. Visualizations
Bar charts for each analysis dimension, built with Matplotlib.

---

## Key Findings

| Dimension | Finding |
|-----------|---------|
| Department | Sales (20.6%) and HR (19.1%) have the highest attrition; R&D retains best at 13.8% |
| Overtime | Employees on overtime leave at 30.5% vs 10.4% for those without — nearly 3× higher |
| Job Satisfaction | Score 1 (lowest) has 22.8% attrition vs 11.3% for score 4 (highest) |
| Job Role | Sales Representatives have the highest role-level attrition at 39.8% |
| Tenure | Employees with ≤2 years have 29.8% attrition — the highest risk window |

---

## SQL Concepts Covered

- `SELECT`, `FROM`, `WHERE`, `GROUP BY`, `ORDER BY`
- Aggregate functions: `COUNT(*)`, `SUM()`, `AVG()`, `ROUND()`
- Conditional aggregation: `SUM(CASE WHEN ... THEN 1 ELSE 0 END)`
- Filtering aggregates with `HAVING`
- Column aliasing with `AS`
- Tenure banding with `CASE WHEN` ranges

---

## Call to Action

Based on this analysis, HR leadership should:

1. **Launch targeted retention programs** for Sales and HR departments where attrition exceeds 19%
2. **Implement overtime reduction initiatives** — employees on overtime leave at nearly 3× the rate of others
3. **Create satisfaction improvement plans** focused on employees with job satisfaction ratings of 1–2, who show 19–22% attrition versus 11% for highly satisfied employees

---

## Getting Started

```bash
# Clone the repo
git clone https://github.com/your-username/hr-attrition-sql-analysis.git
cd hr-attrition-sql-analysis

# Install dependencies
pip install pandas openpyxl jupyter matplotlib

# Launch the notebook
jupyter notebook hr_sql.ipynb
```

---

## License

MIT