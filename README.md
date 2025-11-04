SafeStay

🧩 Project Overview

This project analyzes data from NYC housing prices, Airbnb listings, and NYPD crime records to explore how real estate, tourism, and safety correlate across boroughs.
The workflow is divided into three main components: data cleaning, SQL analysis, and visualization.

📁 Repository Structure
1. nycp.ipynb – Data Cleaning (Python)

This Jupyter Notebook performs the data preparation and cleaning steps before any SQL analysis is done.

Main tasks:

Load and inspect the raw datasets (housing, Airbnb, and crime data).

Normalize column names, handle missing values, and remove inconsistencies.

Export cleaned tables into a SQL-ready format (used later by final table plus.sql).

Output: A clean dataset ready for relational analysis.

2. final table plus.sql – SQL Data Processing & Integration

This SQL script connects the cleaned datasets and performs the core analytical transformations.

Main sections:

Data normalization: Standardizes borough names across all datasets.

Metric creation:

Calculates average Airbnb prices, average housing prices, and crime severity scores.

Aggregates sexual offense statistics and overall complaint data.

Master view generation: Combines all borough metrics into a unified table.

Scoring model: Creates a composite borough score (0–100) based on:

Airbnb affordability (20%)

Housing affordability (20%)

Safety score (40%)

Sexual offense rate (20%)

Final output: Ordered borough ranking based on the calculated score.

Output: Analytical SQL views and the final ranked borough table.

3. data_visualization.ipynb – Visualization & Insights

This Jupyter Notebook uses the results from the SQL analysis to produce interactive charts and insights.

Main visualizations include:

Average Airbnb and housing prices per borough.

Crime severity and complaint frequency.

Final borough ranking by composite score.

Correlation plots showing relationships between price, crime, and ranking.

Output: Graphs and analytical conclusions.

⚙️ How to Run the Project

Clean the data
Run nycp.ipynb to generate clean datasets.

Execute SQL analysis
Load and execute final table plus.sql in your SQL environment (e.g., MySQL Workbench or DBeaver).

Visualize results
Run data_visualization.ipynb to produce and interpret visual insights.

📊 Data Sources

Airbnb Listings: Public NYC Airbnb dataset

Housing Data: NYC property and rent records

Crime Data: NYPD complaint-level data

🧠 Key Insights

The project’s scoring system helps identify which NYC boroughs strike the best balance between:

Affordability (housing and Airbnb)

Safety (crime rates)

Quality of life indicators

👩‍💻 Authors & Contributions

Data Cleaning: nycp.ipynb

SQL Integration & Modeling: final table plus.sql

Visualization & Reporting: data_visualization.ipynb
