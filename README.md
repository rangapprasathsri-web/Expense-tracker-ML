# Expense Tracker & Interactive Dashboard

Personal expense analysis notebook (`pandas` + `matplotlib`) paired with a sample expense CSV and a pre-generated Bootstrap + Plotly interactive HTML dashboard.

> **Naming note:** Despite `-ML` in the repository name, the current code performs exploratory data analysis and visualization only—no machine learning model is implemented yet.

---

## Tech Stack

- **Analysis:** Python, `pandas`, `matplotlib`
- **Dashboard:** Pre-generated HTML using Bootstrap 5 and Plotly

---

## Repository Layout

```text
Expense-tracker-ML/
├── Expence_data.txt             # Sample CSV dataset (15 expense entries + header: Date, Category, Description, Amount)
├── Expense_trackker_code.ipynb  # Pandas aggregation & Matplotlib plots (pie, daily trend line, category bar)
└── interactive_dashboard.html   # Exported interactive Bootstrap + Plotly financial dashboard
```

---

## How to Run

1. **View the dashboard immediately:** Open `interactive_dashboard.html` in a web browser.
2. **Run the notebook:**
   ```bash
   pip install pandas matplotlib jupyter
   jupyter notebook Expense_trackker_code.ipynb
   ```
   > **Path note:** `Expense_trackker_code.ipynb` references the hardcoded Windows path `D:\AI_PROJECTS\Expense Tracker\Expence_data.txt`. Replace it with `Expence_data.txt` before re-running on another machine.
