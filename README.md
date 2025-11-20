# Customer-trends-data-analysis
Data analysis of customer shopping trends from retail data using SQL, Python and Power BI. The repository includes the dataset, analysis notebook, SQL queries, a Power BI dashboard, and final deliverables.

Repository contents

    customer_shopping_behavior.csv — dataset used for analysis
    Customer_Shopping_Behavior_Analysis.ipynb — Jupyter Notebook with data cleaning, exploration, modelling and visualizations
    customer_behavior_sql_queries.sql — SQL queries used to extract/aggregate insights
    customer_behavior_dashboard.pbix — Power BI dashboard file
    Customer Shopping Behavior Analysis.pdf — written report with findings
    Customer-Shopping-Behavior-Analysis.pptx — presentation slides
    Business Problem Document.pdf — problem statement and objectives
    README.md — this file

Getting started

Prerequisites

    Python 3.8+
    Jupyter Notebook or JupyterLab
    Power BI Desktop (to open the .pbix file)
    A SQL client (optional, to run the .sql file) or Python (pandas) to run equivalent queries against the CSV

Setup (Python)

    Create and activate a virtual environment (recommended)
        python -m venv .venv
        source .venv/bin/activate (macOS/Linux) or .venv\Scripts\activate (Windows)
    Install common packages used by the notebook:
        pip install jupyter pandas numpy matplotlib seaborn scikit-learn

Running the analysis

    Jupyter Notebook
        Start Jupyter: jupyter notebook (or jupyter lab)
        Open Customer_Shopping_Behavior_Analysis.ipynb and run the cells. The notebook reads customer_shopping_behavior.csv from the repository root.

    SQL queries
        The file customer_behavior_sql_queries.sql contains SQL statements used for aggregation and analysis. To run them:
            Load customer_shopping_behavior.csv into your SQL engine (SQLite, PostgreSQL, etc.) or translate the queries to pandas if you prefer to run locally without a DB.
            Example (pandas) — open the CSV and inspect:
                import pandas as pd
                df = pd.read_csv("customer_shopping_behavior.csv")
                df.head()

    Power BI dashboard
        Open customer_behavior_dashboard.pbix in Power BI Desktop to explore the interactive dashboard and visuals.

What you will find in the analysis

    Data cleaning and preprocessing steps
    Exploratory data analysis (customer segmentation, purchase frequency, product/category trends)
    SQL queries to reproduce key aggregations
    Visualizations and a Power BI dashboard for interactive exploration
    Conclusions and recommended business actions in the report and presentation

Reproducing results

    Ensure the CSV file customer_shopping_behavior.csv is in the repository root.
    Run the notebook end-to-end (cells that fit model training or long computations can be skipped or re-run as needed).
    Use the SQL file to reproduce tabular aggregations in a database environment.

Contributing

    Contributions are welcome. Open an issue or create a PR with a brief description of the change.
    Keep changes focused (bug fix, improved visualization, documentation).

