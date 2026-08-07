# Statistical Analysis of IPL Batting Performance

## Project Overview

This project analyzes IPL batting performance using ball-by-ball data from multiple IPL seasons. The analysis includes data cleaning, exploratory data analysis (EDA), visualization, and statistical hypothesis testing to identify factors associated with batting performance.

## Objectives

- Analyze batting performance using IPL ball-by-ball data.
- Perform exploratory data analysis (EDA).
- Compare batting performance using statistical tests.
- Identify relationships between key batting metrics.
- Generate insights using visualizations.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook

## Dataset

This project uses the **IPL Complete Dataset (2008–2022)** from Kaggle.

Due to GitHub's file size limit, the raw dataset is **not included** in this repository.

Download the dataset from Kaggle and place the following files inside a `data/` folder:

```text
data/
├── deliveries.csv
└── matches.csv
```

After downloading the dataset, update the file paths in the notebook if required and run the notebook from the beginning.

## Project Structure

```text
IPL_Statistical_Analysis/
│
├── data/
│   ├── deliveries.csv
│   └── matches.csv
│
├── IPL_Statistical_Analysis.ipynb
├── player_statistics.csv
├── README.md
└── requirements.txt
```

## Features

- Data cleaning and preprocessing
- Exploratory Data Analysis (EDA)
- Top 10 run scorers analysis
- Top 10 six hitters analysis
- Top 10 boundary hitters analysis
- Strike rate calculation
- Balls faced analysis
- Runs per ball analysis
- Distribution plots
- Scatter plots
- Box plots
- Correlation heatmap
- Pearson correlation analysis
- Independent t-test
- One-way ANOVA
- Statistical inference
- Export of player statistics to CSV

## Key Insights

- Identified the top run scorers across multiple IPL seasons.
- Compared batters based on strike rate, boundaries, and balls faced.
- Analyzed the relationship between runs scored and strike rate using Pearson correlation.
- Performed an independent t-test to compare batting performance between different strike-rate groups.
- Applied one-way ANOVA to evaluate differences in batting performance across experience groups.
- Created visualizations to better understand player performance and batting trends.

## Results

- Successfully analyzed more than **200,000 IPL ball-by-ball records**.
- Identified top-performing batters based on runs, strike rate, boundaries, and matches played.
- Performed statistical analysis using Pearson Correlation, Independent T-Test, and One-Way ANOVA.
- Generated meaningful visualizations to support data-driven insights.

## Future Improvements

- Analyze bowling performance using similar statistical methods.
- Develop interactive dashboards using Power BI or Tableau.
- Build predictive models to estimate player performance.
- Perform season-wise and venue-wise batting analysis.
- Create an interactive web application using Streamlit.

## Author

**Rishab Singh**

- MSc Statistics, University of Lucknow
- Aspiring Data Analyst / Data Scientist

If you found this project useful, feel free to ⭐ the repository.
