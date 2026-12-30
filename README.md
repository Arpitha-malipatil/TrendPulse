# TrendPulse – YouTube Trending Video Analytics

## Project Overview

TrendPulse is a comprehensive data analytics project that explores YouTube trending video data from three countries: the United States, Great Britain, and India.

The project focuses on understanding video popularity, audience engagement, trending patterns, category performance, and channel performance through Python programming, data manipulation, exploratory data analysis, visualization, SQL, and spreadsheet reporting.

The project is divided into four independent parts, with each part focusing on a different area of data analytics.

## Project Objectives

- Analyze YouTube trending video datasets from multiple countries.
- Understand Python programming and data structures.
- Perform data cleaning and manipulation using NumPy and Pandas.
- Explore datasets through statistical analysis and visualization.
- Identify trends in video views, likes, comments, categories, and channels.
- Perform SQL queries and database analysis.
- Present analytical results through Excel reports and charts.

## Dataset Information

The project uses the YouTube Trending Videos dataset.

### Datasets

- USvideos.csv – United States trending video data.
- GBvideos.csv – Great Britain trending video data.
- INvideos.csv – India trending video data.
- categories.csv – YouTube video category information.

### Dataset Statistics

| Dataset       | Number of Records |
| ------------- | ----------------: |
| United States |            16,080 |
| Great Britain |            15,075 |
| India         |            15,075 |
| Total         |            46,230 |

The category dataset contains 17 category records.

## Technologies and Tools

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- SQL
- SQLite
- Microsoft Excel
- Jupyter Notebook
- Google Colab
- Git and GitHub

## Project Structure

```text
TrendPulse/
│
├── part1_python_foundations/
│   ├── data/
│   ├── part1_python_foundations.ipynb
│   ├── README.md
│   └── requirements.txt
│
├── part2_numpy_pandas/
│   ├── data/
│   ├── outputs/
│   ├── part2_numpy_pandas.ipynb
│   ├── README.md
│   └── requirements.txt
│
├── part3_visualization_eda/
│   ├── data/
│   ├── charts/
│   ├── part3_visualization_eda.ipynb
│   ├── README.md
│   └── requirements.txt
│
├── part4_sql_spreadsheet/
│   ├── data/
│   ├── outputs/
│   ├── part4_sql_spreadsheet.ipynb
│   ├── README.md
│   └── requirements.txt
│
└── README.md
```

## Part 1: Python Foundations

### Topics Covered

- Python fundamentals.
- Variables and data types.
- Conditional statements and loops.
- Functions.
- Lists, tuples, sets, and dictionaries.
- File handling.
- Basic dataset exploration.

### Objective

To develop Python programming fundamentals and understand how to work with structured datasets.

## Part 2: NumPy and Pandas

### Topics Covered

- NumPy arrays.
- Pandas Series and DataFrames.
- Dataset loading and inspection.
- Data cleaning and preprocessing.
- Handling missing values.
- Removing duplicate and invalid records.
- Data filtering and transformation.
- Grouping and aggregation.
- Exporting cleaned datasets.

### Objective

To clean, manipulate, transform, and prepare YouTube trending data for further analysis.

## Part 3: Data Visualization and Exploratory Data Analysis

### Topics Covered

- Exploratory Data Analysis (EDA).
- Statistical analysis.
- Distribution analysis.
- Country-wise comparisons.
- Category-wise performance.
- Video engagement analysis.
- Channel performance.
- Data visualization using Matplotlib and Seaborn.

### Objective

To identify patterns, trends, and relationships in YouTube trending video data using statistical methods and visualizations.

## Part 4: SQL and Spreadsheet Analysis

### Topics Covered

- SQLite database creation.
- Storing combined datasets in SQL tables.
- SQL queries and aggregations.
- Country-wise performance analysis.
- Top 10 most-viewed videos.
- Category-wise performance analysis.
- Channel performance analysis.
- Engagement rate calculations.
- Monthly trending activity.
- Excel report generation.
- Dashboard creation.

### Objective

To perform database-driven analysis and present analytical findings through SQL queries, Excel reports, and charts.

## Key Project Outputs

The project generates several analytical outputs, including:

- Cleaned datasets.
- Exploratory data analysis notebooks.
- Data visualization charts.
- Country-wise performance comparisons.
- Category-wise analysis.
- Channel performance reports.
- SQLite database.
- Excel analysis workbooks.
- Summary dashboard.

## How to Run the Project

### Option 1: Google Colab

1. Open Google Colab.
2. Upload the required project notebook.
3. Upload the corresponding CSV datasets.
4. Install the required libraries if necessary.
5. Execute notebook cells in sequence.
6. Review the analysis results and generated outputs.

### Option 2: Local Jupyter Notebook

1. Clone the repository.

```bash
git clone https://github.com/Arpitha-malipatil/TrendPulse.git
```

2. Navigate to the project folder.

```bash
cd TrendPulse
```

3. Open the required project part.

4. Install dependencies using the respective requirements file.

```bash
pip install -r requirements.txt
```

5. Open the notebook in Jupyter Notebook or VS Code.

6. Execute the cells in sequence.

Note: Each project part has its own requirements.txt file and dataset folder. Install dependencies from the relevant part's folder when running that notebook.

## Learning Outcomes

Through this project, the following skills were developed:

- Python programming fundamentals.
- Data structures and problem-solving.
- Data manipulation using NumPy and Pandas.
- Data cleaning and preprocessing.
- Exploratory Data Analysis.
- Statistical analysis and visualization.
- SQL database management and querying.
- Excel reporting and dashboard creation.
- Git and GitHub version control.
- Organizing and documenting data analytics projects.

## Conclusion

TrendPulse demonstrates an end-to-end data analytics workflow, starting with Python foundations and progressing through data preprocessing, exploratory analysis, visualization, SQL querying, and spreadsheet reporting.

The project provides practical experience in analyzing real-world datasets and presenting meaningful information through analytical reports and visualizations.
