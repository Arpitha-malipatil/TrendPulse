# Part 2: NumPy & Pandas Data Wrangling

## Project: TrendPulse – What's Actually Trending Right Now?

### Overview

This part focuses on cleaning, transforming, combining and analyzing video trending datasets using NumPy and Pandas.

### Dataset

The project uses a synthetic dataset containing video records from three countries:

- USA
- Great Britain
- India

The dataset contains 46,230 original records across the three countries, along with a category lookup file.

**Note:** This is a synthetic dataset and does not represent actual YouTube activity.

### Tasks Completed

1. Imported NumPy, Pandas and visualization libraries.
2. Loaded datasets from three countries.
3. Inspected dataset shapes, columns and data types.
4. Identified missing values.
5. Combined country datasets into one DataFrame.
6. Preserved missing engagement values.
7. Calculated descriptive statistics.
8. Used NumPy for median, standard deviation and percentiles.
9. Identified and removed duplicate records.
10. Converted date columns into datetime format.
11. Extracted year, month and day features.
12. Analyzed views, likes and comments by country.
13. Merged category names with the main dataset.
14. Calculated engagement rates.
15. Analyzed frequently trending videos.
16. Examined video title characteristics.
17. Created a data quality summary.
18. Created and exported a cleaned dataset.

### Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Google Colab

### Folder Structure

```text
part2_numpy_pandas/
├── data/
│   ├── USvideos.csv
│   ├── GBvideos.csv
│   ├── INvideos.csv
│   └── categories.csv
│
├── output/
│   └── trendpulse_cleaned.csv
│
├── part2_numpy_pandas.ipynb
├── requirements.txt
└── README.md
```

### Installation

Install the required libraries using:

```bash
pip install -r requirements.txt
```

### How to Run

1. Open `part2_numpy_pandas.ipynb` in Google Colab or Jupyter Notebook.
2. Upload the required CSV files if prompted.
3. Run all notebook cells from top to bottom.
4. The cleaned dataset will be saved as `trendpulse_cleaned.csv`.

### Output

The main output is the cleaned dataset:

`output/trendpulse_cleaned.csv`

This dataset will be used in the next parts of the TrendPulse project.

### Learning Outcomes

- Understanding NumPy arrays and statistical operations.
- Data cleaning and preprocessing using Pandas.
- Combining multiple datasets.
- Grouping and aggregating data.
- Handling missing and duplicate values.
- Feature engineering.
- Preparing datasets for visualization and SQL analysis.

## Data Cleaning Decisions

- Combined the USA, Great Britain, and India datasets.
- Preserved missing values in likes and comment_count.
- Created flags to identify missing engagement values.
- Removed exact duplicate records.
- Converted trending_date and publish_time into datetime formats.
- Added category names using the categories dataset.
- Excluded videos marked as removed or containing errors from the cleaned output.
- Preserved the original dataset separately for analysis.
