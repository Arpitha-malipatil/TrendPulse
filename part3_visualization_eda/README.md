# Part 3: Visualization, EDA & Business Thinking

## Project Overview

TrendPulse is a data analytics project that explores trending video records across the USA, Great Britain, and India.

This part focuses on Exploratory Data Analysis (EDA), data visualization, identifying patterns, and extracting meaningful business insights from the dataset.

The analysis uses Python visualization libraries to understand video performance, audience engagement, category trends, publishing patterns, and data quality.

## Dataset Description

The project uses the following datasets:

- USvideos.csv
- GBvideos.csv
- INvideos.csv
- categories.csv

**Total records:** 46,230  
**Countries:** 3  
**Video categories:** 17

Each record represents a video observed on a trending day in a particular country.

The dataset contains information such as video title, channel, views, likes, dislikes, comments, category, publishing time, and video status.

**Note:** This is a synthetic dataset created for the project. The findings should not be interpreted as actual YouTube statistics.

## Technologies and Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## Exploratory Data Analysis

The following analyses were performed:

1. Dataset structure and statistical summaries.
2. Missing-value analysis.
3. Distribution of video views.
4. Average and total views by country.
5. Video category performance.
6. Average likes and comments by country.
7. Relationship between views, likes, and comments.
8. Engagement rate calculation and comparison.
9. Video title length and word-count analysis.
10. Comments-disabled and ratings-disabled records.
11. Removed or error video record analysis.
12. Monthly and weekly trending activity.
13. Publishing activity by hour.
14. Top-performing videos and channels.
15. Top categories by total and average views.
16. Correlation analysis of engagement metrics.
17. View distribution and outlier analysis.
18. Country-wise and category-wise performance summaries.
19. High-view records analysis.
20. Data quality analysis.

## Business Insights

The analysis helps identify:

- Differences in video performance across countries.
- Categories with higher average and total views.
- Channels with the highest accumulated views.
- Relationships between video views and audience engagement.
- Publishing and trending activity patterns.
- High-performing video records.
- Data quality issues that may affect analysis.

These findings can help content creators and analysts understand patterns in the dataset and make data-informed content decisions.

## Data Quality Considerations

- Missing likes and comments were preserved rather than automatically replaced with zero.
- Missing descriptions were identified.
- Comments-disabled and ratings-disabled records were considered separately.
- Removed or error video records were analyzed.
- Repeated video records across trending days were considered when interpreting totals.
- Correlation was not treated as proof of causation.

## Project Structure

```text
part3_visualization_eda/
│
├── data/
│   ├── USvideos.csv
│   ├── GBvideos.csv
│   ├── INvideos.csv
│   └── categories.csv
│
├── part3_visualization_eda.ipynb
├── README.md
└── requirements.txt
```

## Installation

Install the required Python libraries using:

```bash
pip install -r requirements.txt
```

## How to Run

1. Open Google Colab.
2. Upload `part3_visualization_eda.ipynb`.
3. Upload the four dataset CSV files.
4. Run all notebook cells from beginning to end.
5. Review the generated tables, charts, and business insights.

## Conclusion

This part of TrendPulse demonstrates how exploratory data analysis and visualization can be used to discover patterns in video performance and audience engagement.

Using Pandas, NumPy, Matplotlib, and Seaborn, the project explores country-wise trends, category performance, engagement metrics, publishing patterns, and data quality.

The analysis provides a foundation for understanding the dataset and communicating findings through visualizations and business insights.

## Limitations

- The dataset is synthetic and does not represent actual YouTube activity.
- A video may appear in multiple records across different trending days.
- Country datasets may have different date coverage.
- Missing engagement values can affect calculations.
- Engagement rate can be unusually high for records with very low views.
- Correlation does not establish a cause-and-effect relationship.

## Key Analysis Outputs

The notebook generates the following outputs:

- Statistical summaries of numerical columns.
- Missing-value reports.
- Country-wise performance comparison charts.
- Category-wise views analysis.
- Engagement rate comparisons.
- Correlation heatmap.
- Monthly and weekly trending activity charts.
- Publishing-hour analysis.
- Top-performing video and channel tables.
- Data quality summaries.
- Business insights and recommendations.
