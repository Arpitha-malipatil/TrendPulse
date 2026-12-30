# TrendPulse – Part 4: SQL and Spreadsheet Analysis

## 1. Project Overview

TrendPulse is a data analytics project that explores YouTube trending video data from the USA, Great Britain, and India.

Part 4 focuses on SQL database management, querying, data analysis, and spreadsheet reporting.

## 2. Dataset

The project uses the following datasets:

- USvideos.csv
- GBvideos.csv
- INvideos.csv
- categories.csv

The combined dataset contains 46,230 records.

## 3. Project Objectives

- Combine datasets from three countries.
- Perform SQL queries using SQLite.
- Analyze country-wise video performance.
- Identify popular videos and channels.
- Analyze category-wise performance.
- Calculate video engagement rates.
- Export SQL results into Excel workbooks.
- Create charts to visualize important findings.

## 4. Tools and Technologies

- Python
- Pandas
- SQLite
- SQL
- Microsoft Excel
- Matplotlib
- Google Colab
- Jupyter Notebook

## 5. SQL Analysis

The following analyses are included:

1. Country-wise performance.
2. Top 10 most-viewed videos.
3. Category-wise performance.
4. Top-performing YouTube channels.
5. Average engagement by country.
6. Monthly trending activity.
7. Video status analysis.
8. Video engagement rate.
9. SQL view for country performance.

## 6. Project Structure

```text
part4_sql_spreadsheet/
│
├── data/
│   ├── USvideos.csv
│   ├── GBvideos.csv
│   ├── INvideos.csv
│   └── categories.csv
│
├── outputs/
│   ├── category_views.png
│   ├── country_views.png
│   ├── top_channels.png
│   ├── trendpulse.db
│   ├── TrendPulse_Database.xlsx
│   └── TrendPulse_SQL_Analysis.xlsx
│
├── part4_sql_spreadsheet.ipynb
├── README.md
└── requirements.txt
```

## 7. Output Files

- **trendpulse.db:** SQLite database containing the combined dataset.
- **TrendPulse_Database.xlsx:** Excel export of the database records.
- **TrendPulse_SQL_Analysis.xlsx:** Excel workbook containing SQL analysis results and dashboard.
- **PNG files:** Visualizations of country, category, and channel performance.

## 8. How to Run

1. Install the required Python libraries.
2. Open the Jupyter notebook in Google Colab or Jupyter Notebook.
3. Upload the four CSV datasets.
4. Execute the notebook cells in order.
5. Review the SQL query results, Excel workbooks, and charts.

## 9. Installation

Install the required libraries using:

```bash
pip install -r requirements.txt
```

## 10. Conclusion

This part demonstrates how SQL and spreadsheet tools can be used to organize, query, analyze, and present YouTube trending video data across multiple countries.

## 11. Working with the SQLite Database

The project uses SQLite to store and analyze the combined YouTube trending dataset.

The database file is available at:

`outputs/trendpulse.db`

The main database table is:

`youtube_trends`

Example SQL query to retrieve the total number of records:

```sql
SELECT COUNT(*) AS total_records
FROM youtube_trends;
```

Example SQL query to compare total views by country:

```sql
SELECT country, SUM(views) AS total_views
FROM youtube_trends
GROUP BY country
ORDER BY total_views DESC;
```

These queries help explore the dataset and understand video performance across different countries.
